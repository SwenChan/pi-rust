# Design

## Context

动机见 proposal.md「Why」。与本设计直接相关的现状：

- **先例槽位**：`register_before_agent_start`（`crates/rpi-plugin-sdk/src/lib.rs`，类型 `BeforeAgentStartFn = extern "C" fn(StbStringRef, *mut StbString, *mut c_void) -> i32`）是「out-param + 链式 + 失败隔离」的既有形态；宿主侧派发在 `crates/rpi-extensions/src/prompt_transform.rs::emit_before_agent_start`，用 `catch_unwind` 包裹每个处理器，`out` 通过 `OwnedString::from_raw(out, Some(plugin_free_string))` 回收。
- **调用链**：`rpi-harness/src/provider_request.rs::open_provider_stream` 对每个 provider 调用 `hooks.before_request_async(..)`，返回 `Option<SimpleStreamOptionsPatch>`，`patch.apply(&mut options)` 后再 `provider.stream_simple`。`SimpleStreamOptionsPatch::apply` 对 `headers` 的语义已是「`Some(map)` 合并、内层 `None` 删除、`set_http_header` 大小写不敏感」（`rpi-ai/src/provider.rs:181`）。
- **认证头顺序**：内置 provider 在合并 `model.headers` + `opts.headers` **之后**注入 API key（`openai_completions.rs::prepare_request` → `apply_api_key`；`anthropic/mod.rs::assemble_headers` 末尾 `x-api-key`；`openai_responses.rs` 同 OpenAI-completions 形态）。
- **观察事件**：`ExtensionProviderHooks::before_request`（`rpi-extensions/src/provider_hooks.rs`）当前派发 `BeforeProviderRequest`、`BeforeProviderHeaders` 后 `return None`；`from_session` 只在「有 provider 事件订阅」或「有 prompt transformer」时安装桥接。
- **ABI 协商**：`PluginApi` 以 `abi_version`/`struct_size` 开头；`register_entrypoint` 只拷贝 `min(host_size, known_size)` 字节并把缺失尾部填 `None`；`vtable_grows_only_at_the_end` 测试钉死各尾部槽位相邻。
- **Shared Host**：`rpi-cli/src/host/native_provider_hooks.rs` 通过 `ExtensionProviderHooks::from_session(..)` 复用同一桥接；注册清单审批枚举 `providerEvents` 为闭合集合（beforeRequest/beforeHeaders/afterResponse）。
- **pi 侧 billion-context 插件的行为（rpi 版的参照）**：`ranxianglei/billion-context` 的 `src/agent/pi.ts` 在 `before_provider_headers` 处理器里：(a) 用 `detectProxyBase` 判定请求是否经 billion-context 代理——模型 `baseUrl` 以 `/bili/<上游 URL>` 为首段路径，或环境变量 `BILLION_CONTEXT_PROXY` 指向代理；`BILLION_CONTEXT_PLUGIN=0` 为总开关，无代理则直接返回不改头；(b) ACP 工具注册完成后打 `x-bili-plugin-conversation = ctx.sessionManager.getSessionId()`、`x-bili-plugin = "pi"`、`x-bili-plugin-purpose = "conversation"`、`x-bili-plugin-context-window = floor(model.contextWindow)`、`x-bili-plugin-model`（仅当值是 1..256 个可打印 ASCII 字符，`asciiHeaderValue`）、`x-bili-plugin-max-output`。代理侧只在带 `x-bili-plugin` 标记时才采信其余 `x-bili-plugin-*` 头（commit f0d3ebd）。

## Goals / Non-Goals

**Goals**

- Dev 仅凭本文档即可实现 SDK 槽位、宿主接线、校验与测试，无歧义。
- 明确 ABI 兼容决策、补丁合并/删除语义、失败隔离与输入校验边界、`unsafe` 边界。

**Non-Goals**（除 proposal 已列之外）

