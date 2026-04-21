---
type: architecture
date: 2026-04-19
tags: [architecture, #priority/p0, #domain/compliance, #phase/08]
---

# Audit Event Log

`account_events` table — **append-only**. DB user has **no UPDATE/DELETE** (same invariant as transactions).

## Events Logged
- Login
- IP change
- Limit change
- KYC event
- Bonus grant
- Self-exclusion
- Password change
- Wallet operation

## Why
Required for both Curaçao and Ontario audit. Cannot be added retroactively — events not captured are events lost forever.

## Timeline
Scaffold lands Phase 8 (wallet events). Fully fleshed Phase 9.

## What Changes When Real-Money Lands
- Event types expand (KYC tier changes, document uploads, compliance flags)
- Retention policy formalized per CGA requirements
- Export format for regulatory audit defined

## Code Locations
- `account_events` table (append-only, no UPDATE/DELETE grants)
- Event emission in all auth, wallet, and identity flows
