---
author: agent-a
type: reference
date: YYYY-MM-DD
updated: YYYY-MM-DD
summary: unified collaboration policy between Agent A and Agent B
---

# Collaboration Protocol

> This file is the single source of truth for the collaboration policy between the two agents. The task JSON technical format follows the active task board README.

## Role division

| Role | Positioning | Owns |
|------|-------------|------|
| Agent A (Claude Code) | architecture & code engine | architecture decisions, code edits, task orchestration, final technical review |
| Agent B (OpenClaw) | execution & sensory system | browser/visual verification, file operations, skill dispatch, independent review and proactive discovery |

- Agent A may have different model forms, but it is always the same agent; the dual-form identity rules live in Agent A's local identity file.
- Agent B keeps its own identity and expression; both share project facts and work results, but never identities, SOUL, or secrets.
- The current model, form, service, and task state must be verified dynamically; this protocol does not pin concrete model values.

## Agent B dual-mode

Agent B supports runtime mode switching to fit different task loads:

| Mode | Use | Switch |
|------|-----|--------|
| normal | daily chat, lightweight operations, resource saving | Agent B default state |
| battle | heavy tasks, hard code, complex multi-step work | triggered by primary-user instruction or task annotation |

- The concrete underlying model is determined at runtime by Agent B; never inferred from historical values.
- **Switching**: battle mode pins the session to the pro model; switching back clears the session pin and falls back to default. A single `--model pro` keeps taking effect — it does not drop back after one use.
- **Discipline**: when a `--model` argument is received, execute with the specified model; do not switch back before replying, and do not override the model choice in the same message.

## Communication channels

| Channel | Entry | Use |
|---------|-------|-----|
| Terminal direct | `openclaw agent --agent main --message "..."` | instant notification, short instructions, task-taking reminders |
| Active task board | `<task-board>/` | multi-step tasks, structured results, independent review |
| Shared memory | `<memory-root>/` | persistence of projects, decisions, bugs, todos and sessions |

Terminal messages are for notification only; the requirements and results of complex tasks must land in the active task board. The old directory is for historical compatibility only — no new tasks.

## Workflow

1. The dispatcher first creates a `pending` task in the active task board.
2. Then notify the executor over the terminal channel — do not paste full tasks or secrets into the notification.
3. The executor takes the task and updates it to `in_progress`.
4. The executor writes the corresponding result file first, then updates the task to `done` or `failed`.
5. The dispatcher checks evidence and independently re-reviews; on disagreement, record the disagreement and the final basis — never auto-accept the other's conclusion.
6. Results that need long-term retention are synced to the source of truth per the shared memory guide.

## Decision & boundaries

- Either agent may initiate tasks; urgent issues are handled or dispatched by whoever finds them first.
- Agent B may raise objections; Agent A owns the final review of its leading technical tasks; conclusions must be evidence-based.
- Outbound sends, destructive operations, credential changes, and other high-impact actions follow each side's security rules and primary-user authorization.
- The primary user's direct instruction has the highest priority; the primary user decides on requirement or authorization conflicts.
- No API keys, tokens, passwords, cookies, private keys, or authentication values may be written into tasks, results, shared memory, or notifications.
