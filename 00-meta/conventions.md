---
type: meta
date: 2026-04-19
tags: [meta, conventions]
---

# Vault Conventions

## Structure
Numbered top-level folders for deterministic navigation. Atomic notes inside each folder. MOCs (Maps of Content) at folder root.

| Path | Purpose |
|------|---------|
| `00-meta/` | Vault conventions, templates, how-to-use |
| `01-strategy/` | Posture, timeline, market scope, constraints |
| `02-brand/` | Midnight Arcade voice, visual, naming hygiene |
| `03-architecture/` | Invariants, schema, patterns, ADR index |
| `04-phases/` | Phase plan + per-phase notes |
| `05-vendors/` | Current free tier + post-funding stack |
| `06-compliance/` | Curaçao LOK, restricted territories, KYC, RG |
| `07-domain/` | Glossary, ledger concepts, game concepts |
| `08-decisions/` | Decision log + open questions |
| `09-review-lens/` | Standing checklist |
| `10-daily/` | Daily notes (decisions made, problems hit) |
| `99-archive/` | Superseded notes |

## Tag Taxonomy

### Status
- `#status/active` — current, in play
- `#status/superseded` — replaced by newer note
- `#status/draft` — incomplete, not yet validated
- `#status/blocked` — waiting on external input

### Priority
- `#priority/p0` — must not ship without
- `#priority/p1` — important, not blocking
- `#priority/p2` — nice to have

### Phase
- `#phase/07` through `#phase/18` and `#phase/post-launch`

### Domain
- `#domain/wallet` `#domain/identity` `#domain/realtime` `#domain/games` `#domain/compliance` `#domain/brand` `#domain/vendor`

### Decision Type
- `#decision/architectural` `#decision/vendor` `#decision/scope` `#decision/legal`

### Funding Gate
- `#pre-funding` — available now, free tier
- `#post-funding` — requires capital

### Special
- `#review-lens` — items that appear in [[09-review-lens/standing-review-checklist]]

## Linking
- Use `[[wikilinks]]` for all internal connections
- Cross-link aggressively — orphan notes are dead notes
- Every note gets YAML frontmatter: `type`, `date`, `tags`

## Operating Discipline
- Every architectural decision → decision-log entry same day
- Every shipped phase → retro in its phase note
- Every vendor evaluation → vendor profile note (even if rejected)
- Every ADR → corresponding atomic note in `03-architecture/`
- Daily notes capture in-flight thinking; archive weekly, extract decisions to log
- When information conflicts → flag as open question, don't pick silently
- New research → capture with date stamps and source URLs
