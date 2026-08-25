# 记忆索引

> 共享记忆根目录的入口。启动必读本文件 + [DAILY_BRIEF.md](DAILY_BRIEF.md)。
> 其余文件按任务需要读取；运行时状态必须动态核验。

## 入口文件

- [今日简报](DAILY_BRIEF.md) — 启动快照、待办和待实时核验状态
- [共享记忆指南](SHARED_MEMORY_GUIDE.md) — 规范、分级模板、安全与审计规则
- [跨会话待办](TODO.md) — 责任方与外部动作
- [Bug 与教训](BUGS.md) — 真实 Bug ID 索引
- [结束前清单](CHECKLIST.md) — 安全、关联、审计、状态与通信闭环

## 会话记录 `sessions/`

- [YYYY-MM-DD](sessions/YYYY-MM-DD.md) — 一句话摘要

> 容量规则：达到 **10 条**必须审计预警并规划归档；**15 条为硬上限**，新增前先归档最旧记录至 `archive/YYYY-QN/`。

## 项目 `projects/`

- [项目名](projects/<kebab-case>.md) — 一句话定位

## Bug 快速索引

- [BUG-YYYYMMDD-N](BUGS.md#bug-YYYYMMDD-N-标题) — 一句话

## 审计 `audits/`

- [YYYY-MM-DD](audits/YYYY-MM-DD.md) — 一句话

## 决策日志 `decisions/`

- [YYYY-MM-DD-<kebab-case>](decisions/YYYY-MM-DD-<kebab-case>.md) — 一句话

## 工具 `tools/`

- [工具名](tools/<kebab-case>.md) — 用法一句话

## 参考资料 `references/`

- [协作协议](references/collab-protocol.md) — 分工、通道、裁决
- [用户档案](references/user_profile.md) — 个人信息（本地/私密）

## 归档

- `archive/YYYY-QN/` — 季度归档；归档前后更新本索引
