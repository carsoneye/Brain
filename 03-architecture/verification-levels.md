---
type: architecture
date: 2026-04-19
tags: [architecture, #priority/p0, #domain/identity, #phase/09]
---

# Verification Levels

`verification_level` enum: `none` | `email` | `phone` | `identity_basic` | `identity_full` | `enhanced_dd`.

## Enforcement
Wallet ops check level against `verification_policy` table.

## Current Policy
`email` required for all wallet operations.

## Post-License Policy
`identity_full` required for any real-money operation. **Single row change at flip time.**

## Phase
Phase 9.

## What Changes When Real-Money Lands
- Policy table row update: email → identity_full for real-money currency_kinds
- Sumsub integration provides the verification flow
- No code changes required — policy-driven

## Code Locations
- `verification_policy` table
- Wallet operation middleware