- 不让插件看到 provider 最终注入的认证头，也不把 `opts.api_key` 放进信封（观察事件 `BeforeProviderRequest` 已另行携带 `apiKey`，本槽位不重复）。
- 不缓存结果（与 `before_agent_start` 的「每 prompt 一次」不同）：每次 provider 请求都重新调用，允许插件按会话/请求动态决定。
- 不为 Shared Host 扩展审批枚举。
- rpi 版 billion-context 插件不实现 ACP 工具注册、manifest 拉取、代理自举、增量轮次、子代理注册；它只复刻请求头注入这一段（D9）。
- 不在信封中暴露 `opts.api_key` 或 provider 最终注入的认证头。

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
  "contextWindow": <u64> | null,             // model.context_window；0 视为未知 → null
  "maxTokens":     <u64> | null              // model.max_tokens；0 视为未知 → null
}
```

- `headers` 初始值为 `opts.headers`（与 `BeforeProviderHeaders` 观察事件同一对象），**不含** provider 稍后注入的认证头。
- 身份字段：`ExtensionProviderContext` 为 `Some` 时取其 `session_id`/`agent_id`（与 `decorate` 一致，不回退环境变量）；为 `None`（单会话 CLI 路径）时 `agentId` 为 `null`，`sessionId` 取 `SESSION_ID_ENV` 环境变量——与 `before_agent_start_event` 的既有规则相同。实现时把 `before_agent_start_event` 中的 session id 解析抽成 `fn resolve_session_id(identity: Option<&ExtensionProviderContext>) -> Option<String>` 供两处复用，不改既有测试断言。

- `contextWindow`/`maxTokens` 是为 rpi 版 billion-context 插件补充的（D9）：pi 侧从 `ctx.model.contextWindow` / `maxTokens` 读，rpi 的 `Model` 对应 `context_window: u64` / `max_tokens: u64`。只读、来自宿主已持有的 `Model`，不增加任何敏感信息；其他处理器可忽略。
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
    "contextWindow": (model.context_window > 0).then_some(model.context_window),
    "maxTokens": (model.max_tokens > 0).then_some(model.max_tokens),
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

### D9. rpi 版 billion-context 插件（`examples/billion-context-rpi`）

**定位**：新槽位的真实用例 + 门 2 前 QA 实跑验收的测试插件。只复刻 pi 侧「在 `before_provider_headers` 上打 `x-bili-plugin-*` 头」这一段行为；**不复刻** ACP 工具注册 / manifest 拉取 / 代理自举 / 增量轮次 / 子代理注册（见 Non-Goals）。

**包形态**：workspace 新成员 `examples/billion-context-rpi`（package `billion-context-rpi`），`crate-type = ["cdylib", "rlib"]`——`rlib` 让纯逻辑可以用 `cargo test -p billion-context-rpi` 单测，`cdylib` 供 rpi 加载。依赖仅 `rpi-plugin-sdk`、`serde`、`serde_json`。入口 `export_plugin!`，用 `rpi_plugin_sdk::register_before_provider_headers(api, on_before_provider_headers, null_mut())` 注册；返回 `-1`（宿主无槽位）时记一条日志并正常返回 `0`，与其余注册无关。

**逻辑分层**：`extern "C"` 处理器只做 JSON 进/出，判定放在纯函数里便于测试：

```rust
/// 返回要写入 out 的 JSON（`{"headers":{...}}` 或 `{}`）。
pub fn stamp_headers(envelope: &serde_json::Value, env: &StampEnv) -> serde_json::Value;

pub struct StampEnv {
    pub proxy_base: Option<String>,   // detect_proxy_base 的结果
    pub stamp_marker: bool,           // RPI_BILI_PLUGIN_MARKER=1
    pub agent: String,                // "rpi"，BILLION_CONTEXT_PLUGIN_AGENT 可覆盖
}
```

**行为（镜像 pi 侧，差异处显式标注）**：

1. **代理检测** `detect_proxy_base(baseUrl, env)`：`baseUrl` 解析为 URL 且首段路径为 `bili`、其后为 `/(responses/)?https?://` → 代理 origin = `scheme//host`；否则取 `BILLION_CONTEXT_PROXY`（trim 后非空）；`BILLION_CONTEXT_PLUGIN=0` → `None`。`None` → 返回 `{}`（不改头）。
   *与 pi 的差异*：pi 的检测在扩展加载时还会自举本地代理；rpi 版不自举，只读 env / URL。
