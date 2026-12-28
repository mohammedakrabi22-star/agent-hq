# 成员注册表

状态定义：
- `已连接` = 已用官方路径完成至少一次真实调用并记录证据
- `可连接` = 官方 API 存在，等待用户提供密钥走安全连接流程
- `本地未验证` = 本机有工具，但无登录/调用证据
- `模拟/手动` = 无公开调用 API，只能模拟占位或手动交接，产出不得冒充真实成员成果

| 成员 | 拟任角色 | 官方连接路径 | 当前状态 | 证据 |
|---|---|---|---|---|
| Muse（调度中心） | 调度、整合、验收把关 | 本机运行 | 已连接 | 本对话 |
| GPT（OpenAI） | 策划、文案、系统设计 | OpenAI 官方 API（api.openai.com，Bearer API Key），自定义连接器 | 可连接 | 无密钥，未调用 |
| Codex（OpenAI） | 编码、重构、测试 | Muse / SDK（本机或用户机器），或经 OpenAI API 调用模型；Codex 本身是 MCP 客户端 | 本地未验证 | 本机有 codex-cli 0.164.0-alpha.9，无登录配置 |
| Claude（Anthropic） | 长文设计、代码审查、叙事 | Anthropic 官方 API（api.anthropic.com，x-api-key），支持远程 MCP 连接器，自定义连接器 | 可连接 | 无密钥，未调用 |
| Gemini（Google） | 多模态、资料研究、世界观扩展 | Gemini 官方 API（generativelanguage.googleapis.com，x-goog-api-key），自定义连接器 | 可连接 | 无密钥，未调用 |
| Antigravity（Google） | 本地 IDE 内编码协作 | 无核实到的公开「调用 Antigravity 智能体」API；它是 MCP 客户端，可反向连接我们暴露的 MCP 服务器，或在用户本地手动协作 | 模拟/手动 | 未安装于本机（agy 未找到） |
| DeepSeek | 低成本推理、代码与文本批量任务 | DeepSeek 官方 API（api.deepseek.com，Bearer，OpenAI/Anthropic 兼容格式），自定义连接器 | 可连接 | 无密钥，未调用 |

## 重要区分

- ChatGPT / Claude.ai / Gemini 网页版订阅 ≠ API 额度。API 需单独开通并按量计费（以各平台官方说明为准）。
- MCP 的方向通常是「给模型接工具」，不是「调用模型」。GPT/Claude 的 API 可连接远程 MCP 服务器；Codex/Antigravity 是 MCP 客户端（宿主）。
- 在成员变为「已连接」之前，派给它的任务一律处于「待派发（模拟）」状态，不得进入「进行中/已完成」。
