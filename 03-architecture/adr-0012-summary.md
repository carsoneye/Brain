---
type: adr-summary
date: 2026-04-19
tags: [architecture, adr, #phase/08, #domain/wallet, #status/draft]
adr: "0012"
---

# ADR-0012 Summary: Currency-Typed Ledger

> `#status/draft` — ADR ships at T15. This mirror note captures as-implemented facts from T1+T14.

## Decision
Every transaction and wallet carries a `currency_kind` enum. Only `credit` is enabled today; `usd`, `usdt`, `usdc`, `btc`, `eth` are schema-ready, not surface-ready.

## As-Implemented (T1 + T14)
- `currency_kind` column on `transactions` and `wallets` tables
- One user → many wallets, typed by `currency_kind`
- `CURRENCY_UNITS` and `DISPLAY_DECIMALS` consts for all 6 currencies (T2: `gamblino:src/lib/wallet/currencies.ts`)
- 426 existing wallets backfilled with `credit` kind
- Migration: `gamblino:drizzle/migrations/0004_safe_dreaming_celestial.sql`

## Why It Can't Wait
Cannot be retrofitted without painful migration. The enum must exist from the first transaction row.

## Related
- [[03-architecture/currency-typed-ledger]]
- [[04-phases/phase-08]]

---
Brain: `vault://03-architecture/adr-0012-summary.md`
