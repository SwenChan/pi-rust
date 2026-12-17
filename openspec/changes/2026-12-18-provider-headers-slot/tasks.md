# Tasks

> 分组按文件边界划分以便并行：组 1 只改 `crates/rpi-plugin-sdk/**`；组 2、3 只改 `crates/rpi-extensions/**`；组 4 只改 `examples/plugin-stub/**` 与 `docs/**`。组 2、3、4 依赖组 1 合入集成分支后开始；组 2/3 与组 4 可并行。参考 design.md 的 D1–D8 与 `specs/extension-provider-headers/spec.md`。

## 1. SDK 槽位（`crates/rpi-plugin-sdk`）

- [ ] 1.1 在 `crates/rpi-plugin-sdk/src/lib.rs` 新增类型别名 `BeforeProviderHeadersFn`（签名与 `BeforeAgentStartFn` 同构），并在 `PluginApi` 末尾、`register_argument_suggester` 之后追加可空槽位 `register_before_provider_headers`（D1）；保持 `RPI_PLUGIN_ABI_VERSION_UNIFIED` 不变。验证：`plugin_api_is_pod_and_sized` 补上新字段后 `cargo test -p rpi-plugin-sdk` 通过。
- [ ] 1.2 更新 `vtable_grows_only_at_the_end`：断言 `register_before_provider_headers` 的偏移等于 `register_argument_suggester` 偏移 + `size_of::<Option<extern "C" fn(StbStringRef, ArgumentSuggesterFn, FreeStringFn, *mut c_void) -> i32>>()`。验证：该测试通过；临时在中间插入字段时测试失败（验证后撤回）。
- [ ] 1.3 新增包装函数 `register_before_provider_headers(api, handler, user_data) -> i32`（照 `register_tool_result`：`struct_size` 未覆盖或槽位为 `None` 返回 `-1`，否则以 `callbacks::free_string` 调用槽位）。验证：新增单测覆盖「宿主 `struct_size` 完整 + 槽位 `Some` → 透传返回值」「`struct_size` 截断 → `-1`」「槽位 `None` → `-1`」三种情况，`cargo test -p rpi-plugin-sdk` 通过。
- [ ] 1.4 在 `BeforeAgentStartFn` 附近为 `BeforeProviderHeadersFn` 撰写文档注释（信封字段、返回契约、`out` 所有权、失败语义、建议用 `string_handler!` 定义处理器）。验证：`cargo doc -p rpi-plugin-sdk --no-deps` 无警告；`cargo clippy -p rpi-plugin-sdk --all-targets` 无新警告。

## 2. rpi-extensions 注册表与接线（`crates/rpi-extensions`）

- [ ] 2.1 在 `crates/rpi-extensions/src/registry.rs` 新增 `BeforeProviderHeadersHandler`（含 `SAFETY` 注释与 `unsafe impl Send/Sync`）、`ExtensionRegistry` 字段 `before_provider_headers`、`register_before_provider_headers` 方法、`snapshot()` 克隆与 `RegistrySnapshot::before_provider_headers()` 访问器（D7）。验证：新增单测断言注册顺序保留且快照与注册表一致，`cargo test -p rpi-extensions registry` 通过。
- [ ] 2.2 在 `crates/rpi-extensions/src/lib.rs` 新增 `trampoline_register_before_provider_headers`（照 `trampoline_register_before_agent_start`），在 `PluginApi` 构造处填充 `Some(..)`，并 `pub use` 导出新类型与 `emit_before_provider_headers`。验证：`cargo build -p rpi-extensions` 通过；`cargo clippy -p rpi-extensions --all-targets` 无新警告。
- [ ] 2.3 新建 `crates/rpi-extensions/src/provider_headers.rs`：实现 `emit_before_provider_headers`、`call_one`、`parse_header_patch`、`is_valid_header_name`/`is_valid_header_value` 与三个上限常量（D3、D5）。验证（单测均在同文件 `mod tests`）：`cargo test -p rpi-extensions provider_headers` 覆盖——空字符串/`{}`/无 `headers` 键 → `None`；`{"headers":{"x-a":"1"}}` → `Some({"x-a": Some("1")})`；`null` 值对初始头产生 `None`（删除）；大小写不敏感覆盖与删除；两处理器链式合并且后者信封含前者结果；`rc != 0`/panic/非 JSON/`headers` 非对象/值为数字/含 CR LF/非法头名/超 64 条/超长 → 该处理器补丁整体丢弃且后续处理器仍生效；`assert_active` 为假 → `None`。
- [ ] 2.4 修改 `crates/rpi-extensions/src/provider_hooks.rs`：`from_session` 增加 `before_provider_headers` 非空条件；`before_request` 末尾调用 `emit_before_provider_headers` 并映射为 `SimpleStreamOptionsPatch { headers: Some(..), ..Default::default() }`；抽出 `resolve_session_id` 供 `before_agent_start_event` 与新信封复用；更新文件头注释（观察事件只读、修改路径走新槽位）。验证：既有 `provider_hooks_dispatch_to_subscribers` 仍断言 `patch.is_none()`（无处理器注册）；新增测试「仅注册新槽位 → `from_session` 为 `Some` 且补丁生效」「处理器设置 `x-new` 时 `BeforeProviderHeaders` 观察事件载荷不含 `x-new`」「显式 context 的 `sessionId` 不回退环境变量」；`cargo test -p rpi-extensions` 全绿。

