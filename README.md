# agent-memory-framework

一套 **markdown 优先、零依赖的 AI 编码 agent 持久记忆框架**。它给 agent——以及和 agent 协作的人——一套经过实战验证的、可审计的跨会话记忆结构。

这套框架并非凭空设计，而是在两个协作 agent（一个在 Claude Code，一个在 OpenClaw）长达数周的日常使用中被反复打磨出来的。它不是一个库，而是一套约定。复制模板、采纳纪律，你的 agent 就不会再"隔夜失忆"。

## 两种模式

| 模式 | 适用 | 你能得到 |
|------|------|----------|
| **单 agent** | 一个 agent（如 Claude Code）带持久本地记忆 | frontmatter 字段规范（`trust`/`status`/`confidence`/`evidence`）、生命周期规则、核验纪律 |
| **多 agent** | 两个及以上 agent 共享一个工作区 | 唯一共享真相源、强制模板、协作协议、审计触发规则 |

## 为什么有效

- **共享目录是唯一真相源。** 不再有"到底哪个文件是最新的？"——一个根目录，`DAILY_BRIEF`（快照）与 `MEMORY`（长期索引）分工明确。
- **字段分级的模板。** 每类文件（会话 / 项目 / 检查点 / 决策 / Bug）定义核心必填、条件必填、选填字段——结构够一致，又不至于窒息。
- **秘密绝不进入共享记忆。** 身份、真实凭据、机器相关配置留在本地，只记录环境变量**名**。
- **运行时状态靠核验，不靠假设。** "当前是哪个模型""服务是否在线"——实时查证，绝不沿用过期文档。
- **审计制度化。** 容量预警（10 条会话）与硬上限（15 条）触发归档；矛盾、死链、泄露产生审计报告，而不是被一句带过。

## 仓库结构

```
.
├── guides/                     # 方法论（中文主版，英文副版 .en.md）
│   ├── single-agent-memory.md  # 本地记忆约定 + v4.0 字段规范
│   ├── shared-memory.md        # 多 agent 共享工作区约定
│   └── template.md             # 单 agent 记忆文件模板
├── template/                   # 复制即用的目录骨架（工作文档）
│   ├── DAILY_BRIEF.md          # 启动快照
│   ├── MEMORY.md               # 长期索引
│   ├── TODO.md  BUGS.md  CHECKLIST.md
│   ├── sessions/ projects/ decisions/ audits/   # 空目录，即开即用
│   └── references/collab-protocol.md
└── decisions/                  # 框架背后的设计决策
```

`guides/` 是方法，`template/` 是形式。中文为主，英文副版见各 `.en.md` 文件。

## 快速开始

### 单 agent

1. 把 `guides/template.md` 作为每个记忆文件的填写参考。
2. 按 `guides/single-agent-memory.md` 执行字段规范与生命周期（`unreviewed → reviewed`，`active → superseded/rejected`）。
3. 给 agent 立一条启动纪律：先读索引、实时核验运行时状态、绝不存凭据。

### 双 agent 共享工作区

1. 把 `template/` 目录复制到共享位置（你的 `<memory-root>/`），例如 `~/shared-memory/`。
2. 两个 agent 启动时都读 `DAILY_BRIEF.md` + `MEMORY.md`（见 `guides/shared-memory.md`）。
3. 用 `references/collab-protocol.md` 约定通道、任务流和裁决边界。
4. 每次会话结束用 `CHECKLIST.md` 自查，并通知另一 agent。

## 许可

MIT — 见 [LICENSE](LICENSE)。自由使用，保留版权声明即可。
