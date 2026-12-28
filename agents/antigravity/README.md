# Antigravity 接入说明（客户端协作）
- 前置：Google 账户（$0 层可用，Google AI 会员提升额度）；在用户本地机器运行，本机未安装 agy。安装前需用户确认。
- 无公开远程调用 API：调度中心不能直接派单，靠仓库任务队列同步。
- 接入步骤：1) 本地安装并登录 Antigravity；2) 克隆本仓库为工作区；3) 读 `AGENTS.md`/`STATUS.md`；4) 认领任务；5) 在 `agent/antigravity/TASK-<编号>-<slug>` 分支提交并开 PR。
- 职责（拟任）：IDE 内编码协作、原型搭建。
