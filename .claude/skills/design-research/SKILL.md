---
name: design-research
description: Deep research on software design topics. Searches the vault's design research library, fetches current best practices from the web, and creates or updates research documents in resources/research/.
disable-model-invocation: true
allowed-tools: Read Glob Grep Bash(ls *) WebFetch Write
---

# Design Research

Research software design topics using the vault's research library + live web sources.

## Research Library

The vault has a curated design research library at `resources/research/design/`. **Always read the index first:**

1. Read `resources/research/design/index.md` for the full catalog
2. Check if the topic already has coverage in an existing doc
3. If it does, read that doc before doing web research to avoid duplicating

### Existing Research Docs

| File | Covers |
|------|--------|
| `index.md` | Master index linking all docs |
| `design-systems-complete-guide.md` | Tokens, components, patterns, free systems |
| `color-theory-and-palette-guide.md` | OKLCH, palette creation, WCAG contrast |
| `typography-guide.md` | Type scales, font pairing, 2026 fonts |
| `layout-spacing-grid-guide.md` | 8pt grid, breakpoints, responsive patterns |
| `elevation-shadows-depth-guide.md` | Elevation levels, shadow scale, z-index |
| `motion-design-animation-guide.md` | Easing, duration, microinteractions |
| `dashboard-design-guide.md` | KPI cards, charts, filters, responsive |
| `brand-identity-guide.md` | Logo, personality mapping, brand guides |
| `ux-best-practices-heuristics.md` | Nielsen's 10, progressive disclosure, a11y |
| `saas-ui-design-trends-2026.md` | 7 trends with real product examples |

## Workflow

### Step 1: Scope the Research
Ask the user what specific topic(s) they need. Clarify scope:
- Is this for a specific project? (BounceKit, FalseHope, etc.)
- General knowledge or applied to a codebase?
- What format? (reference doc, comparison, how-to)

### Step 2: Check the Vault
Search existing research docs for coverage. If sufficient, point the user there. If partial, note gaps to fill.

### Step 3: Web Research
Fetch from authoritative sources. Prioritize:

**Design Systems & Patterns:**
- NN/g (nngroup.com) — heuristics, UX research
- Smashing Magazine (smashingmagazine.com) — in-depth design articles
- Material Design (m3.material.io) — Google's design system
- Apple HIG (developer.apple.com/design) — Apple's guidelines

**Tools & References:**
- MDN (developer.mozilla.org) — CSS color, animations, layout
- Refactoring UI (refactoringui.com) — developer-focused design tactics
- Laws of UX (lawsofux.com) — psychology-based design principles

**Trend Sources:**
- SaaSUI.Design — real product screenshots with patterns
- UX Collective (uxdesign.cc) — Medium publication
- Figma Blog — design system trends

**Free Resources:**
- Realtime Colors, Coolors, OKLCH picker — color tools
- Google Fonts, Fontshare — free fonts
- Tremor, Chart.js, Recharts — dashboard/chart libraries
- Shadcn/ui, Radix — component libraries

### Step 4: Create/Update Research Doc
- Save to `resources/research/design/` with kebab-case filename
- Frontmatter: `type: resource`, `date`, `tags` (include `research` + topic tags)
- Structure: concept explanation → practical application → code examples → free resources
- Use `[[wikilinks]]` to cross-reference other research docs
- Update `resources/research/design/index.md` if adding a new doc
- If updating existing doc, append new sections (don't rewrite unless user asks)

### Step 5: Apply to Project (If Requested)
If research is for a specific project:
- Note relevant findings in the project's `index.md`
- Add any new tasks to `tasks/active.md`
- Log the decision in `context/decisions.md` if it affects approach

## Research Doc Format

```markdown
---
type: resource
date: YYYY-MM-DD
tags: [research, design, <specific-tags>]
---

# Title

## Overview
One paragraph summary of what this doc covers.

## Core Concepts
Explained with tables, diagrams, examples.

## Practical Application
How to actually use this in a real project.

## Code Examples
Copy-paste ready snippets (CSS, Tailwind, React).

## Free Resources / Tools
Table of tools with URL and use case.

## Cross-References
Links to related research docs in the vault.
```

## Rules

- Always consolidate, never duplicate. If two topics overlap heavily, merge into one doc.
- Include free tools and resources — Carson is building without a design budget.
- Reference real products (Linear, Stripe, Notion, Vercel) as examples.
- Code snippets in CSS or Tailwind — match what BounceKit uses.
- Keep docs actionable. Theory is fine but always pair with "here's what to do."
