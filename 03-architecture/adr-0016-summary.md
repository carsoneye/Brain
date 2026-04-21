---
type: adr-summary
date: 2026-04-20
tags: [architecture, adr, #phase/08, #domain/wallet, #domain/compliance, #status/active]
adr: "0016"
---

# ADR-0016 Summary: Wallet-Limits Regulatory Asymmetry

> Repo: [docs/adr/0016-wallet-limits-regulatory-asymmetry.md](https://github.com/carsoneye/gamblino/blob/phase/08-wallet-ledger/docs/adr/0016-wallet-limits-regulatory-asymmetry.md)

## Decision
Raise-immediate, lower-delayed asymmetry for wallet limits. Tightening a limit takes effect immediately (player protection); loosening takes effect after 24h cooling-off period (prevents impulsive reversal).

## As-Implemented (T5 — commit `db17dde`)

### Four Limit Kinds
| Kind | Schema | Enforced | Where | Ticket |
|------|--------|----------|-------|--------|
| `wager` | ✓ T5 | ✓ T5 | `transact.ts` on `bet_stake` | T5 |
| `deposit` | ✓ T5 | ✓ T5 | `transact.ts` on `daily_grant` | T5 |
| `loss` | ✓ T5 | Scaffold only | Rolling-window aggregation needed | T5.5 |
| `session_length_min` | ✓ T5 | Scaffold only | Auth/WS session-start wiring needed | T9 |

### Asymmetry Logic (`setWalletLimit`)
- `amount > active.amount` OR no active limit → **immediate** (`delayed=false`)
- `amount < active.amount` → **delayed** (`effective_at = now() + 24h`, `delayed=true`)
- `amount == active.amount` → `LimitUnchangedError` (no no-op rows in append-only table)

### Key Implementation Details
- **`limit_effective` firing**: lazy, on wallet ops, via SAVEPOINT + unique partial index `(payload->>'limitId') WHERE kind='limit_effective'` — exactly-once, no cron
- **`limit_breach_rejected`**: written outside rolled-back tx so farming-detection signal persists for Phase 11
- **Test time-travel**: `at: Date` parameter instead of `UPDATE effective_at` (append-only trigger blocks updates)
- **UI**: server-rendered `/casino/limits` with active + pending display, per-kind unit distinction (credits vs minutes)

### Code Locations
- `gamblino:src/lib/wallet/limits.ts` — `getActiveLimit`, `setWalletLimit`, `fireNewlyEffectiveLimit`, `LimitBreachError`, `LimitUnchangedError`
- `gamblino:src/lib/wallet/transact.ts` — enforcement call sites (`TODO(T5.5)` and `TODO(T9)` stubs)
- `gamblino:src/app/(app)/casino/limits/` — UI page + server action + client form
- `gamblino:drizzle/migrations/0006_square_logan.sql`

## Related
- [[03-architecture/responsible-gaming-in-wallet-api]]
- [[03-architecture/adr-0013-summary]]
- [[04-phases/phase-08]]

---
Brain: `vault://03-architecture/adr-0016-summary.md`
