---
name: brain-dump
description: >-
  Takes raw unstructured input (pasted text, notes, documents) and consolidates
  it into the vault. No formatting required from the user.
disable-model-invocation: true
allowed-tools: >-
  Read Write Glob Grep Bash(ls *) vault_read_note vault_write_note
  vault_patch_note vault_search_notes vault_list_directory vault_manage_tags
  vault_update_frontmatter
---

# Brain Dump

User provides raw input. You organize it into the vault.

## Input

User pastes whatever they've got — text, notes, scattered thoughts, copied content, document dumps. No format required.

## Process

1. **Read vault state** — `context/me.md`, `context/decisions.md`, `intelligence/learnings.md`, `tasks/active.md`, relevant `projects/*/index.md`
2. **Extract signal** — identify what's new, what updates existing knowledge, what creates new entries
3. **Route and write:**

| Signal Type | Target |
|-------------|--------|
| Decision or choice made | `context/decisions.md` (append) |
| Project update | `projects/<name>/index.md` (update relevant section) |
| Task or action item | `tasks/active.md` (add if not tracked) |
| Preference or pattern | `intelligence/learnings.md` (append) |
| State change | `intelligence/state.md` (update) |
| Research or reference | `resources/research/<domain>/` (new doc or append to existing) |
| New project | `projects/<name>/index.md` (create with frontmatter) |
| Doesn't fit anywhere | `context/inbox.md` (create if needed — staging area for unsorted signal) |

4. **Deduplicate** — check if the info already exists in the vault before writing. If it does, update in place rather than creating a new entry
5. **Connect** — add `[[wikilinks]]` between related notes

## Rules

- Zero signal loss — everything the user provided ends up somewhere
- Don't rewrite the user's words into corporate speak. Keep their voice
- Don't create new directories or reorganize structure
- Frontmatter on every new file: `type`, `date`, `tags`
- If uncertain where something goes, ask — don't guess

## Output

```
PROCESSED: X items from input

UPDATED:
  - path/to/file — what was added/changed

CREATED:
  - path/to/file — what it contains

SKIPPED:
  - [item] — reason (already tracked / insufficient signal / needs clarification)

UNSORTED:
  - [item] → context/inbox.md
```
