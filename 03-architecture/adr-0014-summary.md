---
type: adr-summary
date: 2026-04-19
tags: [architecture, adr, #phase/08, #domain/compliance, #status/active]
adr: "0014"
---

# ADR-0014 Summary: MaxMind GeoIP & VPN Detection

> Repo: [docs/adr/0014-maxmind-geoip-vpn.md](https://github.com/carsoneye/gamblino/blob/phase/08-wallet-ledger/docs/adr/0014-maxmind-geoip-vpn.md)

## Decision
Geographic data captured at signup via MaxMind GeoLite2. IP resolved to country, stored alongside self-declared country. `restricted_for_real_money` boolean derived from both.

## As-Implemented
- `MAXMIND_DB_DIR` env var (renamed from `MAXMIND_DB_PATH` in chore commit `7ad2104`)
- GeoLite2 free tier for pre-funding; upgrades to [[05-vendors/geocomply]] post-funding
- CI uses checked-in test fixture `.mmdb`
- Dev uses engineer-local download

## Phase 11 Follow-Up
VPN detection and continuous session geofencing deferred to Phase 11 (anti-abuse). GeoLite2 provides IP-to-country only; no VPN detection capability. Real-money grade requires GeoComply.

## Related
- [[03-architecture/geographic-data-at-signup]]
- [[05-vendors/maxmind]]
- [[05-vendors/geocomply]]
- [[04-phases/phase-08]]

---
Brain: `vault://03-architecture/adr-0014-summary.md`
