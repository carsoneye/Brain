---
type: adr-summary
date: 2026-04-19
tags: [architecture, adr, #phase/08, #domain/wallet, #domain/compliance, #status/active]
adr: "0013"
---

# ADR-0013 Summary: Audit Trail Append-Only

> Repo: [docs/adr/0013-audit-trail-append-only.md](https://github.com/carsoneye/gamblino/blob/phase/08-wallet-ledger/docs/adr/0013-audit-trail-append-only.md)

## Decision
Audit-trail tables (`transactions`, `account_events`, `wallet_limits`, `user_geo_events`, `wallets`) are append-only. DB triggers prevent UPDATE/DELETE. Limits enforced in `transact.ts` before any debit. Even on credits, limits are real.

## As-Implemented (T1 + T4 + T13)
- Pre-debit limit check in `gamblino:src/lib/wallet/transact.ts`
- `wallet_limits` table with `set_at` / `effective_at` temporal columns
- Append-only triggers on `wallet_limits` / `account_events` / `user_geo_events` / `wallets` (no UPDATE/DELETE)
- Wallet-row-grain `FOR UPDATE` locking (not user-grain) — prevents serialization across multiple wallets
- `SET LOCAL statement_timeout` (5s) as first statement in tx — bounds lock acquisition itself
- `currencyKind` param propagated through transaction flow
- Runtime prefix check on idempotency keys (`^(srv_|cli_)`) — DB CHECK + code-level belt-and-suspenders
- 69/69 tests passing including five fast-check properties (race-safe idempotency)

## Related
- [[03-architecture/responsible-gaming-in-wallet-api]]
- [[03-architecture/audit-event-log]]
- [[04-phases/phase-08]]

---
Brain: `vault://03-architecture/adr-0013-summary.md`
