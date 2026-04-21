---
type: architecture
date: 2026-04-19
tags: [architecture, #priority/p0, #domain/wallet, #phase/08]
---

# Currency-Typed Ledger

`currency_kind` enum on transactions and wallets from Phase 8.

## Current State
Only `credit` enabled today.

## Schema-Ready
`usd` | `usdt` | `usdc` | `btc` | `eth` — schema-ready, not surface-ready.

## Design
One user → many wallets.

## Why This Can't Wait
Cannot be retrofitted without painful migration. The enum must exist from the first transaction row.

## ADR
Phase 8 — ADR-0012.

## What Changes When Real-Money Lands
- New currency_kind values get enabled in the enum
- Wallet creation flows add currency selection
- Exchange rate service becomes a dependency
- Regulatory reporting keys off currency_kind

## Code Locations
- Transaction table schema
- Wallet table schema
- `transact.ts` — all debit/credit operations
