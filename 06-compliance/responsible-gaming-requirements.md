---
type: compliance
date: 2026-04-19
tags: [compliance, #domain/compliance, #priority/p0, #status/active]
---

# Responsible Gaming Requirements

Mandatory for Curaçao license.

## Required Surfaces
- Deposit limits
- Loss limits
- Session-time limits
- Reality checks
- Self-exclusion (cool-off → permanent)
- Prominent helpline links:
  - GamCare
  - Gamban
  - BetBlocker

> **Do not** attempt programmatic GamStop/Gamban integration pre-funding. Both are UK-license-flavored.

## Implementation
All surfaces land in **Phase 12**.

## Brand Voice
**Lean-in**, not minimum-viable-compliance. Responsible gaming is a brand differentiator, not a checkbox.

## Architecture
[[03-architecture/responsible-gaming-in-wallet-api]] — limits enforced at the wallet API level, not just UI.
