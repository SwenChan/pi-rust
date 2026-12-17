# Spec Delta

## Purpose

定义 rpi 版 billion-context 示例插件（`examples/billion-context-rpi`）的行为：它模仿 pi 侧 billion-context 插件，通过 `before_provider_headers` 槽位为发往 billion-context 代理的请求注入每会话不同的 `x-bili-plugin-*` 请求头，并作为该槽位的 QA 实跑验收测试插件。

## ADDED Requirements

### Requirement: 插件通过槽位注册且在宿主无槽位时安全降级

插件 SHALL 仅通过 SDK 包装函数注册 `before_provider_headers` 处理器，且 MUST NOT 直接读写 `PluginApi` 的槽位字段。宿主缺少该槽位时，插件 MUST 正常完成注册而不修改任何请求头。

#### Scenario: 宿主支持槽位
- **WHEN** 插件在支持 `before_provider_headers` 槽位的宿主上加载
- **THEN** 注册返回 `0`，且后续每次 provider 请求前该处理器被调用

#### Scenario: 宿主缺少槽位
- **WHEN** 插件在 `struct_size` 未覆盖该槽位的宿主上加载
- **THEN** 插件注册入口仍返回 `0`，不调用空指针，所有请求头与未加载插件时一致

### Requirement: 仅在检测到 billion-context 代理时注入请求头

插件 SHALL 在 `baseUrl` 以 `/bili/<上游 URL>` 为首段路径，或环境变量 `BILLION_CONTEXT_PROXY` 非空时判定请求经 billion-context 代理；环境变量 `BILLION_CONTEXT_PLUGIN=0` MUST 使插件停止注入。未检测到代理时，插件 MUST 返回空结果（不修改任何请求头）。

#### Scenario: 通过 baseUrl 前缀检测代理
- **WHEN** 信封 `baseUrl` 为 `http://127.0.0.1:8080/bili/https://api.example.com/v1`
- **THEN** 插件返回包含 `x-bili-plugin-*` 头的补丁

#### Scenario: 通过环境变量检测代理
- **WHEN** 信封 `baseUrl` 不含 `/bili/` 前缀，但 `BILLION_CONTEXT_PROXY=http://127.0.0.1:8080`
- **THEN** 插件返回包含 `x-bili-plugin-*` 头的补丁

#### Scenario: 未检测到代理
- **WHEN** `baseUrl` 不含 `/bili/` 前缀且 `BILLION_CONTEXT_PROXY` 未设置
- **THEN** 插件返回 `{}`，请求头不变

#### Scenario: 总开关关闭
- **WHEN** `BILLION_CONTEXT_PLUGIN=0`，其余条件满足
- **THEN** 插件返回 `{}`，请求头不变

### Requirement: 会话头来源为宿主提供的会话 id

插件 SHALL 把 `x-bili-plugin-conversation` 设为信封中的 `sessionId`；`sessionId` 为 `null` 时 MUST NOT 打该头。插件 MUST NOT 自行生成或缓存会话 id。

#### Scenario: 有会话 id
- **WHEN** 信封 `sessionId` 为 `"abc-123"`
- **THEN** 补丁包含 `x-bili-plugin-conversation: abc-123`

#### Scenario: 无会话 id
- **WHEN** 信封 `sessionId` 为 `null`
- **THEN** 补丁不包含 `x-bili-plugin-conversation`，其余头照常注入

#### Scenario: 会话切换
- **WHEN** 同一进程内先后两次请求的信封 `sessionId` 分别为 `"s1"`、`"s2"`
- **THEN** 两次补丁的 `x-bili-plugin-conversation` 分别为 `s1`、`s2`

### Requirement: 注入模型信息头并跳过不安全的值

插件 SHALL 在 `contextWindow` 为正整数时注入 `x-bili-plugin-context-window`（取整），在 `maxTokens` 为正整数时注入 `x-bili-plugin-max-output`，并在 `model` 为 1 到 256 个可打印 ASCII 字符（不含空白）时注入 `x-bili-plugin-model`。任一值不满足条件时，插件 MUST 跳过该头而不是让整个补丁无效。

#### Scenario: 完整模型信息
- **WHEN** 信封 `contextWindow = 200000`、`maxTokens = 8192`、`model = "gpt-x"`
- **THEN** 补丁包含 `x-bili-plugin-context-window: 200000`、`x-bili-plugin-max-output: 8192`、`x-bili-plugin-model: gpt-x`

#### Scenario: 非 ASCII 模型 id
- **WHEN** 信封 `model = "浮生云算/gpt"` 且其余条件满足
- **THEN** 补丁不包含 `x-bili-plugin-model`，但仍包含 `x-bili-plugin-conversation` 与 `x-bili-plugin-context-window`

#### Scenario: 容量未知
- **WHEN** 信封 `contextWindow` 与 `maxTokens` 为 `null`
- **THEN** 补丁不包含 `x-bili-plugin-context-window` 与 `x-bili-plugin-max-output`

### Requirement: 标记头默认不注入且可显式开启

插件 MUST NOT 默认注入 `x-bili-plugin` 标记头；仅当环境变量 `RPI_BILI_PLUGIN_MARKER=1` 时注入，值为 agent 名称（默认 `rpi`，可由 `BILLION_CONTEXT_PLUGIN_AGENT` 覆盖）。

#### Scenario: 默认不打标记
- **WHEN** 检测到代理但未设置 `RPI_BILI_PLUGIN_MARKER`
- **THEN** 补丁不包含 `x-bili-plugin`

#### Scenario: 显式开启标记
- **WHEN** `RPI_BILI_PLUGIN_MARKER=1` 且检测到代理
- **THEN** 补丁包含 `x-bili-plugin: rpi`

### Requirement: 插件只覆盖不删除且每次请求无状态

插件返回的补丁 SHALL 只包含字符串值（设置/覆盖），MUST NOT 包含 `null`（删除）。插件 MUST NOT 在请求之间保留会影响补丁内容的状态。

#### Scenario: 不删除已有头
- **WHEN** 信封 `headers` 已含 `X-Tenant: a`，插件注入其头
- **THEN** 补丁中不含 `x-tenant`，请求仍携带 `X-Tenant: a`

#### Scenario: 不注入 purpose 头
- **WHEN** 插件注入请求头
- **THEN** 补丁不包含 `x-bili-plugin-purpose`

### Requirement: 插件可作为端到端验收载体

插件 SHALL 能被 rpi 作为 cdylib 加载，并使内置 OpenAI-compatible provider 发出的请求携带插件注入的头，同时保留原有 API key 认证头。

#### Scenario: 真实 rpi 进程对本地 mock 发请求
- **WHEN** 以 `RPI_BILI_PLUGIN_MARKER=1 BILLION_CONTEXT_PROXY=http://127.0.0.1:<port>` 启动 rpi 并加载插件，模型的 `baseUrl` 指向本地 mock server，发送一条消息
- **THEN** mock 收到的请求同时携带 `x-bili-plugin`、`x-bili-plugin-conversation`（等于该会话 id）、`x-bili-plugin-context-window`、`x-bili-plugin-model` 与 `Authorization: Bearer <api key>`
