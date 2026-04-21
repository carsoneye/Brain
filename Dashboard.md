---
type: dashboard
project: gamblino
cssclasses: [dashboard]
date: 2026-04-20
---

# MIDNIGHT ARCADE

<div class="subtitle">Gamblino — real-money crypto casino · pre-license demo · Phase 8 in flight</div>

<div class="nav-row">

[[index|Index]] · [[CRITICAL_FACTS|Critical Facts]] · [[log|Log]] · [[tasks/active|Tasks]] · [[08-decisions/decision-log|Decisions]] · [[08-decisions/open-questions|Open Qs]] · [[00-meta/agent-topology|Topology]] · [[00-meta/chat-instance-start-protocol|Chat Bootstrap]]

</div>

## Current Phase

> [!info] Phase 8 — Wallet & Ledger Maturity
> Credit wallet with currency-typed ledger. Architectural hooks for real-money. Three invariants landing: currency-typed ledger, RG in wallet API, audit event log.
>
> **Shipped:** T1+T14 (schema/migration) · T2 (currencies) · T4+T13 (transact refactor) · Lefthook fix
> **In flight:** T5 (wallet-limits enforcement) · T7 (account-event writers)
> **Pending:** Welcome bonus · Daily top-up · `/dev/wallet-harness` · TopBar pill · ADRs 0012-0014
>
> [[04-phases/phase-08|Phase 8 details]] · [[04-phases/phase-plan-overview|Full arc]]

## Decisions & Open Questions

<div class="dashboard-grid">
<div>

### Recent Decisions
| Date | Decision |
|------|----------|
| 04-20 | Chat start protocol canonicalized |
| 04-20 | `.processed` manifest over sweep-request |
| 04-20 | Pull-based sync replaces push |
| 04-20 | Cross-surface topology formalized |
| 04-20 | Vault authorship model documented |
| 04-20 | kepano/obsidian-skills adopted |
| 04-19 | Interrogative posture activated |
| 04-19 | Phase arc renumbered (8=Wallet) |

[[08-decisions/decision-log|Full log →]]

</div>
<div>

### Open Questions
- **Daily top-up**: manual click vs auto?
- **Welcome bonus values**: 10K/2.5K flagged for revision
- **Pixi vs CSS animations**: deferred to Phase 9
- **Velocity baseline**: no estimation data yet
- **STATE.md + GitHub Action**: blocked on planner
- **MAXMIND_DB_DIR prod**: baked-in vs fetch-on-deploy
- **mcp-obsidian**: deferred, revisit if edits degrade

[[08-decisions/open-questions|Full list →]]

</div>
</div>

## Architecture & Compliance

<div class="dashboard-grid">
<div>

### Invariants
1. [[03-architecture/currency-typed-ledger|Currency-typed ledger]]
2. [[03-architecture/verification-levels|Verification levels]]
3. [[03-architecture/geographic-data-at-signup|Geo at signup]]
4. [[03-architecture/audit-event-log|Audit event log]]
5. [[03-architecture/responsible-gaming-in-wallet-api|RG in wallet API]]
6. [[03-architecture/pure-game-logic-boundary|Pure game logic boundary]]

### ADRs
| # | Title | Status |
|---|-------|--------|
| 0012 | [[03-architecture/adr-0012-summary|Currency-typed ledger]] | Draft |
| 0013 | [[03-architecture/adr-0013-summary|Audit trail append-only]] | Active |
| 0014 | [[03-architecture/adr-0014-summary|MaxMind GeoIP & VPN]] | Active |
| 0016 | [[03-architecture/adr-0016-summary|Wallet-limits asymmetry]] | Draft (T5) |

</div>
<div>

### Compliance
- [[06-compliance/curacao-lok-overview|Curaçao LOK overview]]
- [[06-compliance/kyc-aml-requirements|KYC/AML requirements]]
- [[06-compliance/responsible-gaming-requirements|Responsible gaming]]
- [[06-compliance/restricted-territories|Restricted territories]]
- [[06-compliance/rng-certification|RNG certification]]
- [[01-strategy/ontario-constraint|Ontario constraint]]

### Review Lens
[[09-review-lens/standing-review-checklist|Standing checklist]] — applies every phase ship.

</div>
</div>

## Phase Arc

| Phase | Title | Status |
|-------|-------|--------|
| 7 | Provably-fair primitives | ✓ Shipped |
| **8** | **Wallet & Ledger Maturity** | **Active** |
| 9 | Mines | Next |
| 10 | Plinko | Planned |
| 11 | Lottery | Planned |
| 12 | Crash | Planned |
| 13 | Cmd+K | Planned |
| 14 | Meta | Planned |
| 15 | Polish | Planned |

## Vendor Stack

<div class="dashboard-grid">
<div>

### Pre-Funding (Free Tier)
[[05-vendors/current-free-tier|Current stack]] · Target burn <$300 through Phase 17
- Neon (Postgres) · Vercel · Resend · PostHog · Sentry · MaxMind GeoLite2

</div>
<div>

### Post-Funding (Preliminary)
[[05-vendors/post-funding-stack|Full stack]]
- **KYC**: Sumsub · **Crypto**: CoinsPaid · **Fiat**: Praxis
- **Bot**: Arkose Labs · **Geo**: GeoComply · **RNG**: iTech Labs

</div>
</div>

## Agent Topology

| Surface | Role | Reference |
|---------|------|-----------|
| **Chat** | Orchestration, research, strategic review | [[00-meta/chat-instance-start-protocol]] |
| **Brain** | Structured memory, decision log, handoff processing | [[CLAUDE.md]] |
| **Execution** | Code authorship, planner + implementer | `gamblino/CLAUDE.md` |
| **Design** | Visual artifacts via handoff bundles | [[00-meta/agent-topology]] |

[[00-meta/agent-topology|Full topology →]] · [[00-meta/repo-readonly-protocol|Sync protocol →]] · [[00-meta/vault-philosophy|Authorship model →]]

## Brand

[[02-brand/brand-overview|Brand overview]] · [[02-brand/voice-and-tone|Voice & tone]] · [[02-brand/visual-language|Visual language]] · [[02-brand/naming-hygiene|Naming hygiene]]

## Recent Log

```dataview
TABLE WITHOUT ID
  file.name AS "Date",
  file.size AS "Size"
FROM "10-daily"
SORT file.name DESC
LIMIT 5
```

---

<div class="subtitle">Brain v2026-04-20 · [[00-meta/conventions|Conventions]] · [[07-domain/glossary|Glossary]] · [[log|Running log]]</div>
