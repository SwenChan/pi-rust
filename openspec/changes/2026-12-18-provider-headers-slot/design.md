# Design

## Context

动机见 proposal.md「Why」。与本设计直接相关的现状：

- **先例槽位**：`register_before_agent_start`（`crates/rpi-plugin-sdk/src/lib.rs`，类型 `BeforeAgentStartFn = extern "C" fn(StbStringRef, *mut StbString, *mut c_void) -> i32`）是「out-param + 链式 + 失败隔离」的既有形态；宿主侧派发在 `crates/rpi-extensions/src/prompt_transform.rs::emit_before_agent_start`，用 `catch_unwind` 包裹每个处理器，`out` 通过 `OwnedString::from_raw(out, Some(plugin_free_string))` 回收。
- **调用链**：`rpi-harness/src/provider_request.rs::open_provider_stream` 对每个 provider 调用 `hooks.before_request_async(..)`，返回 `Option<SimpleStreamOptionsPatch>`，`patch.apply(&mut options)` 后再 `provider.stream_simple`。`SimpleStreamOptionsPatch::apply` 对 `headers` 的语义已是「`Some(map)` 合并、内层 `None` 删除、`set_http_header` 大小写不敏感」（`rpi-ai/src/provider.rs:181`）。
- **认证头顺序**：内置 provider 在合并 `model.headers` + `opts.headers` **之后**注入 API key（`openai_completions.rs::prepare_request` → `apply_api_key`；`anthropic/mod.rs::assemble_headers` 末尾 `x-api-key`；`openai_responses.rs` 同 OpenAI-completions 形态）。
- **观察事件**：`ExtensionProviderHooks::before_request`（`rpi-extensions/src/provider_hooks.rs`）当前派发 `BeforeProviderRequest`、`BeforeProviderHeaders` 后 `return None`；`from_session` 只在「有 provider 事件订阅」或「有 prompt transformer」时安装桥接。
- **ABI 协商**：`PluginApi` 以 `abi_version`/`struct_size` 开头；`register_entrypoint` 只拷贝 `min(host_size, known_size)` 字节并把缺失尾部填 `None`；`vtable_grows_only_at_the_end` 测试钉死各尾部槽位相邻。
- **Shared Host**：`rpi-cli/src/host/native_provider_hooks.rs` 通过 `ExtensionProviderHooks::from_session(..)` 复用同一桥接；注册清单审批枚举 `providerEvents` 为闭合集合（beforeRequest/beforeHeaders/afterResponse）。

## Goals / Non-Goals

**Goals**

- Dev 仅凭本文档即可实现 SDK 槽位、宿主接线、校验与测试，无歧义。
- 明确 ABI 兼容决策、补丁合并/删除语义、失败隔离与输入校验边界、`unsafe` 边界。

**Non-Goals**（除 proposal 已列之外）

- 不让插件看到 provider 最终注入的认证头，也不把 `opts.api_key` 放进信封（观察事件 `BeforeProviderRequest` 已另行携带 `apiKey`，本槽位不重复）。
- 不缓存结果（与 `before_agent_start` 的「每 prompt 一次」不同）：每次 provider 请求都重新调用，允许插件按会话/请求动态决定。
- 不为 Shared Host 扩展审批枚举。

## Decisions

### D1. ABI：尾部追加一个可空槽位，不提升 `abi_version`

- **决策**：在 `PluginApi` 末尾（`register_argument_suggester` 之后）追加：

  ```rust
  /// before_provider_headers 槽位，尾部追加以保持既有偏移；旧宿主为 None。
  pub register_before_provider_headers: Option<
      extern "C" fn(
          handler: BeforeProviderHeadersFn,
          plugin_free_string: FreeStringFn,
          user_data: *mut c_void,
      ) -> i32,
  >,
  ```
  `RPI_PLUGIN_ABI_VERSION_UNIFIED` 保持 `4`。
