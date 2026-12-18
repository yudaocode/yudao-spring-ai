# 芋道兼容版变更日志

## 未发布（2026-12-19）

- 与 AgentScope 对齐 OpenAI Java SDK 5.0.1，适配聊天、流式工具调用、Responses、决策、音频、图像、向量与审核。保留供应商扩展字段，过滤 JSON 空值。
- Boot 4.2.0、4.2.1 / JDK 25 完成五库组合验证。OpenAI 模型和自动配置共 482 项测试通过。

## 2.1.2-jdk25-preview-20261218

- 目标环境为 Spring Boot 4.2.1 和 JDK 17、25。
- 上游提交 `2d24f3c10abd`，兼容分支提交 `8d0d6b65a2f9`。
- BOM 纳入 Google GenAI Decision 模型及其 Starter。
- 已从 Maven Central 逐一回读主 JAR 与 POM，SHA-256 均与签名清单一致。
- Boot 4 / JDK 25 全量回归（2026-12-18）默认 186 个模块一次完成 clean install，8,076 项通过、17 项跳过。

- 同步 Spring AI 上游 `2d24f3c10`，开发版为 `2.1.2-jdk25-SNAPSHOT`。本分支使用 Spring Boot 4.2.1，在 JDK 25 上通过 144 项定向测试。新增 Google GenAI Decision 模型，MCP 支持限制请求体大小。
- 回归覆盖 DeepSeek 图片与自定义请求、Google 嵌入用量、MCP 请求大小和 stdio 子进程、Redis 向量存储及 JDBC 会话事务管理。

## 2.1.1-jdk25-preview-20261206

- 目标环境为 Spring Boot 4.2.0 和 JDK 17、25。
- 为 `DeepSeekChatOptions` 增加 `extraBody`，让复用 DeepSeek 适配器的供应商可传自定义思考参数。同步和流式请求使用同一套 JSON 合并逻辑。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `22a6b9feb616`。

## 2.1.1-jdk25-preview-20261205

- 目标环境为 Spring Boot 4.2.0 和 JDK 17、25。
- 修复 `DeepSeekChatModel` 的同步和流式请求遗漏 `UserMessage` 图片的问题。图片字节会编码成 Base64 data URL，也可传入公开 HTTP(S) 图片 URL。保留已有的文本、工具调用和推理内容处理。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `513d4bdf9220`。

## 2.1.1-jdk25-preview-20261202
- 目标环境为 Spring Boot 4.2.0 和 JDK 17、25。
- 同步 Gemini 流式结束原因。结束原因仅在服务端实际返回时设置，并覆盖无结束原因的中间消息。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `81fd6f2f2e99`。

## 2.1.1-jdk25-preview-20261128

- 目标环境为 Spring Boot 4.2.0 和 JDK 17、25。
- 更新 MCP 扫描与 STDIO 生命周期、Anthropic 工具输入 Schema 和 OpenAI Responses。Boot 2、3 保留 Jackson 2 适配。
- 上游提交 `ea0cc8cf7f72`，兼容分支提交 `0c3d78e65cb6`。
