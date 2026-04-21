---
type: architecture
date: 2026-04-19
tags: [architecture, #priority/p0, #domain/games]
---

# Pure Game Logic Boundary

`src/lib/games/*` imports **no DB, no WS, no framework**. Pure deterministic functions.

## Why
This boundary is what makes RNG certification (iTech Labs / GLI) **tractable**. The certification lab tests the game math in isolation. If game logic touches infrastructure, certification scope explodes.

## Inviolable
This is the hardest invariant. Every game added must respect it.

## What Changes When Real-Money Lands
- Nothing changes in the boundary itself
- Certification lab receives `src/lib/games/*` as the submission package
- Test harness and distribution proofs accompany submission

## Code Locations
- `src/lib/games/*` — all game logic
- `src/lib/games/provably-fair.ts` — HMAC-SHA256 + cursor implementation
