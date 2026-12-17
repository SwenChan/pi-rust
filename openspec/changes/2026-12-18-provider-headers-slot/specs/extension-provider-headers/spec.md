# Spec Delta

## Purpose

定义扩展如何通过 `before_provider_headers` 槽位修改每次 provider 请求的 HTTP 头：槽位在插件 ABI 中的暴露方式与兼容规则、处理器信封与返回契约、多头处理器的合并与删除语义、失败隔离、宿主侧输入校验，以及与内置 provider 认证头的关系。

## ADDED Requirements

### Requirement: 槽位以尾部追加方式暴露且不需要 ABI 版本提升

宿主 SHALL 在 `PluginApi` 末尾（`register_argument_suggester` 之后）以可空函数指针槽位 `register_before_provider_headers` 暴露本能力，并 MUST NOT 提升 `RPI_PLUGIN_ABI_VERSION_UNIFIED`。宿主构造的 `struct_size` MUST 覆盖该槽位。SDK SHALL 提供包装函数 `register_before_provider_headers(api, handler, user_data) -> i32`。

#### Scenario: 新宿主提供槽位
- **WHEN** 插件在支持本槽位的宿主上调用包装函数注册处理器
- **THEN** 返回 `0`，且该处理器在后续每次 provider 请求前被调用

#### Scenario: 旧宿主缺少槽位
- **WHEN** 插件在 `struct_size` 未覆盖该槽位或该槽位为 `None` 的宿主上调用包装函数
- **THEN** 返回 `-1`，插件不调用空指针，宿主行为与该槽位存在之前完全一致

#### Scenario: 旧插件在新宿主上加载
- **WHEN** 未注册本槽位的旧插件在支持本槽位的宿主上加载
- **THEN** 所有既有槽位的偏移不变，插件注册与调用行为与升级前一致

### Requirement: 处理器接收请求头信封

宿主 SHALL 在每次 provider 请求前、派发完 `before_provider_request` 与 `before_provider_headers` 观察事件之后，以借入 JSON 字符串调用每个已注册处理器，信封 MUST 包含 `headers`（当前计划的额外请求头，名称→字符串值）、`sessionId`（字符串或 `null`）、`agentId`（字符串或 `null`）、`model`、`provider`、`baseUrl`，以及 `contextWindow`、`maxTokens`（宿主模型配置中的正整数，未知时为 `null`）。

#### Scenario: 信封字段完整
- **WHEN** 宿主调用已注册的处理器
- **THEN** `event_json` 可解析为对象，且同时包含 `headers`、`sessionId`、`agentId`、`model`、`provider`、`baseUrl`、`contextWindow`、`maxTokens` 八个键


#### Scenario: 未知模型容量
- **WHEN** 模型配置的 `context_window` 或 `max_tokens` 为 0
- **THEN** 信封中对应的 `contextWindow` / `maxTokens` 为 `null`，而不是 `0`
#### Scenario: 显式会话身份优先
- **WHEN** Agent 绑定了显式的 `ExtensionProviderContext`
- **THEN** 信封中的 `sessionId`/`agentId` 等于该上下文的值，即使进程环境存在会话 id 环境变量也不回退

### Requirement: 处理器返回头补丁

处理器 SHALL 通过 `out` 返回插件所有的 JSON 字符串 `{"headers": {<name>: <value> | null}}`，并返回 `0` 表示成功。字符串值表示设置/覆盖该头；`null` 表示删除该头。宿主 MUST 通过注册时随附的 `plugin_free_string` 回收 `out`。

#### Scenario: 设置新头
- **WHEN** 处理器返回 `{"headers":{"x-bili-plugin":"on"}}` 且 `rc == 0`
- **THEN** 本次 provider 请求携带 `x-bili-plugin: on`

#### Scenario: 删除已有头
- **WHEN** 计划头中已有 `X-Tenant: a`，处理器返回 `{"headers":{"x-tenant":null}}`
- **THEN** 本次 provider 请求不携带任何大小写形式的 `x-tenant`

### Requirement: 空返回表示不修改

`rc == 0` 且 `out` 为空、仅空白、空对象 `{}`、或不含 `headers` 键时，宿主 MUST 视为该处理器不修改任何头。当没有任何处理器产生有效修改时，`before_request` MUST 返回 `None`。

#### Scenario: 全部处理器弃权
- **WHEN** 唯一已注册的处理器返回空字符串
- **THEN** `ExtensionProviderHooks::before_request` 返回 `None`，provider 收到的请求头与未注册该处理器时完全一致

#### Scenario: 空对象与缺省键
- **WHEN** 处理器分别返回 `{}` 与 `{"other":1}`
- **THEN** 两种情况均不产生任何头修改

### Requirement: 多处理器按注册顺序链式合并

