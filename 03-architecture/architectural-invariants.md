---
type: architecture
date: 2026-04-19
tags: [architecture, #priority/p0, #status/active]
---

# Architectural Invariants

Six invariants that survive across all phases. Each is inviolable — violating any one creates a compliance bomb or architectural debt that cannot be repaid cheaply.

1. [[03-architecture/currency-typed-ledger]] — currency_kind enum on all transactions
2. [[03-architecture/verification-levels]] — tiered identity enforcement
3. [[03-architecture/geographic-data-at-signup]] — IP + country at registration
4. [[03-architecture/audit-event-log]] — append-only account events
5. [[03-architecture/responsible-gaming-in-wallet-api]] — limits enforced before debit
6. [[03-architecture/pure-game-logic-boundary]] — no DB/WS/framework in game logic
