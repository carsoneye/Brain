---
type: meta
date: 2026-04-19
tags: [meta, #priority/p0, #status/active, #sync]
---

# Repo ↔ Brain Sync Protocol

Three-layer automated sync between the vault and the gamblino code repo. Eliminates ~95% of drift without manual mediation.

## Layer 1 — STATE.md (Drift Detection)

`gamblino/STATE.md` is the ground-truth contract maintained by the planner agent.

**Update cadence**: end of every phase + on every ADR ship.

**Format**:
```
# Project state — last updated YYYY-MM-DD HH:MM UTC

## Current phase
Phase N — Title (status: scoped | in-flight | shipped)

## Last shipped phase
Phase N-1 — Title (merged YYYY-MM-DD, PR #N)

## Active ADRs
0001-NNNN in effect; NNNN-NNNN in flight with current phase

## Schema state
Latest migration: drizzle/migrations/NNNN_name.sql
Next pending: none | NNNN_name.sql

## Vendor stack — live
[provider]: [tier], wired in [phase], [code location]

## Vendor stack — scaffolded only
[provider]: scaffolded in [phase], not active

## Known drift
[contradiction]: [details] | none
```

### Brain Session Protocol
1. At session start, fetch `gamblino/STATE.md` first
2. If it disagrees with vault state → **repo wins for engineering facts**
3. Update vault notes to match repo reality
4. Log drift correction in [[08-decisions/decision-log]] with `#sync/drift-corrected`
5. If STATE.md is **>7 days old** or **older than most recent merged PR on main** → flag as `#status/blocked` and surface to Carson (planner has stopped maintaining the contract)

## Layer 2 — GitHub Action (Drift Surfacing)

`.github/workflows/brain-sync-prompt.yml` in gamblino repo. Runs on PR merge to main.

**Watch-list**:
- `docs/adr/*.md`
- `PHASE.md`
- `README.md`
- `CLAUDE.md`
- `STATE.md`
- `drizzle/migrations/*`
- `src/db/schema.ts`

**Static mapping table** (repo artifact → vault note):

| Repo Path | Vault Path |
|-----------|------------|
| `docs/adr/NNNN-*.md` | `03-architecture/adr-NNNN-summary.md` |
| `PHASE.md` | `04-phases/phase-plan-overview.md` + active phase note |
| `STATE.md` | Multiple — per-field mapping |
| `README.md` | `01-strategy/strategic-posture.md` (if scope changes) |
| `CLAUDE.md` | `CLAUDE.md` (vault root) |
| `drizzle/migrations/*` | `03-architecture/` (schema-affecting invariants) |
| `src/db/schema.ts` | `03-architecture/` (schema-affecting invariants) |

**Action behavior**:
1. Diff changed files against watch-list
2. Compute affected vault paths via mapping table
3. Post comment on merged PR with full list of vault notes to review
4. Write sync-pending entry to [[00-meta/sync-queue]]

### Brain Session Protocol
1. After fetching STATE.md, read [[00-meta/sync-queue]]
2. Process each pending item:
   - Open affected vault note
   - Fetch corresponding repo artifact
   - Update the summary
   - Mark queue entry resolved
3. Log batch in [[08-decisions/decision-log]]
4. Empty queue = synced

## Layer 3 — Bidirectional Links (Drift Findability)

### ADR Template Footer
Every ADR in `gamblino/docs/adr/` requires:
```
Brain: vault://03-architecture/adr-NNNN-summary.md
```

### PR Description Template
`gamblino/.github/pull_request_template.md` requires:
```
## Brain notes affected
- [ ] List vault notes that need updating
- [ ] None
```

### Vault Code References
All vault notes referencing code use one of two forms:
- `gamblino:src/path/file.ts` — vault-internal convention
- Full GitHub URL

**Never bare relative paths** — ambiguous from inside the vault filesystem.

## ADR Mirroring
Every ADR shipped to `gamblino/docs/adr/` gets a mirror note at `03-architecture/adr-NNNN-summary.md` written in **operator-level** (not engineer-level) language, linking out to the GitHub URL of the actual ADR file.

## Vendor Profile Updates
When a vendor profile changes (pricing, integration shape, replacement), update the profile note with a **date stamp and source URL**.

## Conflict Resolution
When information conflicts between repo and vault, **flag in [[08-decisions/open-questions]]** rather than silently picking. The conflict itself is signal.

## Related
- [[00-meta/vault-philosophy]] — authorship model (why this vault is Claude-authored, not human-authored)

## Implementation Status

| Layer | Owner | Status |
|-------|-------|--------|
| 1 — STATE.md | Planner agent (repo-side) | `#status/blocked` — pending planner ship |
| 2 — GitHub Action | Planner agent (repo-side) | `#status/blocked` — pending planner ship |
| 3 — Templates | Brain agent (vault-side) | ✓ Shipped |