宿主 SHALL 按注册顺序依次调用处理器；每个处理器的信封中 `headers` MUST 反映此前所有处理器补丁应用后的计划头集合。后处理器的同名头覆盖先处理器，删除对后续处理器可见。最终补丁 MUST 等价于把所有处理器补丁按顺序应用到初始计划头集合的结果。

#### Scenario: 后者覆盖前者
- **WHEN** 处理器 A 返回 `{"headers":{"x-a":"1","x-shared":"A"}}`，处理器 B 返回 `{"headers":{"x-shared":"B"}}`
- **THEN** 请求携带 `x-a: 1` 与 `x-shared: B`

#### Scenario: 后者看到前者的结果
- **WHEN** 处理器 A 设置了 `x-a`，处理器 B 读取信封 `headers`
- **THEN** B 的信封中包含 `x-a`

### Requirement: 头名比较大小写不敏感

宿主在应用补丁时 SHALL 以大小写不敏感方式匹配头名：设置时替换任何大小写变体，删除时移除所有大小写变体。

#### Scenario: 覆盖大小写变体
- **WHEN** 计划头含 `X-Tenant: a`，处理器返回 `{"headers":{"x-tenant":"b"}}`
- **THEN** 请求中只有一个 `x-tenant` 头且值为 `b`

### Requirement: 处理器失败被隔离

处理器返回非 0、发生 panic、返回不可解析的 JSON、`headers` 不是对象、任一头名或头值类型非法、或超出数量/长度上限时，宿主 MUST 丢弃该处理器的整个补丁、记录一条警告日志，并继续处理后续处理器与本次请求。单个处理器的失败 MUST NOT 中止或修改本次 provider 请求。

#### Scenario: 返回非 0
- **WHEN** 处理器 A 返回 `7`，处理器 B 返回 `{"headers":{"x-b":"1"}}`
- **THEN** 请求携带 `x-b: 1` 且不含 A 可能写入的任何头

#### Scenario: 部分非法导致整体丢弃
- **WHEN** 处理器返回 `{"headers":{"x-ok":"1","x-bad":42}}`
- **THEN** 请求既不携带 `x-ok` 也不携带 `x-bad`

### Requirement: 宿主校验头名与头值以防止头注入

宿主 MUST 拒绝并按失败隔离规则处理以下补丁：头名不是 RFC 9110 token（含空名）、头值包含 CR 或 LF、单个补丁超过 64 个条目、任一头名超过 256 字节、任一头值超过 8192 字节。

#### Scenario: 拒绝含换行的头值
- **WHEN** 处理器返回 `{"headers":{"x-a":"1\r\nx-injected: 1"}}`
- **THEN** 请求不携带 `x-a` 也不携带 `x-injected`，请求正常发出

#### Scenario: 拒绝非法头名
- **WHEN** 处理器返回 `{"headers":{"x a":"1"}}`
- **THEN** 请求不携带任何由此补丁产生的头

### Requirement: 插件补丁不破坏内置 provider 的认证头

内置 provider SHALL 在合并 `opts.headers` 之后注入解析出的 API key 认证头（OpenAI-compatible 的 `authorization`、Anthropic 的 `x-api-key`）。因此当 API key 可解析时，插件补丁 MUST NOT 移除或替换该认证头。

#### Scenario: 插件尝试删除认证头
- **WHEN** 请求以 API key 认证，处理器返回 `{"headers":{"authorization":null}}`
- **THEN** 发往 provider 的请求仍携带 `Authorization: Bearer <api key>`

#### Scenario: 自定义头与认证头并存
- **WHEN** 请求以 API key 认证，处理器返回 `{"headers":{"x-bili-plugin":"on"}}`
- **THEN** 请求同时携带 `x-bili-plugin: on` 与原有的 `Authorization` 头

### Requirement: 观察事件保持只读

`before_provider_request` 与 `before_provider_headers` 观察事件的载荷 MUST 与本槽位存在之前一致，且 MUST NOT 反映本槽位补丁的结果。`EventHandlerFn` 签名 MUST NOT 改变。

#### Scenario: 观察者看到补丁前的计划头
- **WHEN** 处理器返回 `{"headers":{"x-new":"1"}}`，同时有插件订阅了 `before_provider_headers` 事件
- **THEN** 该事件的 `headers` 中不含 `x-new`

### Requirement: 仅注册本槽位的插件也会安装桥接

`ExtensionProviderHooks::from_session` SHALL 在会话中存在已注册的 `before_provider_headers` 处理器时安装 provider hook，即使该会话没有任何事件订阅者或 prompt transformer。

#### Scenario: 仅注册新槽位
- **WHEN** 会话快照中只有一个 `before_provider_headers` 处理器
- **THEN** `from_session` 返回 `Some`，且该处理器在每次 provider 请求前被调用
