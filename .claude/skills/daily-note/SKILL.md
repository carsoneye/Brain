---
name: daily-note
description: Create or open today's daily note with structure. Asks for top priorities and sets up the day.
disable-model-invocation: true
allowed-tools: Read Write Glob Bash(ls *)
---

# Daily Note

Create or open today's daily note.

## Steps

1. **Check if exists** — Look for `daily/YYYY-MM-DD.md` (today's date).

2. **If it exists**: Read it and present a quick summary:
   - What priorities were set
   - What was accomplished
   - Any carry-forward items

3. **If it doesn't exist**: Create it using the template at `resources/templates/daily-note.md`.

4. **Ask for priorities** — "What are your top 3 priorities for today?"

5. **Update the note** — Fill in the Priorities section with the user's input.

6. **Check active tasks** — Read `tasks/active.md` and remind the user of any high-priority items.

Keep it quick. Under a minute.
