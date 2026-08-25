# 单 agent 记忆指南（v4.0）

> 单个 AI 编码 agent（如 Claude Code）的持久记忆约定。
> 这是框架中"本地记忆"的一半——多 agent 一半见 [shared-memory.md](./shared-memory.md)。

## 启动流程

1. **先加载身份与双形态规则**：读身份文件和模型切换计划。
2. **再加载共享入口**（多 agent 场景）：读共享区的 `DAILY_BRIEF.md` 与 `MEMORY.md`。
3. **按需展开上下文**：只在任务相关时读取最新或指定的 `sessions/`、`TODO.md`、`BUGS.md`、项目记录及协作协议。
4. **最后查看本地索引**：读本地 `MEMORY.md`，仅用于定位本 agent 专属规则和历史归档。

## 核验原则

- 共享内容是真相源；本地条目是本 agent 专属适配器或指针。
- 不从静态记忆、旧 session、文件标题或历史配置推断当前模型、形态、服务、插件、端口或运行状态。
- 涉及"当前""已启用""正在运行"等结论时，先查询运行时、CLI 或权威状态文件。
- 历史归档保留当时语境，不作为当前事实。

## 记忆维护

- 通用写入格式与治理遵循共享记忆指南。
- 上下文接近上限或 primary user 要求总结时，按共享指南写检查点或 session。
- 重要决策及时写入共享真相源；本地只保留本 agent 专属稳定规则和必要入口。
- 本地活跃记忆文件（不含 `archive/`）控制在固定预算内；新增前优先合并、改为指针或归档。

## 记忆字段规范（v4.0）

每个记忆文件使用以下 frontmatter 字段：

| 字段 | 取值 | 说明 |
|------|------|------|
| `name` | kebab-case | 记忆唯一标识 |
| `description` | 一句话 | 用于判断相关性 |
| `metadata.type` | user / feedback / project / reference / lesson | 记忆类型 |
| `trust` | unreviewed / reviewed | 核验等级，见下 |
| `status` | active / superseded / rejected | 生命周期，见下 |
| `confidence` | 0–1（可选） | 仅 feedback/lesson；与 trust 正交 |
| `evidence` | 文本（可选） | 记录 primary user 何时确认/纠正 |

**trust 规则**

- 默认 `unreviewed`，只作参考、不作为硬规则执行。
- 仅当 primary user 明确确认（如"记住了""这条对"）才标 `reviewed`，并附 `verified_at`（格式 `YYYY-MM-DD`，建议带引号避免被 strict YAML 解析为日期对象）。
- 各 agent 之间不互相背书：不得自行把对方的记忆标为 `reviewed`。

**status 规则**

- `active`：当前有效。
- `superseded`：被新记忆取代（新记忆用 links 指向旧记忆）。
- `rejected`：被证伪或被 primary user 否定（与 superseded 区分，可能没有后继记忆）。

**读取纪律**：`reviewed` 可作稳定依据；`unreviewed` 只参考不硬执行；`superseded` / `rejected` 不使用。

## 核验与遗忘纪律

- 定期核验记忆（对齐共享审计节奏，约每 3–5 会话或 7 天）。
- 被推翻/被证伪 → `status: rejected`；被新版本取代 → `status: superseded`；长期未用 → 标 superseded 或移入 archive。
- 写入新记忆前自查：这是 primary user 确认过的，还是我推测的？据此定 trust。
- **禁存凭据**：记忆内容不写 API key / token / 密码 / 私钥（沿用共享纪律）。

## kind 说明

- `feedback`：primary user 反馈/偏好（可加 confidence + evidence）。
- `lesson`：踩坑教训，面向本 agent 自身行为经验；与共享区 BUGS.md 的根因教训划清边界，避免双写。
- `project` / `reference` / `user`：维持不变。

## 与另一 agent 协作

- 保持与其他 agent（如 OpenClaw 的 `main` agent）的稳定连接入口。
- 协作政策以共享协作协议为准；任务格式以有效任务板为准。
- 会话结束按共享结束流程执行，并通知另一 agent。
