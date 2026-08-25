# agent-memory-framework

A markdown-first, zero-dependency persistent memory framework for AI coding agents. It gives agents — and the humans working with them — a proven, auditable structure for remembering across sessions.

The framework was shaped in real day-to-day use by two collaborating agents (one in Claude Code, one in OpenClaw) over many weeks. It is not a library; it is a convention. Copy the templates, adopt the discipline, and your agents stop forgetting.

## Two modes

| Mode | For | What you get |
|------|-----|--------------|
| **Single-agent** | one agent (e.g. Claude Code) with persistent local memory | a frontmatter field spec (`trust`/`status`/`confidence`/`evidence`), lifecycle rules, verification discipline |
| **Multi-agent** | two or more agents sharing one workspace | a shared source of truth, enforced templates, collaboration protocol, audit triggers |

## Why it works

- **Shared directory is the single source of truth.** No more "which file is current?" — one root, clear division between `DAILY_BRIEF` (snapshot) and `MEMORY` (long-term index).
- **Field-graded templates.** Every file type (session / project / checkpoint / decision / bug) defines core-required, conditionally-required, and optional fields — enough structure to stay consistent, flexible enough not to suffocate.
- **Secrets never enter shared memory.** Identities, real credentials, and machine-specific config stay local; only env-var *names* are recorded.
- **Runtime state is verified, not assumed.** "Which model is active", "is the service up" — these are checked live, never reused from stale docs.
- **Audits are institutionalized.** Capacity warnings (10 sessions) and hard caps (15) trigger archiving; contradictions, dead links, and leaks produce audit reports instead of being papered over.

## Repository layout

```
.
├── guides/                     # the methodology (bilingual: .md Chinese, .en.md English)
│   ├── single-agent-memory.en.md  # local memory conventions + v4.0 field spec
│   ├── shared-memory.en.md        # multi-agent shared workspace conventions
│   └── template.en.md             # single-agent memory file template
├── template/                   # copy-paste scaffold (working documents)
│   ├── DAILY_BRIEF.md          # startup snapshot
│   ├── MEMORY.md               # long-term index
│   ├── TODO.md  BUGS.md  CHECKLIST.md
│   ├── sessions/ projects/ decisions/ audits/   # empty, ready to fill
│   └── references/collab-protocol.md
└── decisions/                  # design decisions behind the framework
```

The `guides/` are the method; the `template/` is the form. Guides are bilingual — Chinese is primary (`.md`), English is the `.en.md` secondary. Templates are written in Chinese (the language the framework was forged in); localize them freely.

## Quickstart

### Single agent

1. Copy `guides/template.en.md` as a reference for each memory file you create.
2. Follow `guides/single-agent-memory.en.md` for the field spec and lifecycle (`unreviewed → reviewed`, `active → superseded/rejected`).
3. Give your agent a startup discipline: read the index, verify runtime state, never store credentials.

### Two agents, one workspace

1. Copy the `template/` directory to a shared location (your `<memory-root>/`), e.g. `~/shared-memory/`.
2. Both agents read `DAILY_BRIEF.md` + `MEMORY.md` at startup (see `guides/shared-memory.en.md`).
3. Use `references/collab-protocol.md` to agree on channels, task flow, and decision boundaries.
4. End every session with the `CHECKLIST.md` and notify the other agent.

## License

MIT — see [LICENSE](LICENSE). Use it freely, keep the copyright notice, and if it helps, tell us where it went.
