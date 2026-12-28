# DeepSeek 接入说明（自动调用，待授权）
- 用户持有 DeepSeek API Key，但已明确：暂不调用，等待授权。任何调用前必须经用户当次批准并报告预计费用。
- 获授权后路径：自定义连接器（api.deepseek.com，Bearer，密钥经安全页面录入），任务分支 `agent/deepseek/TASK-<编号>-<slug>`，产出经审查才合并。
- 当前状态：未接入，不得派单，不得标记工作中。
