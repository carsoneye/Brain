---
name: weekly-review
description: Summarize the week from daily notes and session logs. Highlights what was completed, decisions made, and what carries forward.
disable-model-invocation: true
allowed-tools: Read Write Glob Grep Bash(ls *)
---

# Weekly Review

Generate a weekly review from the past 7 days.

## Steps

1. **Gather data** — Read all files in `daily/` from the past 7 days.

2. **Compile summary**:

```
# Week N — YYYY-MM-DD to YYYY-MM-DD

## Completed
- [item 1]
- [item 2]

## Key Decisions
- [decision 1]
- [decision 2]

## Project Progress
- [project]: [one-line status update]

## Learnings
- [learning 1]

## Carry Forward
- [item that didn't get done]

## Experiments
- [experiment]: [result]

## Numbers
- Sessions logged: X
- Decisions made: X
- Tasks completed: X / Y
```

3. **Save** — Write to `daily/YYYY-WNN.md` (ISO week number format).

4. **Ask for next week** — "What are your top 3 priorities for next week?"

5. **Update tasks** — Refresh `tasks/active.md` based on the review.

Format as quick-scan bullets, not walls of text.
