---
type: vendor
date: 2026-04-20
tags: [vendor, #vendor/design, #status/scaffolded, #pre-funding, #phase/09]
---

# Claude Design

**Category**: Design / prototyping / pitch collateral
**Cost**: Included in existing Claude plan. $0 incremental.
**Current state**: Available in existing Anthropic subscription, not yet exercised.

## First Trial
Phase 9 Mines game stage (~4-6 weeks out depending on Phase 8 pace).

## Integration Shape
1. Codebase ingestion via paste/zip → iterative prompt refinement
2. Handoff bundle export → repo drop at `gamblino/handoffs/from-design/phase-NN-<artifact>-vN/`
3. Commit with message `design: phase-NN <artifact> vN from Claude Design`
4. Brain sweep updates phase notes + brand references + decision log
5. Execution implements referencing bundle path

## Usage Modes

| Mode | Phases | Description |
|------|--------|-------------|
| Game stage visual design | 9-12 | Mines, Plinko, Lottery, Crash |
| Pitch collateral | End of 17 | Investor deck, one-pager |
| Spot usage | 12, 13, 15, ongoing | RG page visual treatment, onboarding flow, polish-pass artifacts, brand expansion |

## Why This
Included in existing Claude plan ($0 incremental), shares context with Claude Code via Anthropic-native handoff bundles, codebase ingestion replaces manual design-system setup. No competing tool clears those three at the same cost.

## Anti-Scope
- Does **not** replace execution agent (hands off to code, does not write production code)
- Does **not** replace taste (produces options, Carson picks)
- Does **not** replace brand thinking (reads [[02-brand/]] notes, does not author them)
- Not sized for team workflows

## Handoff Versioning Convention
`v1`, `v2`, etc. with `LATEST` symlink pointing at current. `v2` never overwrites `v1` — history preserved.

## Open Question (Standing)
Phase 9 Mines trial results determine standardization. Evaluation criteria:
- Tokens respected (Midnight Arcade visual language present, not generic)
- Brand voice present (editorial-luxury × neon-arcade, not corporate)
- Handoff bundle net-reduces iteration cycles vs net-adds overhead

If trial fails → Phase 9 proceeds with code-invention, vendor profile flagged `#status/deferred`.

## Related
- [[02-brand/brand-overview]]
- [[04-phases/phase-09]]
- [[00-meta/agent-topology]]
