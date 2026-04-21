---
type: meta
date: 2026-04-20
tags: [meta, #topology, #priority/p0, #status/active]
---

# Agent Topology

Authoritative four-surface map. All agents reference this document for seam definitions and handoff flows.

## Surfaces

| Surface | Role | Filesystem | Writes to | Reads from |
|---------|------|-----------|-----------|------------|
| **Chat** | Carson's direct interface. Directs brain, reviews output, makes decisions. | None (ephemeral) | Brain (via conversation), Execution (via conversation) | Brain, Execution |
| **Brain** | Structured project memory. Interrogative/opinionated posture. Authors vault notes, maintains decision log, processes handoffs. | Vault: `~/dump/Main Projects/Brain/` | Vault (all paths) | Vault, `99-repo-readonly/` (read-only) |
| **Execution** | Code authorship. Planner + implementer. Ships features, maintains repo, produces handoffs. | Repo: `gamblino/` | Repo (all paths), `gamblino/handoffs/to-brain/`, `gamblino/handoffs/from-design/` archive | `gamblino/.brain/` (symlink to vault, read-only) |
| **Design** | Visual and brand artifacts. Produces design bundles for execution and brain to consume. | External | `gamblino/handoffs/from-design/` | `gamblino/.brain/` (read-only) |

## Filesystem Topology

```
gamblino/                          # Execution's home
├── .brain/                        # Symlink → vault (read-only for execution)
├── handoffs/
│   ├── from-design/               # Design → execution + brain
│   ├── from-brain/                # Brain → execution (sweep requests, etc.)
│   └── to-brain/                  # Execution → brain
│       └── archive/YYYY-MM-DD/    # Processed entries
├��─ STATE.md                       # Machine-readable operational snapshot (planner-maintained)
├── PHASE.md                       # Human narrative phase timeline
└── docs/adr/                      # ADR source files

Brain vault/                       # Brain's home
├── 99-repo-readonly/              # Symlink → gamblino repo (read-only for brain)
├── 00-meta/
│   ├── agent-topology.md          # This file
│   ├── repo-readonly-protocol.md  # Read-only discipline + sweep routine
│   ├── repo-brain-sync-discipline.md  # Legacy sync protocol (superseded for session-start)
│   └── vault-philosophy.md        # Authorship model
└── ...
```

## Seam Definitions

### Execution → Brain
- **Channel**: `gamblino/handoffs/to-brain/` files
- **Content**: Phase completion notices, ADR ships, schema changes, scope changes, blocker flags
- **Processing**: Brain sweeps at session start, diffs against processed manifest, updates vault for new entries only
- **Latency**: Next brain session

### Brain → Execution
- **Channel**: `gamblino/handoffs/from-brain/` files
- **Content**: Decision-log entries that imply code changes, open questions needing execution input
- **Processing**: Execution reads at session start
- **Latency**: Next execution session

### Design → Brain + Execution
- **Channel**: `gamblino/handoffs/from-design/` bundles
- **Content**: Visual specs, brand assets, component mockups
- **Processing**: Brain generates vendor-side decision log entries + updates [[02-brand/]] and phase notes. Execution consumes implementation specs.
- **Latency**: Next session of each consumer

### Chat → Brain
- **Channel**: Direct conversation (this interface)
- **Content**: Directives, questions, decisions, course corrections
- **Processing**: Real-time. Brain applies conversational posture (see CLAUDE.md §Conversational Posture).

## Invariants

1. **Brain never writes into `99-repo-readonly/`** — read-only discipline is absolute. Exception: none.
2. **Execution never writes into `.brain/`** — read-only discipline is absolute. Exception: none.
3. **Handoffs are files, not messages** — audit trail by default.
4. **STATE.md is the ground-truth contract** — when it disagrees with vault, repo wins for engineering facts.
5. **Processed handoffs tracked via manifest** — `00-meta/handoffs-outbound/processed-manifest.md` (append-only). Execution archives originals at its leisure.

## Symlink Loop — Do Not Recurse

Two symlinks create a bidirectional read loop:

```
gamblino/.brain/  →  ~/dump/Main Projects/Brain/   (vault)
Brain/99-repo-readonly/  →  /Users/carsonidsinga/gamblino   (repo)
```

This is **self-referential by design**. Each surface needs only one-hop read access into the other. The loop is safe because:
- Brain reads `99-repo-readonly/handoffs/to-brain/` and `99-repo-readonly/docs/adr/` — never recurses into `99-repo-readonly/.brain/`
- Execution reads `.brain/CLAUDE.md` and `.brain/08-decisions/decision-log.md` — never recurses into `.brain/99-repo-readonly/`

**Rule: no recursive filesystem walks through either symlink.** Any future tool that scans the filesystem — biome config, tsconfig include paths, documentation generators, backup scripts, `fd`/`find` without depth limits — must exclude:
- `.brain/` on the repo side
- `99-repo-readonly/` on the vault side

Violation = infinite loop or duplicate file processing. This invariant is silent until violated.

## Related

- [[00-meta/repo-readonly-protocol]]
- [[00-meta/repo-brain-sync-discipline]]
- [[00-meta/vault-philosophy]]
- [[CLAUDE.md]]
