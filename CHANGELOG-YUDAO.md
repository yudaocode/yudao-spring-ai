# 芋道兼容版变更日志

## 2.1.1-jdk17-preview-20261206

- 目标环境为 Spring Boot 3.5.15 和 JDK 17、25。
- 为 `DeepSeekChatOptions` 增加 `extraBody`，让复用 DeepSeek 适配器的供应商可传自定义思考参数。同步和流式请求使用同一套 JSON 合并逻辑。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `863605e048a4`。

## 2.1.1-jdk17-preview-20261205

- 目标环境为 Spring Boot 3.5.15 和 JDK 17、25。
- 修复 `DeepSeekChatModel` 的同步和流式请求遗漏 `UserMessage` 图片的问题。图片字节会编码成 Base64 data URL，也可传入公开 HTTP(S) 图片 URL。保留已有的文本、工具调用和推理内容处理。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `1e529f3c3c64`。

## 2.1.1-jdk17-preview-20261202
- 目标环境为 Spring Boot 3.5.15 和 JDK 17、25。
- 同步 Gemini 流式结束原因。结束原因仅在服务端实际返回时设置，并覆盖无结束原因的中间消息。
- 上游提交 `1a48a5b0e7d2`，兼容分支提交 `da0eb8c93020`。

## 2.1.1-jdk17-preview-20261128

- 目标环境为 Spring Boot 3.5.15 和 JDK 17、25。
- 更新 MCP 扫描与 STDIO 生命周期、Anthropic 工具输入 Schema 和 OpenAI Responses。Boot 2、3 保留 Jackson 2 适配。
- 上游提交 `ea0cc8cf7f72`，兼容分支提交 `5407b3c01cca`。
