# 记忆文件模板（单 agent）

> 本地 agent 记忆里单个记忆文件的填写模板。
> 字段规范与核验纪律见 [single-agent-memory.md](./single-agent-memory.md)。

```markdown
---
name: 短横线小写-唯一标识
description: 一句话说明这条记忆的用途（用于判断何时相关）
metadata:
  node_type: memory
  type: feedback            # 必填，从 user | feedback | project | reference | lesson 选一
  originSessionId: 创建会话的UUID   # 必填，复制创建此记忆的会话 UUID
trust: unreviewed           # reviewed 仅当 primary user 明确确认后改，并补 verified_at
status: active              # active | superseded | rejected
# verified_at: "YYYY-MM-DD" # 仅 trust=reviewed 时填，格式 YYYY-MM-DD（建议带引号）
# confidence: 0.8           # 可选，0-1，仅 feedback/lesson（经验强度，与 trust 正交）
# evidence: "primary user 于 YYYY-MM-DD 明确纠正过…"  # 可选，记录确认/纠正证据
---

# 标题

规则正文…（user：身份/偏好；feedback：反馈与偏好；project：项目事实；reference：外部入口；lesson：踩坑教训）

**Why:** …（feedback/project 类写背景动机）

**How to apply:** …（何时生效、如何应用，用 [[name]] 关联相关记忆）

> 字段规范与核验纪律见 single-agent-memory.md。
```

## kind 说明

| kind | 存放内容 |
|------|----------|
| `user` | 身份、角色、目标、职责、知识 |
| `feedback` | primary user 反馈/偏好（可加 confidence + evidence） |
| `project` | 进行中项目的事实与动机（变化快） |
| `reference` | 外部系统中"去哪找最新信息"的指针 |
| `lesson` | 面向本 agent 自身行为的踩坑教训 |

## 生命周期

- 默认 `trust: unreviewed`；只有 primary user 明确确认才升为 `reviewed`。
- 被证伪 → `status: rejected`；被取代 → `status: superseded`（新记忆 links 指向旧记忆）；长期未用 → 标 superseded 或归档。
- 禁存凭据：不写 API key、token、密码、私钥。
