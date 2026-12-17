# Proposal

## Why

rpi 扩展目前只能**观察** provider 请求头：`ExtensionProviderHooks::before_request` 派发只读的 `BeforeProviderHeaders` 事件后直接 `return None`（Observer semantics v1），插件无法为每个会话追加不同的 HTTP 请求头。upstream 讨论 bigfish1913/pi-rust#684 的直接用例是 billion-context 代理需要 `x-bili-plugin` / `x-bili-plugin-conversation`（会话 id）等每会话不同的头；本 change 以「形态 1：新槽位」做最小可运行原型，先于任何 upstream PR 验证可行性。

## What Changes
- **rpi 版 billion-context 插件 + 文档**：新增独立示例插件 `examples/billion-context-rpi`，模仿 pi 侧 billion-context 插件在 `before_provider_headers` 上的行为——注册新槽位，在检测到 billion-context 代理时按会话注入 `x-bili-plugin-conversation`（会话 id）、`x-bili-plugin-context-window`、`x-bili-plugin-model`、`x-bili-plugin-max-output`，以及可选的 `x-bili-plugin` 标记头。它既是新槽位的真实用例，也是门 2 前 QA 实跑验收的测试插件。`docs/extensions/authoring.md` 补槽位说明，并标注 Shared Host 审批未覆盖此槽位。
- **SDK 新增 out-param 槽位 `register_before_provider_headers`**（`crates/rpi-plugin-sdk`）：处理器签名与 `BeforeAgentStartFn` 同构（`event_json` 借入、`out` 插件所有、`user_data`），接收 `{headers, sessionId, agentId, model, provider, baseUrl, contextWindow, maxTokens}` 信封，返回 `{"headers": {name: value | null}}`。槽位**尾部追加**到 `PluginApi`，不提升 `RPI_PLUGIN_ABI_VERSION_UNIFIED`；旧插件按 `struct_size`/`None` 降级，行为不变。另提供安全包装 `register_before_provider_headers(api, handler, user_data) -> i32`（宿主无槽位返回 `-1`）。
- **`rpi-extensions` 接线**（`crates/rpi-extensions`）：注册表新增处理器列表与注册函数；`PluginApi` 构造处新增 trampoline；`ExtensionProviderHooks::before_request` 在派发完两个只读观察事件后调用该槽位，把结果转成 `SimpleStreamOptionsPatch { headers: Some(..) }`。合并语义：空返回 = 不修改；值为 `null` = 删除该头；名称大小写不敏感；多处理器按注册顺序链式合并。
- **宿主侧校验**：名称/值合法性（RFC 9110 token、禁止 CR/LF）与数量/长度上限；非法或处理器返回非 0 时跳过该处理器并继续，绝不中止请求。
- **内置 provider 验证**：不改 provider 代码，用测试确认 patch 的 headers 经 `open_provider_stream` → `SimpleStreamOptionsPatch::apply` → `opts.headers` 真正进入 OpenAI-compatible 请求，且 API-key 认证头不被破坏（内置 provider 在合并 `opts.headers` **之后**才注入认证头）。
- **示例与文档**：`examples/plugin-stub` 增加该槽位的最小注册示例；`docs/extensions/authoring.md` 补槽位说明，并标注 Shared Host 审批未覆盖此槽位。

不改动：`EventHandlerFn` 签名、`BeforeProviderHeaders` 观察事件（保持只读）、`ProviderHooks` trait 形状、内置 provider 的 header 组装顺序。

## Capabilities

### New Capabilities
- `extension-provider-headers`：扩展通过 `before_provider_headers` 槽位修改每次 provider 请求的 HTTP 头——槽位可用性与 ABI 兼容、信封/返回契约、合并与删除语义、失败隔离、输入校验、与认证头的关系。
- `billion-context-rpi-plugin`：rpi 版 billion-context 示例插件的行为——代理检测与开关、会话 id 来源、注入哪些 `x-bili-plugin-*` 头、覆盖（不删除）语义、值的安全清洗、作为验收测试载体的边界（不含 ACP 工具注册）。

### Modified Capabilities

（无。`openspec/specs/` 当前为空，本 change 是首个 change。）

## Impact

- **代码**：
  - `crates/rpi-plugin-sdk/src/lib.rs`：`BeforeProviderHeadersFn` 类型别名、`PluginApi::register_before_provider_headers`（尾部追加）、`register_before_provider_headers()` 包装函数、`plugin_api_is_pod_and_sized` / `vtable_grows_only_at_the_end` 测试更新。
  - `crates/rpi-extensions/src/registry.rs`：`BeforeProviderHeadersHandler`、列表字段、注册函数、快照访问器。
  - `crates/rpi-extensions/src/lib.rs`：trampoline + `PluginApi` 构造 + re-export。
  - `crates/rpi-extensions/src/provider_hooks.rs`（或新模块 `provider_headers.rs`）：`emit_before_provider_headers` 派发与 patch 生成；`from_session` 安装条件。
  - 新增 `examples/billion-context-rpi/`（workspace 新成员）：rpi 版 billion-context 插件；`docs/extensions/authoring.md`。`examples/plugin-stub` 不再改动。
- **ABI**：`PluginApi` 尾部增长一个 `Option<extern "C" fn>`；`abi_version` 不变；旧宿主 ↔ 新插件、新宿主 ↔ 旧插件双向兼容。
- **依赖**：不新增第三方依赖；`rpi-extensions` 为集成测试增加 dev-dependency `rpi-ai = { workspace = true, features = ["providers"] }`。
- **安全**：插件返回的头名/头值在进入 `reqwest` 之前由宿主校验，防止头注入与非法头导致请求失败；认证头注入顺序不变，插件无法破坏 API-key 认证。
- **系统**：Shared Host（`crates/rpi-cli/src/host`）的注册清单审批枚举不含此槽位，注册了该槽位的插件在 Shared Host 中不会因此获得 Provider observer 批准——本 change 只在文档标注，不处理。
