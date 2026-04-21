---
type: meta
date: 2026-04-20
tags: [meta, #sync, #topology, #priority/p1, #status/active]
---

# Repo Read-Only Protocol

`99-repo-readonly/` is a symlink to the gamblino repo. Brain has **read-only** access. Never attempt to write, delete, or modify anything under this path.

## Session-Start Sweep

Runs every session, after reading [[index]] → [[CRITICAL_FACTS]] → [[log]].

### Step 1 — Operational state check
1. Read `99-repo-readonly/STATE.md` (machine-readable operational snapshot)
2. If timestamp is older than most recent merged PR on main → flag `#status/blocked`, surface to Carson
3. If it disagrees with vault state → repo wins for engineering facts; update vault notes; log drift with `#sync/drift-corrected`
4. Consult `99-repo-readonly/PHASE.md` (human narrative phase timeline) for phase-context when relevant

### Step 2 — Handoff sweep (to-brain/)
1. List `99-repo-readonly/handoffs/to-brain/` (exclude `archive/`)
2. Read `00-meta/handoffs-outbound/processed-manifest.md`
3. Diff: process only files **not listed** in the manifest
4. For each unprocessed entry:
   - Read the handoff file
   - Update relevant vault notes (phase notes, decision log, ADR mirrors, open questions)
   - Log processing in [[log]]
   - Append manifest entry: `| filename | ISO-8601 timestamp | commit_sha | processed \| skipped_<reason> |`
5. Execution archives originals at its leisure; brain does not read or depend on archive state

### Step 3 — ADR live mirror
1. List `99-repo-readonly/docs/adr/`
2. Compare against `03-architecture/adr-*-summary.md` notes
3. If any repo ADR is newer than its mirror → update mirror in real time
4. If any repo ADR has no mirror → create one

### Step 4 — Design handoff check
1. List `99-repo-readonly/handoffs/from-design/`
2. Diff against manifest (design handoffs use the same manifest)
3. For each new bundle:
   - Generate vendor-side decision log entries
   - Update relevant phase note
   - Update [[02-brand/]] artifact references if applicable
   - Append manifest entry

## Processed Manifest

Canonical location: `00-meta/handoffs-outbound/processed-manifest.md`

Append-only table. Brain writes; brain reads. Execution does not depend on this file.

**Schema:**

| Column | Type | Description |
|--------|------|-------------|
| `filename` | string | Basename of the handoff file as it appears in `handoffs/to-brain/` or `handoffs/from-design/` |
| `processed_at` | ISO-8601 | Timestamp when brain processed the entry |
| `commit_sha` | string | Commit SHA of the handoff file (from repo), or `n/a` if unavailable |
| `outcome` | enum | `processed` or `skipped_<reason>` (e.g. `skipped_duplicate`, `skipped_stale`) |

**Sweep logic:**
```
manifest_files = set(manifest.filename)
queue_files = ls(99-repo-readonly/handoffs/to-brain/*.md) - archive/
to_process = queue_files - manifest_files
```

## Read-Only Discipline

| Action | Allowed? |
|--------|----------|
| Read any file under `99-repo-readonly/` | Yes |
| Write to `99-repo-readonly/` | **Never** |
| Write to `00-meta/handoffs-outbound/` | Yes (manifest only) |
| Modify repo files via execution handoff | Yes (indirect, via `handoffs/from-brain/`) |

## STATE.md vs PHASE.md

Two files, different purposes, both exist in repo root:

| File | Purpose | Format | Owner |
|------|---------|--------|-------|
| `STATE.md` | Machine-readable operational snapshot | Structured key-value (see [[00-meta/repo-brain-sync-discipline]]) | Planner agent |
| `PHASE.md` | Human narrative phase timeline | Prose + phase list | Carson / planner |

**Read order:** STATE.md first (operational truth), PHASE.md second (narrative context when needed).

## Symlink Loop Safety

`99-repo-readonly/` is one half of a bidirectional symlink loop (`Brain/99-repo-readonly/ → gamblino`, `gamblino/.brain/ → Brain`). Brain reads only specific paths — never recurse through `99-repo-readonly/.brain/` which points back to this vault. See [[00-meta/agent-topology]] §Symlink Loop for the full invariant and exclusion rules.

## Related

- [[00-meta/agent-topology]]
- [[00-meta/repo-brain-sync-discipline]]
