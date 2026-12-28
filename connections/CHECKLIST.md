# 连接清单（真实通信路径）

核查日期：2026-12-28。核查方式：Muse 连接器目录检索（无上述 LLM 的内置连接器）+ 官方文档公开信息。
结论：GPT / Claude / Gemini / DeepSeek 走「官方 API + Muse 自定义连接器」；Codex 走本地 CLI 登录；Antigravity 无公开调用 API。

## 逐个成员

### GPT（OpenAI）
- 官方 API 主机：`api.openai.com`；鉴权：`Authorization: Bearer <API Key>`
- 接入方式：自定义连接器 `custom.openai`，密钥经安全页面录入
- 待用户：提供 OpenAI API Key（在 platform.openai.com 创建，需开通计费）
- 验证标准：一次真实模型调用成功，记录模型名与响应 ID 后才改「已连接」

### Codex（OpenAI）
- 形态：CLI / IDE / 云端编码智能体，非独立模型 API；底层模型经 OpenAI 账户
- 本机状态：`codex-cli 0.164.0-alpha.9` 已存在，无登录配置证据
- 接入方式：用户授权后在本机完成 Codex 登录，或用户在自己机器运行并回传 diff/日志
- 注意：登录涉及用户 OpenAI/ChatGPT 账户，必须用户本人操作或明确授权；未验证前不派真实编码任务

### Claude（Anthropic）
- 官方 API 主机：`api.anthropic.com`；鉴权：`x-api-key` 请求头（另需 anthropic-version 头）
- 附加：Messages API 支持连接远程 MCP 服务器（工具调用）
- 接入方式：自定义连接器 `custom.anthropic`
- 待用户：提供 Anthropic API Key（Claude Console 创建）

### Gemini（Google）
- 官方 API 主机：`generativelanguage.googleapis.com`；鉴权：`x-goog-api-key` 请求头
- 接入方式：自定义连接器 `custom.gemini`
- 待用户：提供 Gemini API Key（Google AI Studio 创建）

### Antigravity（Google）
- 形态：智能体 IDE / 应用 / CLI，是 MCP 客户端
- 核查结果：未核实到官方公开的「远程调用 Antigravity 智能体」API
- 可行协作：① 用户本地运行 Antigravity，通过共享仓库/交接文件协作；② 未来我们暴露 MCP 服务器供 Antigravity 连接（反向）；③ 在此之前仅作模拟/手动成员

### DeepSeek
- 官方 API 主机：`api.deepseek.com`；鉴权：`Authorization: Bearer <API Key>`；OpenAI/Anthropic 兼容格式
- 接入方式：自定义连接器 `custom.deepseek`
- 待用户：提供 DeepSeek API Key（platform.deepseek.com 创建）

## 连接顺序建议

1. 先接一个主力（Claude 或 GPT）跑通全流程：派单 → 真实响应 → 审查 → 验收。
2. 再接 DeepSeek 做低成本批量任务，Gemini 做多模态/研究。
3. Codex 登录验证后接编码流水线；Antigravity 保持手动交接。
