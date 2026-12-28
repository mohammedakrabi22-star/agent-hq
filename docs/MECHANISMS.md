# Agent HQ 机制总览 V1.0

## 1. 项目任务队列
- 主队列：GitHub Issues，标签体系：`task` `bug` `review` `acceptance` `aetherspan` `blocked`，状态标签 `status:待认领/进行中/待审查/待验收/已验收/已驳回`。
- 镜像：`tasks/queue/TASK-<编号>-<slug>.md`，与 Issue 互链；无 GitHub 访问的客户端读镜像文件。
- 任务单必填：目标、输入、交付物、验收标准（预先写明）、负责人、分支。

## 2. 成员职责
见 `members/registry.md` 与 `agents/<名称>/README.md`。职责是拟任，成员真实接入后生效。

## 3. 共享知识库
- `knowledge/`：决策记录（ADR）、术语表、参考资料索引。每条注明来源与可信度（官方/真实产出/草案）。

## 4. 文件交接
- 一切交接经仓库文件 + PR，不用聊天记录当交接凭证。交接单模板 `templates/handover.md`。

## 5. 版本记录
- git 提交历史为唯一版本真相；里程碑打 tag（如 `aetherspan-m0`）；`CHANGELOG.md` 记录系统级变更。

## 6. 问题追踪
- GitHub Issues 标签 `bug`/`blocked`；阻塞问题必须写明阻塞方与解除条件。

## 7. 成果验收
- 验收单 `acceptance/`，逐项对照验收标准并附证据（提交哈希、测试输出、截图路径）。
- 验收人：用户，或 Muse 按标准核查后报用户确认。无证据不验收、不合并。

## 8. 分支与合并
- 见 `AGENTS.md` 分支规范。`main` 只接受 PR；审查者≠作者；CI/测试结果附在 PR。
- 免费层私有仓库的分支保护强制力待 GitHub 连接后核实；在此之前靠协议+审查记录约束，违规提交可由 git 历史追溯回滚。

## 9. 自动化演进路线
- V1.0（当前）：真实任务同步、文件共享、版本管理（GitHub 底座）。
- V1.1：成员逐个真实接入（Codex 登录、Claude Code 安装登录、Antigravity 本地克隆）。
- V2：DeepSeek API 获授权后自动派单；GitHub Actions 做基础检查（免费额度内）。