- **理由**：与 `register_before_agent_start`/`register_tool_result`/`register_argument_suggester` 同一惯例。`register_entrypoint` 的 `host_size.min(known_size)` 拷贝保证「新插件 + 旧宿主」看到 `None`；「旧插件 + 新宿主」只读自己编译时的前缀，尾部增长不影响。提升版本号会让所有现存插件拒绝加载，代价不成比例。
- **备选**：新增独立导出符号（如 `rpi_plugin_register_provider_headers_v1`）——需要 loader 再做一次符号探测，且与现有「单 struct + struct_size」的协商模型不一致，弃。

**SDK 配套**：

```rust
/// before_provider_headers 处理器签名；与 BeforeAgentStartFn 同构。
pub type BeforeProviderHeadersFn =
    extern "C" fn(event_json: StbStringRef, out: *mut StbString, user_data: *mut c_void) -> i32;

/// 宿主无槽位（struct_size 未覆盖或为 None）返回 -1。
pub fn register_before_provider_headers(
    api: &PluginApi,
    handler: BeforeProviderHeadersFn,
    user_data: *mut c_void,
) -> i32;
```

包装函数实现照抄 `register_tool_result`：`offset_of!(PluginApi, register_before_provider_headers) + size_of::<usize>()` 与 `api.struct_size` 比较。

### D2. 信封与返回契约

**宿主 → 处理器（`event_json`，借入）**：

```json
{
  "headers":  { "<name>": "<value>" },   // 当前计划头（见 D4 链式语义），值恒为字符串
  "sessionId": "<id>" | null,
  "agentId":   "<id>" | null,
  "model":     "<model.id>",
  "provider":  "<model.provider>",
  "baseUrl":   "<model.base_url>"
}
```

- `headers` 初始值为 `opts.headers`（与 `BeforeProviderHeaders` 观察事件同一对象），**不含** provider 稍后注入的认证头。
- 身份字段：`ExtensionProviderContext` 为 `Some` 时取其 `session_id`/`agent_id`（与 `decorate` 一致，不回退环境变量）；为 `None`（单会话 CLI 路径）时 `agentId` 为 `null`，`sessionId` 取 `SESSION_ID_ENV` 环境变量——与 `before_agent_start_event` 的既有规则相同。实现时把 `before_agent_start_event` 中的 session id 解析抽成 `fn resolve_session_id(identity: Option<&ExtensionProviderContext>) -> Option<String>` 供两处复用，不改既有测试断言。

**处理器 → 宿主（`out`，插件所有）**：

```json
{ "headers": { "<name>": "<value>" | null } }
```

- 字符串值：设置/覆盖；`null`：删除。
- 空字符串 / 仅空白 / `{}` / 无 `headers` 键：不修改（`rc == 0` 前提下）。

### D3. 宿主侧派发与 patch 生成（`rpi-extensions`）

新模块 `crates/rpi-extensions/src/provider_headers.rs`，公开一个函数：

```rust
/// 调用所有已注册处理器，返回应应用于 opts.headers 的补丁；None = 不修改。
pub fn emit_before_provider_headers(
    initial_headers: Option<&BTreeMap<String, String>>,
    envelope_base: &serde_json::Value,   // 已含 sessionId/agentId/model/provider/baseUrl
    snapshot: &RegistrySnapshot,
) -> Option<BTreeMap<String, Option<String>>>;
```

算法：

1. `assert_active(snapshot.active_flag())` 为假 → `None`；`snapshot.before_provider_headers()` 为空 → `None`。
2. 工作集 `work: BTreeMap<String, String>` = `initial_headers` 克隆（或空）。
3. 对每个处理器 `h`（注册顺序）：
   a. 信封 = `envelope_base` 克隆 + `"headers": work`（每次重建，不改调用方对象）。
   b. `catch_unwind(AssertUnwindSafe(|| call_one(h, envelope)))`，`call_one` 与 `prompt_transform::call_one_handler` 同形：`StbString::empty()` → 调用 → `OwnedString::from_raw(out, Some(h.plugin_free_string))`（SAFETY 注释同前例）→ `rc != 0` 返回 `Err(rc)`。
   c. `Err` / panic → `tracing::warn!`，继续下一个处理器。
   d. `Ok(json)` → `parse_header_patch(json) -> Result<Option<Vec<(String, Option<String>)>>, &'static str>`（见 D5 校验）。`Ok(None)` 不修改；`Ok(Some(entries))` 逐条 `rpi_ai::provider::set_http_header(&mut work, name, value.as_deref())`；`Err(reason)` → `warn!`，丢弃整个处理器的补丁，继续。
