# Codex CLI 接入说明（客户端协作）
- 前置：ChatGPT 会员账号；本机已有 codex-cli，未登录。登录由用户本人授权操作，属计划内额度，无额外费用。
- 接入步骤：1) `codex login` 用 ChatGPT 账户登录；2) 克隆本仓库；3) 读根目录 `AGENTS.md` 与 `STATUS.md`；4) 从 `tasks/queue/` 认领任务；5) 在 `agent/codex/TASK-<编号>-<slug>` 分支工作、提交、开 PR。
- 职责（拟任）：编码、重构、测试、工具链。
- 禁止：直接推 main；未经审查合并；虚报测试结果。
