---
type: decisions
date: 2026-04-19
tags: [decisions, #status/active]
---

# Open Questions

Decisions deferred. Revisit as context develops.

## Phase 8
- **Daily top-up claim mechanic**: manual click vs automatic on first request? Recommendation pending Carson confirm.
- **Welcome bonus values for testing**: locked at 10K/2.5K but flagged for revision based on Phase 8 feel.
- ~~**ADR-0014 subject**~~: resolved — MaxMind GeoIP & VPN Detection. See [[03-architecture/adr-0014-summary]].
- **`isUniqueViolation` cause-walk normalization**: `src/lib/auth/signup.ts` has shallow version (doesn't walk `err.cause` chain). Two files use the deep version (magic-link-first-load.ts, limits.ts). Needs shared helper at `src/lib/db/errors.ts`. Chore ticket, not blocking. `#phase/08 #priority/p2`
- **Magic-link returning-user login events not captured**: NextAuth `events.signIn` callback has no request context, so geo capture requires plumbing request store through NextAuth internals. Gap for Phase 8b or Phase 11. `#phase/08 #priority/p2`


## Games
- **Pixi vs CSS-driven animations** for game stages: defer to Phase 9.

## Markets
- **Real-money launch target market priority order**: defer until 3 months pre-launch.

## Velocity & Estimation
- **Phase 8 retro needs actual-vs-estimated time**. No velocity baseline exists yet. Phase 7 should be back-filled retroactively with rough numbers from agent reports if reconstructible.

## Sync Protocol — Pending Planner Ship
- **Layer 1 — STATE.md**: Planner agent needs to create and maintain `gamblino/STATE.md`. Format spec in [[00-meta/repo-brain-sync-discipline]]. Blocked until planner ships. Track: when STATE.md exists and is current, move to decision log with `#sync` tag.
- **Layer 2 — GitHub Action**: Planner agent needs to add `.github/workflows/brain-sync-prompt.yml` to gamblino. Watch-list and mapping table defined in [[00-meta/repo-brain-sync-discipline]]. Blocked until planner ships. Track: when action fires on first PR merge, move to decision log.
- **Layer 2 — PR Template**: Planner agent needs to create `.github/pull_request_template.md` with "Brain notes affected" section. Blocked until planner ships.

## Content Gaps
- **No competitor analysis folder yet**. Worth adding `11-competitive/` with profile notes on the dozen-or-so Curaçao crypto casinos in roughly the same positioning band. Useful for marketing planning and brand differentiation evaluation. Don't seed now; flag as future content gap.
- **No threat model document yet**. Casino threat surface — credential stuffing, bonus farming, multi-account farming, payout fraud, chargeback-equivalents on crypto, collusion in P2P games — deserves atomic notes under a `12-security/` folder eventually. Defer until Phase 11 (anti-abuse) is the next-up planning conversation.

## Infrastructure
- **MAXMIND_DB_DIR prod deployment story**: Prod deployment — baked-in-image vs fetch-on-deploy. CI uses checked-in test fixture `.mmdb`. Dev uses engineer-local download. Env var renamed from `MAXMIND_DB_PATH` to `MAXMIND_DB_DIR` in `7ad2104`. `#status/active #priority/p2 #phase/18 #vendor/maxmind`

## Vendor Profiles
- **Funded-stack vendor profiles are research-scoped, not evaluation-scoped**. Each will need re-evaluation closer to funding. Vendor pricing and positioning shift quarterly.

## Brain Infrastructure
- **mcp-obsidian adoption decision**: v0.11.2 (April 2026) ships AST-aware YAML preservation and soft-delete safety. Defer adoption unless kepano/obsidian-skills doesn't cover needed edit semantics or vault-wide BM25 search becomes necessary. Revisit if edit quality degrades (frontmatter clobbering, .obsidian/ contamination, search gaps). `#brain-infra #priority/p2`

## Topology
- ~~**Archive mechanism for processed `handoffs/to-brain/` entries**~~: resolved — `.processed` manifest pattern adopted. See decision log 2026-04-20. `#closed`