4. 结束后：`work` 与 `initial_headers` 大小写不敏感逐键比较；完全相同 → `None`。否则构造补丁：`work` 中每个键 `Some(value)`；`initial_headers` 中存在而 `work` 中（大小写不敏感）不存在的键 → `None`。返回 `Some(patch)`。

`ExtensionProviderHooks::before_request` 末尾把 `None` 替换为：

```rust
let base = serde_json::json!({
    "sessionId": resolve_session_id(self.context.as_ref()),
    "agentId": self.context.as_ref().and_then(|c| c.agent_id.clone()),
    "model": model.id, "provider": model.provider, "baseUrl": model.base_url,
});
emit_before_provider_headers(opts.headers.as_ref(), &base, &self.snapshot)
    .map(|headers| SimpleStreamOptionsPatch { headers: Some(headers), ..Default::default() })
```

观察事件派发保持原位、原载荷（在补丁之前），文件头「Observer semantics (v1)」注释改为说明：观察事件仍只读，修改路径走 `before_provider_headers` 槽位。

`from_session` 增加 `|| !snapshot.before_provider_headers().is_empty()`。

**备选**：把 `work` 直接作为 `headers: Some(..)` 全量下发而不做 diff——会让 `apply` 删除/重写所有未变的头，语义上等价但 patch 更大且掩盖「未修改」的事实；选 diff 以便 `None` 成为真正的「不修改」信号，并保持 `before_request` 的既有契约（observer-only 时返回 `None`）。

### D4. 链式语义：后处理器看到前处理器的结果

- **决策**：每个处理器的信封 `headers` 反映到此为止的工作集；后处理器同名头覆盖先处理器。
- **理由**：与 `before_agent_start`「后者看到前者输出」一致（prompt_transform.rs 的 `with_system_prompt` 每轮重建），也让插件能安全地「追加到已有头值」。
- **备选**：所有处理器都看初始头、结果按顺序合并——后者无法基于前者结果做决定，且删除/覆盖交错时难以解释，弃。

### D5. 输入校验与上限（宿主侧，进入 `reqwest` 之前）

`parse_header_patch` 规则（任一不满足 → 整个处理器补丁无效，记 `warn!`）：

| 项 | 规则 |
|---|---|
| 顶层 | 必须是 JSON 对象；`headers` 键缺失 → 不修改；存在则必须是对象 |
| 条目数 | ≤ 64 |
| 头名 | 非空；每个字符属于 RFC 9110 tchar（`!#$%&'*+-.^_\|~0-9A-Za-z`）；≤ 256 字节 |
| 头值 | JSON 字符串或 `null`；字符串中不得含 `\r`/`\n`/`\0`；≤ 8192 字节 |

- **理由**：`reqwest::header::HeaderValue::from_str` 遇到 CR/LF 会报错，若不提前拦截，一个插件的坏补丁会让整个请求失败，违反「hook 不得让 run 失败」契约；CR/LF 也是头注入的载体，必须在 FFI 边界拒绝。上限沿用 `register_argument_suggester` 文档中「64 项 / 256 字符」的既有量级，头值放宽到 8192 以容纳常见 token。
- **备选**：逐条丢弃非法条目、保留合法条目——部分应用会让插件难以推断最终状态，且测试与文档都更复杂；选「整处理器原子」。
- 常量集中在 `provider_headers.rs` 顶部（`MAX_HEADER_PATCH_ENTRIES`、`MAX_HEADER_NAME_BYTES`、`MAX_HEADER_VALUE_BYTES`），供测试引用。

### D6. 认证头保护靠 provider 既有顺序，不新增黑名单

