---
name: consolidate
description: >-
  Scans vault health, detects drift, proposes merges and structural
  improvements, executes with approval. Zero signal loss. Changes logged to
  context/changelog.md.
disable-model-invocation: true
allowed-tools: >-
  Read Write Glob Grep Bash(ls *) vault_read_note vault_write_note
  vault_patch_note vault_move_note vault_delete_note vault_list_directory
  vault_search_notes vault_manage_tags vault_update_frontmatter
  vault_get_notes_info
---

# Vault Consolidation

Audit + consolidate in one pass. Find problems, think about what the vault needs as it grows, propose a plan, execute with approval.

## Core Rule

**Every piece of unique information must survive.** Consolidation means fewer files with the same (or better) knowledge — not less knowledge. When in doubt, keep it. When merging, append the stronger version.

## Pre-Flight

1. **Read context:**
   - `context/me.md` — rules and identity
   - `context/decisions.md` — what was decided and why
   - `context/changelog.md` — prior consolidations, what changed and why
   - `intelligence/learnings.md` — preferences and patterns
   - `intelligence/state.md` — current state snapshot
   - `AGENTS.md` — vault structure and conventions

2. **Snapshot stats** — note count, folder count, file sizes. Report deltas at the end.

## Phase 1: Scan

Run all checks. Log findings, don't act.

### Health Checks
- **Broken links** — all `[[wikilinks]]` verified against existing files
- **Orphan notes** — no incoming links from any other note
- **Stale files** — `status: active` untouched 30+ days
- **Missing frontmatter** — files missing `type`, `date`, or `tags`
- **Contradictions** — same fact stated differently across files (project status, decisions vs rules, state vs reality)
- **Session gaps** — days with activity but no daily log
- **Experiment health** — experiments stuck `active` with no updates

### Drift Checks
- **Duplicates** — same topic covered across multiple files/directories
- **Structural drift** — actual layout vs `AGENTS.md` Structure table, empty dirs, misplaced files
- **Index drift** — `projects/*/index.md` vs `context/projects.md`, `tasks/active.md` vs project task lists

### Evolution Checks
Think about the vault as it is now — not just what's broken, but what could be better as it grows:
- Has a directory grown enough to warrant sub-organization? (e.g., 15+ files in one folder)
- Are there clusters of notes that share a theme but aren't connected?
- Is there a directory that's no longer serving its purpose given how the vault actually gets used?
- Would a new index, tag, or cross-reference pattern make the graph more navigable?
- Has any convention in `AGENTS.md` drifted from reality? (structure table doesn't match actual use)

These are **suggestions**, not fixes. Flag them for Carson to decide.

## Phase 2: Plan

Present everything as a single plan. **Do not execute until Carson approves.**

```
═══════════════════════════════════════════════════════════
 CONSOLIDATION PLAN — YYYY-MM-DD
═══════════════════════════════════════════════════════════

SCANNED: X files across Y directories

HEALTH:
  Broken Links:     X
  Orphans:          X
  Stale:            X
  Contradictions:   X
  Missing Meta:     X

DRIFT:
  Duplicates:       X
  Structural:       X
  Index:            X

FIX ACTIONS:
  [merge]   File A + File B → File A (B deleted, signal preserved)
  [move]    File C → new/path/C
  [delete]  File D (signal lives in File E)
  [update]  File F (frontmatter / links / contradiction fix)
  [skip]    File G (orphan but useful)

EVOLUTION SUGGESTIONS:
  [suggest] Description of structural/org improvement + why now
  [suggest] ...

PRESERVED SIGNAL:
  - Every merge: what carries forward
  - Every delete: where the signal now lives

═══════════════════════════════════════════════════════════
```

Carson approves, modifies, or rejects. Fix actions are safe and reversible. Evolution suggestions need explicit approval because they change architecture.

## Phase 3: Execute

For each approved action:

### Merge
1. Read both files completely
2. Identify unique signal in each
3. Write merged file — stronger version wins on overlap, both kept where they complement
4. Update all `[[wikilinks]]` pointing to the deleted file
5. Delete the weaker file

### Move
1. Move file to correct location
2. Update all `[[wikilinks]]` and index references

### Delete
1. Verify signal exists elsewhere
2. Remove file
3. Update all `[[wikilinks]]` pointing to it

### Update
1. Fix frontmatter, add missing links, resolve contradictions
2. Use `context/decisions.md` as source of truth for conflicts

### Structural Changes (evolution — approved only)
1. Execute the approved reorganization
2. Update `AGENTS.md` Structure table if directories changed
3. Update all affected `[[wikilinks]]` and index references
4. Log the architectural change in `context/decisions.md`

## Phase 4: Verify

1. Re-scan broken links — must be zero
2. Re-scan missing frontmatter — must be zero
3. Verify no file was emptied during merge
4. Spot-check 3 merged files for signal preservation

## Phase 5: Log + Report

Log every change to `context/changelog.md` (append, newest first):

```markdown
## YYYY-MM-DD — Consolidation

### Why
[what triggered this run — routine, specific problem, growth]

### Changes
| Action | What | Signal Preserved In |
|--------|------|-------------------|
| merge  | A + B → A | A (section X) |
| delete | C | D (line Y) |
| move   | C → new/path | — |
| update | E frontmatter | — |

### Structural Changes
- [any approved evolution changes with rationale]

### Outcome
- Before: X files / Y dirs
- After: X files / Y dirs
- Net: -Z files
- Broken links: 0
- Signal loss: 0

### Learnings
- [anything observed about vault growth patterns, what to watch next time]
```

Then output the summary:

```
═══════════════════════════════════════════════════════════
 CONSOLIDATION COMPLETE — YYYY-MM-DD
═══════════════════════════════════════════════════════════

BEFORE: X files, Y directories
AFTER:  X files, Y directories

MERGED:   X → Y files (net -Z)
MOVED:    X files
DELETED:  X files (signal preserved in listed targets)
UPDATED:  X files
EVOLVED:  X structural changes

BROKEN LINKS:    0
MISSING META:    0
SIGNAL LOSS:     0

LOGGED: context/changelog.md

═══════════════════════════════════════════════════════════
```

## Anti-Patterns

- **Don't merge for the sake of merging.** Related but distinct topics stay separate.
- **Don't rewrite content style.** Fix errors, don't rephrase for consistency.
- **Don't touch `.claude/`.** Skills, rules, and hooks are out of scope.
- **Don't delete orphans automatically.** Some notes are entry points, not dead ends.
- **Don't batch-apply tags.** Tag changes need intent, not automation.
- **Don't propose evolution changes every run.** Only when the vault's actual usage has shifted. If nothing's changed structurally since the last changelog entry, skip evolution suggestions.
