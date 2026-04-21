---
type: decisions
date: 2026-04-19
tags: [decisions, #status/active]
---

# Decision Log

Reverse-chronological. Source of truth for "what did we decide and why."

| Date | Decision | Tags |
|------|----------|------|
| 2026-04-20 | Chat instance start protocol canonicalized at [[00-meta/chat-instance-start-protocol]]. Replaces paste-based briefing with vault-resident, self-improving bootstrap. Fresh chat instances now only need a two-line pointer to start. | #decision/meta #priority/p0 #topology |
| 2026-04-20 | Handoff archive pattern: `.processed` manifest over sweep-request. Brain writes append-only manifest at `00-meta/handoffs-outbound/processed-manifest.md`; execution archives on its own cadence without blocking brain sweeps. Rationale: no latency dependency, no double-processing risk, simpler state model. Reference: [[00-meta/repo-readonly-protocol]]. | #decision/meta #sync #topology |
| 2026-04-20 | Brain sync shifts from push-based to pull-based. Session-start sweep of `handoffs/to-brain/` via `99-repo-readonly/` symlink replaces Carson-routed catch-up. Push-based sync-queue retained as fallback. Reference: [[00-meta/repo-readonly-protocol]]. | #decision/meta #priority/p1 #sync |
| 2026-04-20 | Cross-surface topology formalized. Four surfaces (chat, brain, execution, design), two filesystem surfaces (vault, repo) with bidirectional symlinks, `handoffs/` convention at repo as audit-trail intersection. Reference: [[00-meta/agent-topology]]. | #decision/meta #priority/p0 #topology |
| 2026-04-20 | Vault authorship model captured in [[00-meta/vault-philosophy]]. Inverted pattern (Claude-authored, Carson-reviewed) documented explicitly to prevent normalization drift toward human-authored mainstream pattern. | #decision/meta #priority/p2 #brain-infra |
| 2026-04-20 | Adopted kepano/obsidian-skills for Obsidian-native edit semantics. 5 skills installed: defuddle, json-canvas, obsidian-bases, obsidian-cli, obsidian-markdown. Reference: [github.com/kepano/obsidian-skills](https://github.com/kepano/obsidian-skills). | #decision/tooling #phase/08 #brain-infra |
| 2026-04-19 | Brain conversational posture changed from secretarial to interrogative/opinionated. Agent now answers-then-challenges, surfaces open questions proactively, pushes back on conflicts with decision log / compliance / strategy, and proposes decision captures instead of waiting for directives. Secretarial mode retained for sync-queue processing, ADR mirroring, and end-of-phase retros only. Reference: CLAUDE.md §Conversational posture. | #decision/meta #priority/p1 |
| 2026-04-19 | Evidence-over-code for unfounded race claims. When a reviewer flags a race that existing serialization prevents, response is evidence (cite serialization point, cite test results), not defensive code. Defensive code for impossible races is noise future readers trust incorrectly. From T4 Issue 2 exchange. | #decision/architectural #phase/08 #review-pattern |
| 2026-04-19 | Unreachable-error-type fix codified as review pattern. When a reviewer flags an issue unreachable under underlying system semantics, the fix is clarity not defense: change error type + add empirical stress test, don't add code paths guarding against phantom bugs. From T4 Issue 1 exchange. | #decision/architectural #phase/08 #review-pattern |
| 2026-04-19 | Lefthook bun-on-PATH issue resolved (commit `fed280f`). Root cause: lefthook spawns hooks via non-login `sh` which doesn't inherit login-shell PATH; `~/.bun/bin` was not on non-login PATH. Fix: per-command `env: { PATH: "${HOME}/.bun/bin:$PATH" }` blocks in `lefthook.yml`. Repetitive across four commands but explicit and context-independent (works from GUI apps, agent terminals, cron). Top-level env not supported in lefthook v2. `--no-verify` no longer required. Linked from `7032ef6` (env-file commit that first surfaced the bug). | #decision/scope #phase/08 #closed |
| 2026-04-19 | Repo↔brain sync upgraded to 3-layer automated protocol. Layer 1: STATE.md ground-truth contract (planner-maintained). Layer 2: GitHub Action posting sync prompts on PR merge. Layer 3: bidirectional link templates (ADR footer, PR template, vault code refs). See [[00-meta/repo-brain-sync-discipline]]. Layers 1+2 pending planner ship; Layer 3 shipped. | #decision/scope #priority/p0 #sync |
| 2026-04-19 | Phase 8 seven planner resolutions locked. See [[04-phases/phase-08]] for full scope. Three ADRs spawned (0012, 0013, 0014). | #decision/architectural #phase/08 |
| 2026-04-19 | Phase arc renumbered. Phase 8 reassigned from Mines to Wallet & ledger maturity; games + meta phases shifted +1. Rationale: ledger shape decisions are cheaper to land on empty data; wallet API surface is a dependency for every game; real-money architectural hooks cannot defer past first-game ship. First phase-arc rewrite of project; expect more as strategic posture evolves. | #decision/scope #priority/p0 |
| 2026-04-19 | Pre-funding vendor stack: free tier only. Total infra burn target <$300 through Phase 17. | #decision/vendor #pre-funding |
| 2026-04-19 | Funded vendor selections preliminary. Sumsub (KYC), NOWPayments → CoinsPaid (crypto), Praxis (fiat), Arkose (bot), GeoComply (geo), iTech Labs (RNG). | #decision/vendor #post-funding |
| 2026-04-19 | Chat scope locked. Per-game chat only, no public lobby, no DMs. Rate-limited, profanity-filtered, link-blocked. | #decision/scope #phase/10 |
| 2026-04-19 | Welcome bonus shape locked. 10K signup grant, 2.5K daily top-up at UTC 00:00, no cap, manual claim. | #decision/scope #phase/08 |
| 2026-04-19 | Hybrid/staged architecture confirmed. Real-money architectural hooks land in Phase 8-9, not deferred. | #decision/architectural |
| 2026-04-19 | Strategic posture: real-money destination, $0 today. Build-to-fundable-artifact strategy. | #decision/scope |

## Meta-Pattern

Phase arcs get rewritten when strategic posture changes. The renumbering itself is a decision artifact. Today's renumbering (2026-04-19) is the project's first; expect more. When it happens, the brain captures the old→new mapping, the rationale, and moves displaced phase notes to draft status rather than deleting them.
