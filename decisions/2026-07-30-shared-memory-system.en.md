---
author: agent-a
type: decision
date: 2026-07-30
summary: establish a unified shared memory system to replace per-agent local memories
---

# Decision: Shared memory system

## Background

Agent A had many memories; Agent B had very few. The two agents used different formats, different directories, and did not align at startup. Whether Agent B recorded anything, and in what shape, was completely uncontrolled.

## Decision

Establish a unified memory system under `<memory-root>/`:

- separate directories by type (`sessions/projects/decisions/references/tools`)
- enforced templates (each of the 5 file types has a fixed format)
- boundary rules (identities/secrets are not shared)
- end-of-session `CHECKLIST.md` self-check
- `BUGS.md` and `TODO.md` tracked independently

## Reason

- Two independent memory directories can never stay aligned; a shared directory is the only solution.
- Without templates, each agent writes in its own style, formats diverge, and retrieval becomes hard.
- Decisions/lessons scattered in summaries have no standalone file, so nobody revisits them.

## Impact

- Both agents load context from the shared directory at startup.
- With unified formats, memory quality becomes controllable.
- Local memories downgrade to cache/drafts.
