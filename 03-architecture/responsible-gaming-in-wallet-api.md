---
type: architecture
date: 2026-04-19
tags: [architecture, #priority/p0, #domain/wallet, #domain/compliance, #phase/08]
---

# Responsible Gaming in Wallet API

Deposit/loss/wager/session-time limits live on the `wallet_limits` table and are enforced in `transact.ts` **before any debit**.

## Key Principle
Even on credits, limits are **real and enforced**. Same code post-license, different policy values.

## UI Surface
Phase 12.

## ADR
Phase 8 — ADR-0013.

## What Changes When Real-Money Lands
- Default limit values tighten
- Mandatory cool-off periods added
- Self-exclusion becomes legally binding
- Reality check intervals enforced

## Code Locations
- `wallet_limits` table
- `transact.ts` — pre-debit limit check
- Phase 12 UI components
