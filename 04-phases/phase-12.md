---
type: phase
date: 2026-04-19
tags: [phase, #phase/12, #domain/games, #status/pending]
status: pending
phase: 12
---

# Phase 12: Crash

Crash — multiplier curve game with real-time multiplayer.

## Scope
Pure game logic, real-time multiplier curve, multiplayer shared rounds, individual cash-out.

## Deliverables
- [ ] Pure game logic in `gamblino:src/lib/games/crash/`
- [ ] Provably-fair integration
- [ ] Real-time multiplier curve UI
- [ ] Multiplayer: shared round, individual cash-out
- [ ] Bet placement → cash-out → resolution flow

## Exit Criteria
- [ ] Game plays end-to-end with credits
- [ ] Multiplayer rounds work
- [ ] Provably fair verification works
- [ ] [[03-architecture/pure-game-logic-boundary]] maintained

## Dependencies
- WebSocket infrastructure (may need foundation-realtime work first)
- Phase 9 (game patterns)

## ADRs Spawned
-

## Open Questions
- WebSocket dependency — does Crash require the full real-time foundation phase, or can it bootstrap its own minimal WS layer?

## Retro
> Pending.
