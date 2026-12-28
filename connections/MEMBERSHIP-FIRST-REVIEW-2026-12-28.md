# 会员账号优先核查（2026-12-28）

用户约束：优先用现有官方会员账号授权；暂时不产生额外费用；不模拟连接。
结论：本轮未连接任何新成员，未产生费用。Muse 无 ChatGPT/Claude/Gemini/DeepSeek/Antigravity 内置连接器，自定义连接器目录为空。

## Muse 连接器现状
- 系统连接器目录共 368 个，无上述五平台的内置连接器（检索无匹配）。
- 可作协作底座的已核查连接器：Zapier（官方 MCP，未连接）、GitHub（官方 MCP，未连接）、Notion、Slack、Linear、Google Drive/Docs（状态未逐一核查）。
- 自定义连接器能力：支持 API Key 与 OAuth 2.0 授权码流程，密钥经安全页面录入、存于安全连接，助手脚本只拿到代理凭证；支持连接远程 MCP 服务器。不支持：密码登录、Session Cookie、请求签名、多密钥方案——因此不能用网页版登录态冒充连接。

## 逐平台（会员优先）

### ChatGPT（OpenAI）
- 会员授权：Sign in with ChatGPT 可让参与工具使用 Plus/Pro 等计划额度，但仅限 OpenAI 批准的参与应用；Muse 不在已知参与名单中，不能直接借用。
- 本机路径：Codex 可用 ChatGPT 账户登录使用计划额度；本机有 codex-cli，未登录。用户授权登录后可真实协作，属计划内额度。
- API：与订阅分开计费，Plus 不含 API 额度；Pro/Business 可能有月度 API 额度权益（需领取）。无额度时调用 API 会产生额外费用——本轮不做。

### Claude（Anthropic）
- 会员授权：Claude Code 官方支持 Pro/Max/Ultra 订阅登录；但第三方应用不得代收 Claude.ai 登录或转路由订阅凭证。合规路径是运行官方 Claude Code 并由用户本人登录。
- 本机状态：claude CLI 未安装。
- API：与订阅分开计费，Pro 不含 API 额度；Max/Ultra/Team 可能有月度 API 额度。无额度时 API 产生额外费用——本轮不做。

### Gemini（Google）
- 会员授权：Google AI 订阅提升 Gemini 应用/AI Studio 界面额度，不等于 API 用量。
- 零额外费用路径：Gemini API 有免费层，AI Studio 可创建免费 API Key（部分模型、有限额；免费层数据使用条款需注意）。这是当前唯一可零费用真实 API 连接的成员，待用户决定是否创建密钥。
- 本机状态：gemini CLI 未安装。

### DeepSeek
- 会员：网页/App 聊天免费，但无可授权给第三方的会员连接方式。
- API：无免费层，预充值按量计费——与「不产生额外费用」冲突，本轮不做。

### Antigravity（Google）
- 会员授权：个人 Google 账户有 $0 层（周额度），Google AI Pro/Ultra 提升额度；但它是本地/云端智能体应用，无核实到的公开远程调用 API，Muse 无法直接派单给它。
- 协作方式：用户本地运行 Antigravity，经共享仓库/交接文件协作；它可连接 MCP 服务器（反向）。本机未安装 agy。

## 零费用真实协作的可行组合（待用户选择）
1. Gemini 免费层 API Key → 自定义连接器（真实 API 连接，零费用，有限额）。
2. Codex 本机登录 ChatGPT 账户（计划内额度）→ 编码成员真实可用。
3. 安装 Claude Code 并由用户登录订阅（若有 Pro 以上）→ 审查/编码成员真实可用。
4. Antigravity 用户本地运行 + GitHub/共享文件交接（需先连接 GitHub 连接器，免费）。
5. DeepSeek 暂缓，直到接受小额预充值。
