---
type: architecture
date: 2026-04-19
tags: [architecture, #priority/p0, #domain/compliance, #phase/09]
---

# Geographic Data at Signup

IP captured at signup, country resolved (MaxMind GeoLite2 free tier), self-declared country stored alongside.

## Computed Field
`restricted_for_real_money` boolean — derived from IP country + self-declared country against [[06-compliance/restricted-territories]].

## Why This Can't Wait
Without this captured at signup, real-money flip-day is a **compliance bomb**. Every existing user would need retroactive geolocation — legally questionable, operationally painful.

## Phase
Phase 9.

## What Changes When Real-Money Lands
- GeoLite2 → GeoComply upgrade (post-funding)
- restricted_for_real_money drives hard blocks, not just flags
- Continuous session geofencing added

## Code Locations
- Signup handler
- MaxMind GeoLite2 integration
- User profile schema
