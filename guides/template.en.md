# Memory File Template (single-agent)

> The fill-in template for a single memory file in the local agent memory.
> Field specs and verification discipline are in [single-agent-memory.en.md](./single-agent-memory.en.md).

```markdown
---
name: kebab-case-unique-slug
description: one line describing what this memory is for (used to judge relevance)
metadata:
  node_type: memory
  type: feedback            # required; one of user | feedback | project | reference | lesson
  originSessionId: <session-UUID-that-created-it>  # required
trust: unreviewed           # reviewed only after the primary user explicitly confirms; then add verified_at
status: active              # active | superseded | rejected
# verified_at: "YYYY-MM-DD" # only when trust=reviewed; quote the date to avoid strict-YAML parsing
# confidence: 0.8           # optional, 0–1, only for feedback/lesson (experience strength, orthogonal to trust)
# evidence: "primary user corrected this on YYYY-MM-DD: ..."  # optional, records confirmation/correction evidence
---

# Title

Rule body … (user: identity/preference; feedback: feedback and preference; project: project facts; reference: external entry points; lesson: lessons learned)

**Why:** … (for feedback/project, write the background motivation)

**How to apply:** … (when it takes effect and how to apply it; link related memories with [[name]])

> Field spec and verification discipline: see single-agent-memory.md.
```

## Field kinds

| kind | What it holds |
|------|---------------|
| `user` | identity, role, goals, responsibilities, knowledge |
| `feedback` | primary-user feedback / preference (may add `confidence` + `evidence`) |
| `project` | ongoing project facts and motivation (fast-changing) |
| `reference` | pointers to where up-to-date info lives in external systems |
| `lesson` | a lesson learned aimed at the agent's own behavior |

## Lifecycle

- Default `trust: unreviewed`; only the primary user's explicit confirmation promotes it to `reviewed`.
- Disproven → `status: rejected`; replaced → `status: superseded` (link the new memory to the old one); long unused → supersede or archive.
- Never store credentials — API keys, tokens, passwords, private keys.
