---
type: architecture
date: 2026-04-20
tags: [architecture, #priority/p0, #domain/wallet, #domain/compliance, #phase/08]
---

# Responsible Gaming in Wallet API

Deposit/loss/wager/session-time limits live on the `wallet_limits` table and are enforced in `transact.ts` **before any debit**.

## Key Principle
Even on credits, limits are **real and enforced**. Same code post-license, different policy values.

## Four-Limit-Kind Enforcement Table

| Kind | Schema | Enforced | Enforcement point | Ships in |
|------|--------|----------|-------------------|----------|
| `wager` | ✓ T5 | ✓ T5 | `transact.ts` → `bet_stake` | T5 |
| `deposit` | ✓ T5 | ✓ T5 | `transact.ts` → `daily_grant` | T5 |
| `loss` | ✓ T5 | Scaffold | Rolling-window aggregation query | T5.5 |
| `session_length_min` | ✓ T5 | Scaffold | Auth/WS session-start layer | T9 |

## Asymmetry (ADR-0016)
- **Raise** (loosening) → immediate effect
- **Lower** (tightening) → 24h cooling-off delay
- **Equal** → `LimitUnchangedError`, no append

See [[03-architecture/adr-0016-summary]] for full implementation details.

## Audit Trail
- `limit_set` event on every limit change (immediate or delayed)
- `limit_effective` event fires lazily when delayed limit becomes active (exactly-once via unique partial index)
- `limit_breach_rejected` event persists outside the rolled-back debit tx — farming-detection signal for Phase 11

## UI Surface
Server-rendered at `/casino/limits` (T5). Full self-service UI deferred to Phase 12.

## ADRs
- ADR-0013 — Audit trail append-only
- ADR-0016 — Wallet-limits regulatory asymmetry

## What Changes When Real-Money Lands
- Default limit values tighten
- Mandatory cool-off periods added (currently 24h, may become regulatory-mandated longer)
- Self-exclusion becomes legally binding
- Reality check intervals enforced

## Code Locations
- `gamblino:src/lib/wallet/limits.ts` — limit logic
- `gamblino:src/lib/wallet/transact.ts` — pre-debit enforcement
- `gamblino:src/app/(app)/casino/limits/` — UI
- `wallet_limits` table — append-only, temporal columns `set_at`/`effective_at`
