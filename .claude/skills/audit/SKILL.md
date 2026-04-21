---
name: audit
description: Vault health check. Scans for broken links, contradictions, stale files, and surfaces latent insights from the knowledge graph.
disable-model-invocation: true
allowed-tools: Read Glob Grep Bash(ls *)
---

# Vault Audit

Run a health check on the vault.

## Checks

### 1. Broken Links
Search all `.md` files for `[[` wikilinks. For each link target, verify the file exists. Report any broken links.

### 2. Orphan Notes
Find `.md` files that are not linked to from any other note. These may be forgotten or disconnected knowledge.

### 3. Stale Files
Find notes with `status: active` that haven't been modified in 30+ days. Flag as potentially stale.

### 4. Contradiction Check
Search for patterns that might indicate conflicting information across notes:
- Same topic with different stated facts
- Decisions that conflict with rules
- Project status that doesn't match daily notes

### 5. Missing Frontmatter
Find any `.md` files missing YAML frontmatter with `type`, `date`, `tags`.

### 6. Session Log Coverage
Check if there are gaps in `daily/` — days with activity but no session logs.

### 7. Experiment Health
Check `experiments/` for any experiments stuck in `status: active` with no recent updates.

## Output

```
══════════════════════════════════════════════
 VAULT AUDIT — YYYY-MM-DD
══════════════════════════════════════════════

Broken Links:    X
Orphan Notes:    X
Stale Files:     X
Contradictions:  X
Missing Meta:    X
Session Gaps:    X
Stale Experiments: X

RECOMMENDATIONS:
- [action 1]
- [action 2]

══════════════════════════════════════════════
```

Keep it actionable. Don't just report problems — suggest fixes.
