---
type: phase
date: 2026-04-19
tags: [phase, #phase/09, #domain/games, #status/pending]
status: pending
phase: 9
---

# Phase 9: Mines

First game implementation. Mines — grid-based risk game.

## Prerequisite: Claude Design Trial for Mines Game Stage

Before Phase 9 ticket scoping begins, Carson runs a Claude Design session producing Mines game-stage prototypes in Gamblino's tokens (Midnight Arcade visual language). Handoff bundle lands at `gamblino/handoffs/from-design/phase-09-mines-v1/`. Brain processes the handoff (vendor-side log entry, brand-note update, phase-note update).

**Phase 9 T1** is then "implement Mines game stage from the Phase 9 handoff bundle" rather than "invent Mines game stage in code."

**Decision gate**: if the bundle's quality is poor (generic aesthetics, token drift, interaction specs unclear), Phase 9 proceeds with code-invention and Claude Design gets flagged as `#status/deferred` in [[05-vendors/claude-design]].

Reference: [[05-vendors/claude-design]]

## Scope
Pure game logic, provably-fair integration, full bet→resolution flow.

## Deliverables
- [ ] Pure game logic in `gamblino:src/lib/games/mines/`
- [ ] Provably-fair integration
- [ ] Game UI
- [ ] Bet placement → resolution flow
- [ ] Game history

## Exit Criteria
- [ ] Game plays end-to-end with credits
- [ ] Provably fair verification works
- [ ] [[03-architecture/pure-game-logic-boundary]] maintained

## Dependencies
- Phase 8 (wallet for betting), Phase 7 (provably fair)

## ADRs Spawned
-

## Open Questions
- Pixi vs CSS-driven animations

## Retro
> Pending.
