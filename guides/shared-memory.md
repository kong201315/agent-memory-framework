# 共享记忆指南

> Agent A (Claude Code) & Agent B (OpenClaw) 统一记忆系统。
> 一套 markdown 优先的共享工作区：多个 AI agent 把事实、决策、Bug、待办与会话持久化到唯一真相源。

## 核心原则

1. **共享目录为唯一真相源** — `<memory-root>/`。
2. **启动先对齐** — 必读 [DAILY_BRIEF.md](DAILY_BRIEF.md) + [MEMORY.md](MEMORY.md)，再按任务需要读最新 session、[TODO.md](TODO.md)、[BUGS.md](BUGS.md) 和项目档案。
3. **结束后闭环** — 写 session、更新相关索引/状态、按 [CHECKLIST.md](CHECKLIST.md) 自查并通知对方。
4. **关键事实即时记** — 决策、Bug、跨会话待办和安全事件不得只留在对话中。
5. **共享稳定事实，不共享秘密** — 身份、真实凭据和各自本地配置留本地。
6. **运行时状态动态核验** — 服务、端口、当前模型、当前形态等不能凭旧文档断言。

## 共享边界与敏感信息

| 不共享 | 处理方式 |
|--------|----------|
| API key、token、密码、Cookie、私钥、完整连接串 | 只记录本地环境变量名和配置方法；真实值放本地 `.env`/密钥管理器 |
| 固定模型值及机器相关运行配置 | 记录"由本地 env 配置"，需要时实时读取并核验 |
| 身份设定、SOUL、各自 MEMORY_GUIDE | 留在各 agent 本地 |
| 未经核验的运行时状态 | 标记"待主代理实时核验"，不得沿用旧 session 结论 |

发现共享区误存秘密时：立即最小脱敏、只用文件名方式扫描同类泄露、在 [BUGS.md](BUGS.md) 记录真实 Bug ID、在 [TODO.md](TODO.md) 建立外部轮换待办，并生成审计报告。脱敏不能撤销已经暴露的凭据，必须由 primary user 在服务商侧轮换。

**双形态规则**：稳定的双形态能力、切换协议可以记录；"当前是哪一形态"属于运行时状态，必须动态核验。

## 目录与命名

```text
shared-memory/
├── DAILY_BRIEF.md
├── MEMORY.md
├── SHARED_MEMORY_GUIDE.md
├── CHECKLIST.md
├── TODO.md
├── BUGS.md
├── audits/YYYY-MM-DD.md
├── sessions/YYYY-MM-DD[_N].md
├── projects/<kebab-case>.md
├── decisions/YYYY-MM-DD-<kebab-case>.md
├── references/<kebab-case-or_snake_case>.md
├── tools/<kebab-case-or-snake_case>.md
└── archive/YYYY-QN/
```

- 普通文件名允许 ISO 日期、英文 kebab-case；兼容已有英文下划线命名。
- session 固定允许 `YYYY-MM-DD.md`、`YYYY-MM-DD_N.md`；同日按下一个可用编号创建，不覆盖。
- `related_sessions` 填 session 文件的 stem（无 `.md`、无路径），例如 `2026-07-31_2`。
- Markdown 文件间使用能从当前文件解析的真实相对链接；不使用 `[[...]]` 伪链接。
- Bug 引用使用已存在的真实 ID，例如 `[BUG-20260731-1](BUGS.md#bug-20260731-1-...)`；不得自造短 ID。
- 历史 sessions/decisions 不因模板升级批量回写；仅在安全脱敏等必要情况下做最小修改。

## 模板字段分级

每种文件类型都有核心必填 / 条件必填 / 选填字段。

### 会话总结 `sessions/`

**核心必填**：frontmatter 的 `author/type/date/summary`；完成事项；当前状态；改动文件；下次待办；通知对方。

**条件必填**：涉及项目时列项目链接；发现 Bug 时列真实 Bug ID；有安全或运行状态问题时写核验结果/待办；有新决策时写决策及原因。

**选填**：验证命令、补充背景、未改变文件说明。

```markdown
---
author: agent-a | agent-b
type: session
date: YYYY-MM-DD
summary: 一句话描述
---

# 会话总结 YYYY-MM-DD[_N]

## 完成事项
- 事项 — 文件/结果

## 关键决策（条件）
- 决策：原因

## 当前状态
| 服务/项目 | 状态 | 核验依据 |
|-----------|------|----------|
| xxx | 待实时核验 | 不沿用旧记录 |

## 改动文件
| 文件 | 操作 | 摘要 |
|------|------|------|

## 下次待办
- [ ] 责任方 + 事项

## 通知对方
- [ ] 已通过有效通信通道通知；未响应则记录升级路径
```

