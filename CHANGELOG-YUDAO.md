# 芋道兼容版变更日志

## 未发布（2026-12-19）

- 与 AgentScope 对齐 OpenAI Java SDK 5.0.1，适配聊天、流式工具调用、Responses、决策、音频、图像、向量与审核。保留供应商扩展字段，过滤 JSON 空值。
- Boot 2 消费测试检查 Micrometer、Kotlin 和 OkHttp，避免引入两套 Okio。
- Boot 2.7.18 / JDK 8 完成五库组合验证。OpenAI 模型和自动配置共 482 项测试通过。

## 2.1.2-jdk8-preview-20261218

- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- 上游提交 `2d24f3c10abd`，兼容分支提交 `fbc41b5f80c2`。
- BOM 纳入 Google GenAI Decision 模型及其 Starter。
- 已从 Maven Central 逐一回读主 JAR 与 POM，SHA-256 均与签名清单一致。
- Boot 2 / JDK 8 全量回归（2026-12-18）覆盖 204 个模块，修复后分批安装通过，8,495 项通过、17 项跳过。HTTP 请求取消移到同步块外，消除超时与响应处理之间的死锁。MCP 先发送排队的进度事件再结束响应。JDBC 会话兼容 HSQLDB 的空时间戳。超时场景重复 5 次，并用 AgentScope 的 Kubernetes 沙箱测试复验。

- 同步 Spring AI 上游 `2d24f3c10`，开发版为 `2.1.2-jdk8-SNAPSHOT`。本分支使用 Spring Boot 2.7.18，在 JDK 8 上通过 146 项定向测试。新增 Google GenAI Decision 模型，MCP 支持限制请求体大小。
- 回归覆盖 DeepSeek 图片与自定义请求、Google 嵌入用量、MCP 请求大小和 stdio 子进程、Redis 向量存储及 JDBC 会话事务管理。

## 2.1.1-jdk8-preview-20261206

- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- 为 `DeepSeekChatOptions` 增加 `extraBody`，让复用 DeepSeek 适配器的供应商可传自定义思考参数。同步和流式请求使用同一套 JSON 合并逻辑。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `76f0cee66dc6`。

## 2.1.1-jdk8-preview-20261205

- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- 修复 `DeepSeekChatModel` 的同步和流式请求遗漏 `UserMessage` 图片的问题。图片字节会编码成 Base64 data URL，也可传入公开 HTTP(S) 图片 URL。保留已有的文本、工具调用和推理内容处理。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `7e6029a1c4a6`。

## 2.1.1-jdk8-preview-20261202
- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- 同步 Gemini 流式结束原因。结束原因仅在服务端实际返回时设置，并覆盖无结束原因的中间消息。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `c16067ce66a1`。

## 2.1.1-jdk8-preview-20261128

- 目标环境为 Spring Boot 2.7.18 和 JDK 8。
- 更新 MCP 扫描与 STDIO 生命周期、Anthropic 工具输入 Schema 和 OpenAI Responses。Boot 2、3 保留 Jackson 2 适配。
- 上游提交 `ea0cc8cf7f72`，兼容分支提交 `e0c4165a04d3`。
