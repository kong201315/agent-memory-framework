# Single-Agent Memory Guide (v4.0)

> The persistent memory conventions for a single AI coding agent (e.g. Claude Code).
> This guide is the "local memory" half of the framework — see [shared-memory.en.md](./shared-memory.en.md) for the multi-agent half.

## Startup flow

1. **Load identity & dual-form rules** first: read your identity file and your model-switch plan.
2. **Load shared entry points** (multi-agent only): read the shared `DAILY_BRIEF.md` and `MEMORY.md`.
3. **Expand context on demand**: read the latest or named `sessions/`, `TODO.md`, `BUGS.md`, project records and the collaboration protocol only when relevant to the task.
4. **Finally read the local index**: use your local `MEMORY.md` only to locate agent-specific rules and archived history.

## Verification discipline

- Shared content is the source of truth; local entries are agent-specific adapters or pointers.
- Do **not** infer the current model, form, service, plugin, port, or running state from static memory, old sessions, file titles, or historical config.
- Whenever a conclusion involves "current", "enabled", or "running", query the runtime, the CLI, or an authoritative state file.
- Historical archives preserve the context of their time; do not treat them as current facts.

## Memory maintenance

- General write format and governance follow the shared memory guide.
- When context is near its limit or the primary user asks for a summary, write a checkpoint or session per the shared guide.
- Write important decisions into the shared source of truth promptly; keep only stable, agent-specific rules and necessary entry points locally.
- Keep the active local memory files (excluding `archive/`) under a fixed budget; merge, convert to pointers, or archive before adding new ones.

## Memory field spec (v4.0)

Every memory file uses the following frontmatter fields:

| Field | Value | Notes |
|-------|-------|-------|
| `name` | kebab-case | unique identifier for the memory |
| `description` | one sentence | used to judge relevance |
| `metadata.type` | user / feedback / project / reference / lesson | memory kind |
| `trust` | unreviewed / reviewed | verification level, see below |
| `status` | active / superseded / rejected | lifecycle, see below |
| `confidence` | 0–1 (optional) | only for feedback/lesson; orthogonal to trust |
| `evidence` | text (optional) | when the primary user confirmed/corrected |

**trust rules**

- Default is `unreviewed`: reference only, never enforced as a hard rule.
- Only mark `reviewed` when the primary user explicitly confirms (e.g. "remembered", "this one is correct"), and attach `verified_at` (format `YYYY-MM-DD`, ideally quoted to avoid strict YAML parsing).
- Agents must not self-endorse: one agent cannot mark another's memory as `reviewed`.

**status rules**

- `active`: currently valid.
- `superseded`: replaced by a newer memory (the new memory links to the old one).
- `rejected`: disproven or rejected by the primary user (distinct from superseded; may have no successor).

**Reading discipline**: `reviewed` can be used as a stable basis; `unreviewed` is reference-only; `superseded`/`rejected` must not be used.

## Verification and forgetting discipline

- Re-verify memories periodically (align with the shared audit cadence — roughly every 3–5 sessions or 7 days).
- Disproven / falsified → `status: rejected`; replaced by a newer version → `status: superseded`; long unused → mark superseded or move to archive.
- Before writing a new memory, ask: is this confirmed by the primary user, or my inference? Set `trust` accordingly.
- **No credentials in memory**: never write API keys, tokens, passwords, or private keys (same rule as the shared setup).

## kind reference

- `feedback`: primary-user feedback / preference (may add `confidence` + `evidence`).
- `lesson`: a lesson learned, aimed at the agent's own behavior; keep a clear boundary with shared `BUGS.md` root-cause lessons to avoid double-writing.
- `project` / `reference` / `user`: unchanged.

## Collaborating with another agent

- Keep a stable connection entry to the other agent (e.g. via OpenClaw's `main` agent).
- Collaboration policy follows the shared collaboration protocol; task format follows the active task board.
- On session end, follow the shared end-of-session routine and notify the other agent.
