---
type: compliance
date: 2026-04-19
tags: [compliance, #domain/compliance, #domain/identity, #status/active]
---

# KYC/AML Requirements

## Pre-License
Email verification only.

## Post-License (Tiered via Sumsub)

| Tier | Level | Trigger | Requirements |
|------|-------|---------|-------------|
| 1 | `identity_basic` | Small bets, low velocity | Basic identity check |
| 2 | `identity_full` | Real-money play | Document + selfie + liveness |
| 3 | `enhanced_dd` | High-velocity / high-balance | Source of funds, PEP/sanctions screening |

## Integration
[[05-vendors/sumsub]] handles all tiers. Integration is a swap-in on the [[03-architecture/verification-levels]] policy table.

## Related
- [[03-architecture/verification-levels]]
- [[06-compliance/curacao-lok-overview]]