### 项目档案 `projects/`

**核心必填**：`author/type/date/updated/summary/related_sessions`；定位/路径；阶段；当前进度。

**条件必填**：技术栈、运行方式、已知问题、安全配置说明、关联 Bug/决策。

**选填**：设计规范、历史成果、参考材料。

```markdown
---
author: agent-a | agent-b
type: project
date: YYYY-MM-DD
updated: YYYY-MM-DD
summary: 一句话且与正文状态一致
related_sessions:
  - YYYY-MM-DD_N
---

# 项目名
- **路径**: ...
- **定位**: ...
- **阶段**: 进行中/已完成/暂停/待实时核验

## 当前进度
- 已有证据支持的事实

## 本地运行配置（条件）
- 只写 env 变量名和配置方式，不写值

## 相关记忆
- 使用从项目档案可解析的相对链接，指向已存在的 session 文件
```

### 检查点 `sessions/*_checkpoint_N.md`

**核心必填**：`author/type/date/summary`；当前工作；已完成；当前状态。

**条件必填**：关键决策、敏感信息处置、未完成待办。

**选填**：精简文件清单。检查点是临时快照，应尽快被正式 session 吸收或归档。

### 决策日志 `decisions/`

**核心必填**：`author/type/date/summary`；背景；决定；原因；影响。

**条件必填**：关联项目/session。

**选填**：备选方案和复核日期。仅记录跨项目或长期重大决策。

### Bug 条目 `BUGS.md`

**核心必填**：真实 ID `BUG-YYYYMMDD-N`、发现日期、现象、根因、修复/处置、文件、教训。

**条件必填**：凭据事件须增加轮换状态与审计链接；未修复项放"活跃 Bug"。

**选填**：验证方式、影响范围。

## 使用流程

### 启动（所有 agent 必做）
1. 必读 [DAILY_BRIEF.md](DAILY_BRIEF.md) + [MEMORY.md](MEMORY.md)。
2. 按当前任务需要读取：最新 session、[TODO.md](TODO.md)、[BUGS.md](BUGS.md)、对应 `projects/`。
3. 涉及服务、模型、端口或当前形态时实时核验；不能核验就明确标"待主代理实时核验"。

### 工作中
- 新 Bug/安全事件 → 更新 [BUGS.md](BUGS.md)。
- 跨会话或外部动作 → 更新 [TODO.md](TODO.md)。
- 项目事实变化 → 更新项目档案的 `updated/summary/阶段/related_sessions`。
- 新文件或入口变化 → 更新 [MEMORY.md](MEMORY.md)。
- 发现矛盾、泄露、死链或容量预警 → 必须生成 `audits/YYYY-MM-DD.md`，不能只在 session 口头带过。

### 结束（所有 agent 必做）
1. 创建下一个可用编号的 session。
2. 更新 DAILY_BRIEF、TODO、BUGS、项目档案和 MEMORY 中实际受影响的部分。
3. 对照 CHECKLIST 检查安全、链接、关联、容量、状态和通信闭环。
4. 通过当前有效通信通道通知对方；未确认则在 TODO/session 留痕，不把"已发送"写成"已确认"。

## 记忆审计

### 触发条件（三选一先到者）

| 触发 | 条件 |
|------|------|
| 频次 | 每 3–5 个 session 或每 7 天 |
| 容量预警 | `sessions/` 达 10 条时必须审计并规划归档 |
| 容量硬上限 | `sessions/` 最多 15 条；新增前先归档最旧记录 |
| 手动/事件 | 任一方发起，或发现秘密、矛盾、死链、错误 ID、状态过期 |

### 审计维度

- 新鲜度与运行时状态
- 文件间矛盾
- 冗余与归档
- 索引、相对链接、真实 Bug ID、`related_sessions` 完整性
- 敏感信息与本地/共享边界
- TODO、责任方和通信闭环

**有发现必须写审计报告**到 `audits/YYYY-MM-DD.md`，包含发现、已做行动、未完成项、责任方和结论；报告不得包含秘密。无发现可只在 session 记录"审计通过"。

## DAILY_BRIEF 与 MEMORY 分工

- DAILY_BRIEF：本轮启动快照、待办和需实时核验的运行状态。
- MEMORY：长期入口、最近 session 索引、项目/审计路径和 10/15 容量规则。
- 旧 session 只代表当时事实；当前状态以实时核验结果为准。
