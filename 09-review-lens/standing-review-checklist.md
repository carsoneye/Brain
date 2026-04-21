---
type: review-lens
date: 2026-04-19
tags: [review-lens, #priority/p0, #status/active]
---

# Standing Review Checklist

Applied to every shipped phase. Every item here has bitten us or will bite us.

## Language & Leakage
- [ ] Internal language leaking to users (phase numbers, agent names, internal slugs)
- [ ] Comments revealing architecture in client bundles
- [ ] Console logs / source maps in prod / exposed dev routes / API route leakage

## Placeholder & Default Traps
- [ ] Placeholder data on live routes (the badge-with-zero-hash precedent)
- [ ] Default scaffolding shipping unintentionally (Next default favicon, OG, etc.)

## UX Quality
- [ ] Empty states that look like bugs
- [ ] Loading states >200ms without skeletons
- [ ] Error states showing stack traces

## Integrity
- [ ] Predatory dark patterns (especially relevant given trajectory)
- [ ] Accessibility holes (keyboard, SR, contrast)
- [ ] Competitor brand names anywhere (see [[02-brand/naming-hygiene]])

## Architectural Guards
- [ ] Currency-typed ledger preserved on every new wallet-touching feature
- [ ] Verification-level policy checks on every new wallet operation
- [ ] Bonus-farming surface for any new retention loop
