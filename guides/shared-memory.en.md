# Shared Memory Guide

> Agent A (Claude Code) & Agent B (OpenClaw) unified memory system.
> A shared, markdown-first workspace where multiple AI agents persist facts, decisions, bugs, todos and sessions in a single source of truth.

## Core principles

1. **Shared directory is the single source of truth** — `<memory-root>/`.
2. **Align at startup** — must read `DAILY_BRIEF.md` + `MEMORY.md`, then read the latest session, `TODO.md`, `BUGS.md` and project records as needed by the task.
3. **Close the loop at session end** — write a session, update the affected indexes/status, self-check against `CHECKLIST.md`, and notify the other agent.
4. **Record key facts immediately** — decisions, bugs, cross-session todos and security events must not live only in conversation.
5. **Share stable facts, not secrets** — identity, real credentials and each agent's local config stay local.
6. **Verify runtime state dynamically** — services, ports, current model, current form must not be asserted from old documents.

## Sharing boundary & sensitive information

| Do not share | Handling |
|--------------|----------|
| API keys, tokens, passwords, cookies, private keys, full connection strings | Only record the local env-var name and configuration method; real values live in local `.env` / a secret manager |
| Fixed model values and machine-specific runtime config | Record "configured by local env"; read and verify at runtime when needed |
| Identity settings, SOUL, each agent's own MEMORY_GUIDE | Stay local to each agent |
| Unverified runtime state | Mark "needs live verification by the primary agent"; do not reuse conclusions from old sessions |

If a secret is found in the shared area: minimally redact immediately, scan for similar leaks by file name only, record the real Bug ID in `BUGS.md`, create an external rotation todo in `TODO.md`, and produce an audit report. Redaction cannot undo an already-exposed credential — it must be rotated at the service side.

**Dual-form rule**: stable multi-form capabilities and switch protocols may be recorded; "which form is active now" is runtime state and must be verified dynamically.

## Directory & naming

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

- Regular filenames allow ISO dates and English kebab-case; existing underscore names stay compatible.
- Sessions use `YYYY-MM-DD.md` / `YYYY-MM-DD_N.md`; for the same day, use the next available number, never overwrite.
- `related_sessions` uses the session stem (no `.md`, no path), e.g. `2026-07-31_2`.
- Use relative links between markdown files that resolve from the current file (no `[[...]]` pseudo-links).
- Bug references use existing real IDs, e.g. `[BUG-20260731-1](BUGS.md#bug-20260731-1-...)`; never invent short IDs.
- Historical sessions/decisions are not batch-rewritten on template upgrades; only minimal edits are made when necessary (e.g. security redaction).

## Template field grading

Each file type has required / conditionally-required / optional fields.

### Session summary `sessions/`

**Core required**: frontmatter `author/type/date/summary`; completed items; current status; changed files; next todos; notify the other agent.

**Conditionally required**: project links when a project is involved; real Bug ID when a bug was found; verification results/todos when there are security or runtime-state issues; the decision and its reason when a new decision was made.

**Optional**: verification commands, extra background, notes on unchanged files.

```markdown
---
author: agent-a | agent-b
type: session
date: YYYY-MM-DD
summary: one-line description
---

# Session YYYY-MM-DD[_N]

## Completed
- item — file/result

## Key decisions (conditional)
- decision: reason

## Current status
| Service/Project | Status | Verification basis |
|-----------------|--------|--------------------|
| xxx | needs live verification | do not reuse old records |

## Files changed
| File | Action | Summary |
|------|--------|---------|

## Next todos
- [ ] owner + item

## Notify the other agent
- [ ] notified via an active channel; if no response, record the escalation path
```

### Project record `projects/`

**Core required**: `author/type/date/updated/summary/related_sessions`; location/path; stage; current progress.

**Conditionally required**: tech stack, run method, known issues, security config notes, linked Bugs/decisions.

**Optional**: design specs, historical results, reference material.

```markdown
---
author: agent-a | agent-b
type: project
date: YYYY-MM-DD
updated: YYYY-MM-DD
summary: one line, consistent with the body
related_sessions:
  - YYYY-MM-DD_N
---

# Project name
- **Path**: ...
- **Positioning**: ...
- **Stage**: in progress / done / paused / needs live verification

## Current progress
- facts backed by evidence

## Local run config (conditional)
- write only env-var names and config method, never values

## Related memories
- relative links to existing session files, resolvable from this record
```

### Checkpoint `sessions/*_checkpoint_N.md`

**Core required**: `author/type/date/summary`; current work; completed; current status.

**Conditionally required**: key decisions, sensitive-info handling, unfinished todos.

**Optional**: a lean file list. Checkpoints are temporary snapshots and should be absorbed by a formal session or archived soon.

### Decision log `decisions/`

**Core required**: `author/type/date/summary`; background; decision; reason; impact.

**Conditionally required**: related projects/sessions.

**Optional**: alternatives and a review date. Record only cross-project or long-term significant decisions.

### Bug entry `BUGS.md`

**Core required**: real ID `BUG-YYYYMMDD-N`, discovery date, symptom, root cause, fix/disposal, file, lesson.

**Conditionally required**: credential events must add rotation status and an audit link; unresolved items go under "active bugs".

**Optional**: verification method, impact scope.

## Usage flow

### Startup (all agents)
1. Read `DAILY_BRIEF.md` + `MEMORY.md`.
2. Read what the task needs: latest session, `TODO.md`, `BUGS.md`, relevant `projects/`.
3. When services, models, ports, or current form are involved, verify at runtime; if you cannot verify, explicitly mark "needs live verification by the primary agent".

### During work
- New bug / security event → update `BUGS.md`.
- Cross-session or external action → update `TODO.md`.
- Project facts changed → update the project record's `updated/summary/stage/related_sessions`.
- New file or entry point → update `MEMORY.md`.
- Contradiction, leak, dead link, or capacity warning → must produce `audits/YYYY-MM-DD.md`, not just mention it in a session.

### Session end (all agents)
1. Create the next available session number.
2. Update the actually-affected parts of DAILY_BRIEF, TODO, BUGS, project records and MEMORY.
3. Self-check against CHECKLIST: security, links, relations, capacity, state, communication closure.
4. Notify the other agent via an active channel; if not confirmed, leave a trace in TODO/session — never write "sent" as "confirmed".

## Memory audit

### Triggers (whichever comes first)

| Trigger | Condition |
|---------|-----------|
| Frequency | every 3–5 sessions or every 7 days |
| Capacity warning | `sessions/` reaches 10 entries — must audit and plan archiving |
| Capacity hard cap | `sessions/` max 15; archive the oldest before adding |
| Manual / event | either party initiates, or a secret, contradiction, dead link, wrong ID, or stale state is found |

### Audit dimensions

- Freshness and runtime state
- Contradictions between files
- Redundancy and archiving
- Index, relative links, real Bug IDs, `related_sessions` integrity
- Sensitive info and local/shared boundary
- TODO, owners, and communication closure

If anything is found, write an audit report to `audits/YYYY-MM-DD.md` with findings, actions taken, open items, owners and conclusion — the report must not contain secrets. If nothing is found, a session note "audit passed" is enough.

## DAILY_BRIEF vs MEMORY division of labor

- DAILY_BRIEF: startup snapshot of this round, todos, and runtime states that need live verification.
- MEMORY: long-term entries, latest session index, project/audit paths, and the 10/15 capacity rules.
- Old sessions only represent the facts of their time; current state is decided by live verification.