- **决策**：宿主不禁止插件对 `authorization`/`x-api-key` 下补丁；保护来自内置 provider「合并 `opts.headers` 之后注入 API key」的既有顺序。
- **理由**：插件覆写 `authorization` 在「自定义 provider / `require_auth = false` / 头承载认证」场景是合法需求（如代理签发 token）；而 API-key 路径下 provider 的注入是权威的，无需重复规则。本 change 不改 provider 代码，仅以集成测试锁定该顺序。
- **边界**：若调用方把 bearer token 直接放在 `opts.headers`（非 `api_key`），插件补丁可以删除它——这是调用方选择头承载认证的既有语义，文档标注。

### D7. 注册表与 trampoline 形态

与 `BeforeAgentStartHandler` 逐项同构：

```rust
#[derive(Clone, Copy)]
pub struct BeforeProviderHeadersHandler {
    pub handler: BeforeProviderHeadersFn,
    pub plugin_free_string: FreeStringFn,
    pub user_data: *mut c_void,
}
// SAFETY: 同 BeforeAgentStartHandler（fn 指针 + 插件担保的 opaque 指针）。
unsafe impl Send for BeforeProviderHeadersHandler {}
unsafe impl Sync for BeforeProviderHeadersHandler {}
```

- `ExtensionRegistry`：字段 `before_provider_headers: Vec<BeforeProviderHeadersHandler>`；`pub fn register_before_provider_headers(&mut self, handler, plugin_free_string, user_data) -> bool`（总是插入，返回 `false`）；`snapshot()` 克隆该列表；`RegistrySnapshot::before_provider_headers(&self) -> &[BeforeProviderHeadersHandler]`。
- `rpi-extensions/src/lib.rs`：`extern "C" fn trampoline_register_before_provider_headers(handler, plugin_free_string, user_data) -> i32`（照抄 `trampoline_register_before_agent_start`：`current_api_present()` 为假返回 `-1`；`with_current_api` + `api.with_registry(..)`）；`PluginApi` 构造处填充 `Some(..)`；`pub use` 导出新类型。

### D8. Shared Host：只标注不处理

`rpi-cli/src/host` 的注册清单审批（`nativeHooks.registrations.providerEvents`）是闭合枚举，注册了本槽位的插件在 Shared Host 中仍按既有规则被拒绝为 Provider observer。本 change 在 `docs/extensions/authoring.md` 槽位说明中明确标注「Shared Host 审批未覆盖此槽位」，不改审批代码。

## Risks / Trade-offs

- [插件返回非法头导致请求失败] → D5 在 FFI 边界校验，非法补丁整体丢弃并 `warn!`，请求照常发出；单测覆盖 CR/LF、非法 token、类型错误。
- [插件删除/覆盖调用方放在 `opts.headers` 中的认证头] → 文档标注；API-key 路径由 provider 注入顺序保护（D6），集成测试锁定。
- [`catch_unwind` 无法捕获非 Rust panic（C++ 异常等）] → 与 `before_agent_start` 既有风险相同，不在本 change 扩大；插件约定仍须用 `string_handler!`/`guard` 包裹。
- [每次请求多一次 JSON 序列化 + N 次 FFI 调用] → 仅当会话注册了本槽位才进入该路径（`from_session` 条件 + `emit_*` 早返回）；无订阅者的会话零开销。
- [`struct_size` 协商被绕过（插件直接读槽位字段）] → SDK 文档要求经包装函数注册；`vtable_grows_only_at_the_end` 钉住新槽位紧邻 `register_argument_suggester`，防止后续有人在中间插入。
- [Shared Host 用户期望新槽位可用] → 文档显式标注为已知限制，后续 change 处理审批枚举扩展。

## Migration Plan

1. SDK 与宿主同仓同 PR 落地；`abi_version` 不变，无需协调升级。
2. 回滚：revert PR 即可；不存在持久化格式或数据迁移。
3. 插件侧：`if api.register_before_provider_headers.is_some()` 或使用包装函数（返回 `-1` 时降级），与 `plugin-stub` 对 `register_before_agent_start` 的处理一致。

## Open Questions

无。所有会影响 specs / 任务拆分的问题均已在上述决策中定案。
