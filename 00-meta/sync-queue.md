---
type: meta
date: 2026-04-19
tags: [meta, #sync, #status/active]
---

# Sync Queue

Pending vault updates triggered by repo changes. Populated by GitHub Action (Layer 2) or manual entry. Brain agent processes at session start.

## Format
```
- [ ] YYYY-MM-DD | PR #N | repo-path → vault-path | description
```

## Pending
> Empty — no items pending. Layer 2 GitHub Action not yet live.

## Resolved
> None yet.