2. **会话头** `x-bili-plugin-conversation`：值 = 信封 `sessionId`（字符串）。`null` 时**不打**该头（镜像 pi 的 `if (sid !== undefined)`）。插件**不自造**会话 id——会话身份的唯一来源是宿主（显式 Agent context 或单会话 CLI 的 `RPI_SESSION_ID`，见 D2）。
3. **模型信息头**：`x-bili-plugin-context-window` = `contextWindow`（> 0 时取整，否则不打）；`x-bili-plugin-model` = `model`，仅当通过 `asciiHeaderValue`（`^[\x21-\x7e]{1,256}$`）时打，否则**跳过该头**而不是让整个补丁被宿主丢弃（D5 是整处理器原子的）；`x-bili-plugin-max-output` = `maxTokens`（> 0 时）。
4. **标记头** `x-bili-plugin`：**默认不打**，`RPI_BILI_PLUGIN_MARKER=1` 时打，值为 `agent`。*与 pi 的差异及理由*：该标记告诉代理「客户端原生持有 ACP 工具，跳过 wire 级注入」；rpi 版没有 ACP 工具，默认打标记会让真实代理关闭注入而模型又拿不到工具，静默破坏压缩。QA 对本地 mock 验收不依赖代理语义，需要时用 env 打开。代理只凭标记采信其他 `x-bili-plugin-*` 头，因此对接真实代理的完整体验留待后续 change（见 Open Questions）。
5. **不打 `x-bili-plugin-purpose`**：pi 侧硬编码 `"conversation"` 是因为 pi 没有辅助 LLM 调用；rpi 有压缩/标题等辅助请求，误声明会让代理错误分类，故省略。
6. **覆盖语义**：插件只做「设置/覆盖」（字符串值），**从不返回 `null`**（不删除任何头）。每次请求无状态重算，链式语义（D4）下它通常作为唯一的 `before_provider_headers` 处理器。

**QA 验收用法**：`RPI_BILI_PLUGIN_MARKER=1 BILLION_CONTEXT_PROXY=http://127.0.0.1:<mock>` 启动 rpi 并加载本插件，模型 `baseUrl` 指向同一个本地 mock server；mock 记录收到的请求头，断言含 `x-bili-plugin`、`x-bili-plugin-conversation = <会话 id>`、`x-bili-plugin-context-window`、`x-bili-plugin-model`，且 `authorization` 原样保留。

## Risks / Trade-offs

- [插件返回非法头导致请求失败] → D5 在 FFI 边界校验，非法补丁整体丢弃并 `warn!`，请求照常发出；单测覆盖 CR/LF、非法 token、类型错误。
- [插件删除/覆盖调用方放在 `opts.headers` 中的认证头] → 文档标注；API-key 路径由 provider 注入顺序保护（D6），集成测试锁定。
- [`catch_unwind` 无法捕获非 Rust panic（C++ 异常等）] → 与 `before_agent_start` 既有风险相同，不在本 change 扩大；插件约定仍须用 `string_handler!`/`guard` 包裹。
- [每次请求多一次 JSON 序列化 + N 次 FFI 调用] → 仅当会话注册了本槽位才进入该路径（`from_session` 条件 + `emit_*` 早返回）；无订阅者的会话零开销。
- [`struct_size` 协商被绕过（插件直接读槽位字段）] → SDK 文档要求经包装函数注册；`vtable_grows_only_at_the_end` 钉住新槽位紧邻 `register_argument_suggester`，防止后续有人在中间插入。
- [Shared Host 用户期望新槽位可用] → 文档显式标注为已知限制，后续 change 处理审批枚举扩展。
- [rpi 版插件默认不打 `x-bili-plugin` 标记，对接真实代理时其他 `x-bili-plugin-*` 头不被采信] → 这是刻意的：标记会让代理关闭 wire 级工具注入，而 rpi 版没有 ACP 工具。需要时 `RPI_BILI_PLUGIN_MARKER=1` 打开；完整对接留待后续 change。
- [插件把非 ASCII 的 model id 直接塞进头值，导致整处理器补丁被 D5 丢弃] → D9 第 3 条要求插件先过 `asciiHeaderValue` 再决定是否打该头；单测覆盖「非 ASCII model → 不打 model 头但其余头照打」。

## Migration Plan

1. SDK 与宿主同仓同 PR 落地；`abi_version` 不变，无需协调升级。
2. 回滚：revert PR 即可；不存在持久化格式或数据迁移。
3. 插件侧：`if api.register_before_provider_headers.is_some()` 或使用包装函数（返回 `-1` 时降级），与 `plugin-stub` 对 `register_before_agent_start` 的处理一致。

## Open Questions

- rpi 版 billion-context 插件是否要进一步实现 ACP 工具注册以对接真实代理（届时 `x-bili-plugin` 标记应默认打开）？不影响本 change 的 specs、槽位设计与任务拆分，留给后续 change 决定。
其余会影响 specs / 槽位设计 / 任务拆分的问题均已在上述决策中定案。
