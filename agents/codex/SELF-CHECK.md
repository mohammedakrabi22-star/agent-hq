# TASK-002 Codex 客户端自检

- 登录方式：官方 CLI 的 `codex login status` 返回 `Logged in using ChatGPT`。据用户说明，登录时使用了设备码。
- 客户端版本：`codex --version` 默认返回 `codex-cli 0.164.0-alpha.9`。据用户说明，预装版缺少 code-mode 宿主组件，随后在 `~/workspace/tools/codex-cli` 安装了官方 CLI。将该目录下的 `node_modules/.bin` 放在 PATH 首位后，同一命令返回 `codex-cli 0.180.0`。
- 当前分支：`git branch --show-current` 返回 `codex/task-002-smoke-test`，符合本次指定的 `member/task-number-description` 格式，与 `AGENTS.md` 中的分支规范不同。
- 已读文件：`AGENTS.md`、`STATUS.md`、`tasks/queue/TASK-002-client-collaboration-smoke-test.md`。
- 仓库结构：执行 `ls -d tasks/queue knowledge projects agents/codex docs acceptance handovers .github`，列出的 8 个路径均存在。
