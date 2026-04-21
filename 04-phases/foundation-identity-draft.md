---
type: phase
date: 2026-04-19
tags: [phase, #domain/identity, #status/draft]
status: draft
---

# Foundation Track: Identity & Verification (Draft)

> Moved from Phase 9 during 2026-04-19 arc renumber. Phase number TBD — may be inserted as the arc evolves.

## Scope
Verification level system, geographic data capture at signup, profile management.

## Deliverables
- [ ] verification_level enum implementation
- [ ] verification_policy table
- [ ] Geographic data at signup (IP + MaxMind GeoLite2 + self-declared)
- [ ] restricted_for_real_money computed field
- [ ] Audit event log fully fleshed (auth, identity events)
- [ ] Profile management UI

## Exit Criteria
- [ ] Every signup captures IP, resolved country, self-declared country
- [ ] verification_level gates wallet operations via policy table
- [ ] Audit events cover all auth and identity flows

## Dependencies
- Phase 8 (wallet)
