---
type: dashboard
project: gamblino
date: 2026-04-19
---

# Midnight Arcade — Gamblino

## Quick Links
[[index]] · [[CRITICAL_FACTS]] · [[log]] · [[08-decisions/decision-log]] · [[08-decisions/open-questions]]

## Phase Status
```dataview
TABLE status, phase
FROM "04-phases"
WHERE type = "phase"
SORT phase ASC
```

## Open Questions
```dataview
LIST
FROM "08-decisions"
WHERE contains(tags, "#status/active")
```

## Review Lens
[[09-review-lens/standing-review-checklist]]

## Recent Daily Notes
```dataview
LIST
FROM "10-daily"
SORT file.name DESC
LIMIT 7
```
