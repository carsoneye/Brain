---
paths:
  - "experiments/**/*.md"
---

# Experiment Rules

- Log BEFORE making any changes
- One variable per experiment
- Status: `active` → `keep` or `discard` (never leave stuck on active)
- Must include: hypothesis, metric, change, result, confidence, implications, verdict
- Run in isolated git worktree
- 2 consecutive failures on same goal → pause and flag for human review
- Simplicity wins — equal results with less code = keep the simpler version
