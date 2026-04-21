---
type: phase
date: 2026-04-19
tags: [phase, #phase/08, #status/active, #priority/p0]
status: active
phase: 8
---

# Phase 8: Wallet & Ledger Maturity

Wallet & ledger maturity only. Broader foundation track gets inserted as future phases.

## Scope
Credit wallet system with currency-typed ledger. Architectural hooks for real-money. This phase lands the first concrete enforcement of three architectural invariants: [[03-architecture/currency-typed-ledger]], [[03-architecture/responsible-gaming-in-wallet-api]], [[03-architecture/audit-event-log]].

## Seven Planner Resolutions
> Locked 2026-04-19. These are the scope-defining decisions for Phase 8.

1. Currency-typed ledger schema ships with `credit` only; `usd`/`usdt`/`usdc`/`btc`/`eth` schema-ready, not surface-ready
2. Wallet CRUD: one user → many wallets, typed by currency_kind
3. `transact.ts` with pre-debit limit enforcement — limits checked before every debit
4. Audit event log scaffold — wallet events from day one, append-only, no UPDATE/DELETE
5. Welcome bonus: 10K signup grant, 2.5K daily top-up at UTC 00:00, no cap, manual claim
6. `/dev/wallet-harness` — developer testing route for wallet operations
7. `wallet_limits` table includes `set_at` and `effective_at` timestamps

## Additions
- **`/dev/wallet-harness`**: Developer-facing route for testing wallet operations in isolation. Not shipped to prod.
- **`wallet_limits.set_at` / `wallet_limits.effective_at`**: Temporal columns on limits table. `set_at` = when the limit was configured. `effective_at` = when it takes effect (supports cool-down periods for limit increases, instant effect for decreases — responsible gaming pattern).
- **TopBar pill UX constraint**: Wallet balance displayed as a pill in the TopBar. This is a UX constraint, not just a component — the pill is the primary balance surface and must update in real-time on every transaction.

## Deliverables
- [ ] Currency-typed ledger schema (`currency_kind` enum)
- [ ] Wallet CRUD (one user → many wallets)
- [ ] `transact.ts` with pre-debit limit enforcement
- [ ] `wallet_limits` table with `set_at`/`effective_at` columns
- [ ] Audit event log scaffold (wallet events, append-only)
- [ ] Welcome bonus: 10K signup grant
- [ ] Daily top-up: 2.5K at UTC 00:00, manual claim
- [ ] `/dev/wallet-harness` route
- [ ] TopBar balance pill (real-time updates)
- [ ] ADR-0012 (currency-typed ledger)
- [ ] ADR-0013 (limits in wallet API)
- [ ] ADR-0014 (MaxMind GeoIP & VPN Detection)
- [ ] ADR-0016 (Wallet-limits regulatory asymmetry)

## Exit Criteria
- [ ] User can create wallet, receive signup bonus, claim daily top-up
- [ ] All transactions carry `currency_kind`
- [ ] Wallet limits enforced on every debit via `transact.ts`
- [ ] `set_at`/`effective_at` temporal semantics working (instant decrease, cool-down increase)
- [ ] Audit events emitting for all wallet operations (append-only verified)
- [ ] TopBar pill reflects balance in real-time
- [ ] `/dev/wallet-harness` functional for testing

## In Progress

### T1 + T14 — Schema, Migration, Env (✓ shipped)
Commit `2bf8f69`. Files: `gamblino:src/db/schema.ts`, `gamblino:drizzle/migrations/0004_safe_dreaming_celestial.sql`, `gamblino:src/env.ts`, `gamblino:.env.example`, `gamblino:src/lib/auth/signup-bonus.ts`, `gamblino:src/lib/wallet/transact.test.ts`.

- 426 wallets backfilled
- 30 signup keys rewritten to `srv_signup:` prefix
- `CHECK` constraint on `idempotency_key` enforcing `^(srv_|cli_)` prefix
- Append-only triggers cloned onto `wallet_limits` / `account_events` / `user_geo_events` / `wallets`

### T2 — Currencies Module (✓ shipped)
Files: new `gamblino:src/lib/wallet/currencies.ts` + `.test.ts`, deletion of `gamblino:src/lib/money.ts`, 9 call-site migrations.

- `CURRENCY_UNITS` and `DISPLAY_DECIMALS` consts for all 6 currencies (`credit`, `usd`, `usdt`, `usdc`, `btc`, `eth`)
- `formatAmount` + `parseAmount` with typed `ParseAmountError`
- `ParseAmountError` rejection codes: `empty` | `negative` | `scientific` | `non_canonical` | `too_many_decimals` — this is the error surface for T11 (transaction history)
- 57/57 tests passing

### T4 + T13 — transact.ts Refactor + Fast-Check Property Tests (✓ shipped)
Commit `3e981c3`. Files: `gamblino:src/lib/wallet/transact.ts`, `gamblino:src/lib/wallet/transact.test.ts`.

- **Wallet-row-grain `FOR UPDATE`** (not user-grain) — confirmed at Drizzle query level, prevents serialization across a user's multiple future wallets
- **`SET LOCAL statement_timeout` as first statement in tx** (before any `SELECT`) — bounds lock acquisition itself, not just post-lock work
- `currencyKind` param propagated through transaction flow
- Runtime prefix check on idempotency keys (DB `CHECK` + code-level belt-and-suspenders)
- Unreachable-but-misleading error-type fix: was `UserNotFoundError`, now distinct type. Codified as review pattern — see [[08-decisions/decision-log]]
- Five fast-check properties including race-safe idempotency
- 69/69 tests passing

### T7 — Account-Event + Geo Writers (✓ shipped)
Commits `cad182a`, `f609b97`. Files: `gamblino:drizzle/migrations/0005_yellow_maestro.sql`, `gamblino:src/db/schema.ts`, `gamblino:src/lib/geo/write.ts` (new), `gamblino:src/lib/http/request-context.ts` (new), `gamblino:src/lib/auth/magic-link-first-load.ts` (new + test), `gamblino:src/lib/auth/signup.ts`, `gamblino:src/app/(auth)/signin/actions.ts`, `gamblino:src/components/shell/top-bar.tsx`, `gamblino:src/app/(app)/layout.tsx`.

- Unique partial index `account_events_signup_once` — race-safe dedup: at most one signup event per user forever at DB layer
- `'logout'` added to `geo_event_source` enum
- `isUniqueViolation` walks `err.cause` chain (Drizzle wraps PostgresError)
- Three-state `reader` param on `writeUserGeoEvent`: `undefined` → env reader, `null` → skip lookup, explicit → use it
- Null-geo-reader writes row with null geo fields (audit-gap avoidance > sparse rows)
- Audit-failure-tolerant: signin/logout/magic-link wrap audit in try/catch. Signup is the exception (audit inside signup tx, failure rolls back user creation)
- Magic-link returning-user login events NOT captured (no request context in NextAuth `events.signIn`). Gap for Phase 8b / Phase 11
- IP-spoofing fix: `x-real-ip` preferred over `x-forwarded-for` first-hop. Full rightmost-non-private XFF traversal deferred to Phase 18
- 100/100 tests passing (was 96)

### T5 — Wallet-Limits Enforcement (✓ shipped)
Commit `db17dde`. Files: `gamblino:drizzle/migrations/0006_square_logan.sql`, `gamblino:src/db/schema.ts`, `gamblino:src/lib/events/schema.ts` + test, `gamblino:src/lib/wallet/limits.ts` (new + test + props test), `gamblino:src/lib/wallet/transact.ts` + test, `gamblino:src/app/(app)/casino/limits/page.tsx` (new), `gamblino:src/app/(app)/casino/limits/actions.ts` (new), `gamblino:src/app/(app)/casino/limits/limit-form.tsx` (new), `gamblino:docs/adr/0016-wallet-limits-regulatory-asymmetry.md` (new).

- Schema: `walletLimitKind += 'wager'`; `accountEventKind += 'limit_breach_rejected'`; unique partial index on `(payload->>'limitId') WHERE kind='limit_effective'`
- Asymmetry: `amount > active` → immediate; `amount < active` → `now() + 24h`; `amount == active` → `LimitUnchangedError` (no no-op rows)
- Wager enforcement on `bet_stake`; deposit enforcement on `daily_grant`; loss + session scaffolded only (TODO stubs)
- `limit_effective` fires lazily on wallet ops via SAVEPOINT — no cron, exactly-once via unique partial index
- `limit_breach_rejected` written outside rolled-back tx (fresh `db.transaction()`) so farming-detection signal persists
- Append-only trigger workaround: `at: Date` param for time travel in tests instead of `UPDATE effective_at`
- UI: server-rendered limits page with active + pending display, enforcement-coming-soon disclosures on loss/session
- ADR-0016 shipped
- 127/127 tests passing (was 100; +27)

### Lefthook Fix (✓ shipped)
Commit `fed280f`. Already logged in [[08-decisions/decision-log]].

### Architectural Decisions Discovered During Execution
1. **Wallet-row-grain locking** confirmed at Drizzle query level (not just spec) — prevents serialization across a user's multiple future wallets
2. **`SET LOCAL statement_timeout` placement** as first statement in tx (before any `SELECT`) — bounds lock acquisition itself
3. **Unreachable-error-type fix** codified as review pattern: clarity not defense
4. **`ParseAmountError` with typed rejection codes** — error surface for T11 transaction history
5. **Unique partial index as race-safe dedup** — `account_events_signup_once` enforces at-most-one-signup invariant at DB layer, concurrent inserts catch 23505 quietly (T7)
6. **IP trust order: `x-real-ip` over `x-forwarded-for`** — prevents client-spoofable geo capture on misconfigured ingress (T7)
7. **SAVEPOINT for try-insert inside larger tx** — nested `tx.transaction()` creates PG SAVEPOINT, rolls back cleanly without poisoning outer tx (T5)
8. **`limit_breach_rejected` written outside rolled-back tx** — audit event persists even when debit is rejected, preserving Phase 11 farming-detection signal (T5)
9. **Append-only + time travel via `at` param** — any time-dependent lookup takes optional `at: Date` for test/historical queries without violating append-only triggers (T5)

## Scope Guardrail
This phase is **wallet & ledger maturity only**. Identity, real-time, observability, legal/RG, and onboarding are preserved as foundation-track drafts and will be inserted into the arc as future phases or folded into game phases as needed.

## Dependencies
- Phase 7 (provably-fair) ✓ shipped

## ADRs Spawned
- ADR-0012: Currency-typed ledger
- ADR-0013: Limits enforced in wallet API
- ADR-0014: MaxMind GeoIP & VPN Detection
- ADR-0016: Wallet-limits regulatory asymmetry

## Open Questions
- Daily top-up claim mechanic: manual click vs automatic on first request?
- Welcome bonus values (10K/2.5K): flagged for revision based on Phase 8 feel
- `isUniqueViolation` cause-walk chore: `src/lib/auth/signup.ts` has shallow version, needs normalizing to shared helper
- Magic-link returning-user login events: gap for Phase 8b / Phase 11

## Retro
> Pending — phase not yet shipped.