## 3. Provider 集成验证（`crates/rpi-extensions` 集成测试）

- [ ] 3.1 在 `crates/rpi-extensions/Cargo.toml` 增加 dev-dependency `rpi-ai = { workspace = true, features = ["providers"] }`，并新建 `crates/rpi-extensions/tests/provider_headers_mock.rs`：用 `tokio::net::TcpListener` 起 mock server（照 `crates/rpi-ai/tests/openai_thinking_levels.rs` 的写法读取请求头），以 `Api::OpenaiCompletions` 模型 + `OpenAiCompletionsProvider::with_models(.., Some("fixture"), ..)` 构造请求；用进程内 `extern "C"` 处理器（照 `provider_hooks.rs` 测试模块的 `string_handler!` 写法）注册到 `ExtensionRegistry`，经 `ExtensionProviderHooks::before_request` 取得补丁、`SimpleStreamOptionsPatch::apply` 后调用 `stream_simple`。验证：断言 mock 收到的请求头同时包含插件返回的 `x-bili-plugin` 与 `authorization: Bearer fixture`；处理器返回 `{"headers":{"authorization":null}}` 时认证头仍在；`cargo test -p rpi-extensions --test provider_headers_mock` 通过。
- [ ] 3.2 确认 `rpi-extensions` 的 `plugin_stub_smoke` 在 plugin-stub 注册新槽位后仍通过（ABI 往返）。验证：`cargo build -p plugin-stub && cargo test -p rpi-extensions --test plugin_stub_smoke`（依赖组 4.1 完成后执行）。

## 4. 示例与文档（`examples/plugin-stub`、`docs`）

- [ ] 4.1 在 `examples/plugin-stub/src/lib.rs` 用 `string_handler!` 新增 `on_before_provider_headers`（返回 `{"headers":{"x-rpi-stub-headers":"<sessionId 或 \"none\">"}}`，信封解析失败则返回空对象），并以 `if let Some(register) = api.register_before_agent_start` 同样的 `Option` 检测方式注册新槽位（宿主无槽位时降级继续）。验证：`cargo build -p plugin-stub` 通过；`cargo clippy -p plugin-stub --all-targets` 无新警告。
- [ ] 4.2 在 `docs/extensions/authoring.md` 的「事件处理器、资源发现与 Provider」章节补 `register_before_provider_headers` 小节：信封/返回契约、合并与删除语义（空返回 = 不修改、`null` = 删除）、链式顺序、失败隔离、校验上限、认证头说明、Shared Host 审批未覆盖的标注。验证：文档中的 JSON 示例与 2.3 单测使用的载荷一致；`cargo fmt --check` 不受影响。

## 5. 集成检查

- [ ] 5.1 在集成分支 `change/provider-headers-slot` 上运行 `cargo fmt --check`、`cargo clippy --workspace --all-targets`、`cargo test -p rpi-plugin-sdk -p rpi-extensions -p rpi-ai -p rpi-harness`，确认无新警告、无回归。验证：命令全部退出码 0，结果贴入 PR 描述。
- [ ] 5.2 对照 `specs/extension-provider-headers/spec.md` 逐条 Scenario 在 PR 描述中列出对应测试名，供 Tester/QA 验收对账。验证：每个 Scenario 至少映射到一个测试或一条手动验收步骤。

## Workflow follow-up

- Architect 检视 PR → Leader 合入 `change/provider-headers-slot` → Tester 补测试 → QA 实跑验收（最小示例扩展 + 本地 mock server）。
- 门 2 人批后合并到 main，`openspec archive 2026-12-18-provider-headers-slot`，关闭父子 issue。
