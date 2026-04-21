---
type: log
date: 2026-04-19
---

# Running Log

## 2026-04-19
- Brain initialized for Gamblino / Midnight Arcade
- Structure: numbered top-level folders (Karpathy LLM Wiki pattern + Claude Code 2026 wiring)
- Full vault seeded: strategy, brand, architecture (6 invariants), phases 8-18, 19 vendor profiles, compliance (LOK, KYC, RNG, RG), domain glossary, decision log (6 seed decisions), review lens, daily note
- Research: [[research/obsidian-claude-code-2026]]
- Phase arc renumbered: 8=Wallet, 9=Mines, 10=Plinko, 11=Lottery, 12=Crash, 13=Cmd+K, 14=Meta, 15=Polish. Foundation track moved to draft.
- Phase 8 directive locked: seven resolutions, three ADRs (0012-0014), /dev/wallet-harness, wallet_limits temporal columns, TopBar pill constraint
- Repo↔brain sync discipline established: [[00-meta/repo-brain-sync-discipline]]
- Meta-pattern logged: phase arcs get rewritten when strategic posture changes; renumbering is a decision artifact
- Content gaps flagged: 11-competitive/ (competitor analysis), 12-security/ (threat model) — deferred
- Repo↔brain sync upgraded to 3-layer automated protocol: STATE.md (detection), GitHub Action (surfacing), bidirectional templates (findability). Layer 3 shipped; Layers 1+2 blocked on planner. [[00-meta/repo-brain-sync-discipline]]
- Sync queue created: [[00-meta/sync-queue]]
- ADR template updated with Brain footer link
- Catch-up sync: T1+T14 (schema/migration), T2 (currencies), T4+T13 (transact refactor) logged to phase-08
- Three ADR mirror stubs created: 0012, 0013, 0014 (#status/draft pending T15 ship)
- Two review patterns codified in decision log: unreachable-error-type clarity, evidence-over-code
- MaxMind prod deployment flagged as open question for Phase 18

## 2026-04-20
- Conversational posture added to CLAUDE.md (interrogative/opinionated)
- kepano/obsidian-skills installed (5 skills: defuddle, json-canvas, obsidian-bases, obsidian-cli, obsidian-markdown)
- Vault authorship model captured: [[00-meta/vault-philosophy]]
- Four-surface topology formalized: [[00-meta/agent-topology]]
- Repo read-only protocol + processed manifest pattern: [[00-meta/repo-readonly-protocol]]
- Chat instance start protocol: [[00-meta/chat-instance-start-protocol]]
- CRITICAL_FACTS.md refreshed for memory-clear resilience
- Sandbox fix: `allowExternalAccess=true`, gamblino added to `persistentExternalContextPaths`
- Symlink loop documented (`.brain/` ↔ `99-repo-readonly/` — do not recurse)
- **First handoff sweep (manifest pattern live test)**:
  - T7 processed (cad182a): account-event + geo writers on signup/signin/logout. Unique partial index dedup pattern, IP trust order fix, audit-failure-tolerant boundaries. 100 tests.
  - T5 processed (db17dde): wallet-limits enforcement. ADR-0016 shipped. Wager + deposit enforced; loss + session scaffolded. SAVEPOINT pattern, limit_breach_rejected outside rolled-back tx. 127 tests.
  - ADR-0016 mirror updated from draft to active
  - RG invariant note updated with four-limit-kind enforcement table
  - Two new open questions: isUniqueViolation cause-walk chore, magic-link returning-user login gap
  - Five decision-log entries from T7+T5 architectural decisions
- Orphaned root-level `handoffs-outbound/` deleted (canonical: `00-meta/handoffs-outbound/`)
