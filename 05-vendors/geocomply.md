---
type: vendor
date: 2026-04-19
tags: [vendor, #domain/vendor, #domain/compliance, #post-funding]
status: future
category: Geofencing
---

# GeoComply

## Category
Geolocation compliance — casino industry standard.

## Current State
Future — post-funding. Using MaxMind GeoLite2 (free) pre-funding.

## Why
Casino industry standard. GLI-licensed for regulated markets. Required by multiple jurisdictions for real-money operations. VPN detection, proxy detection, location spoofing detection.

## Integration Shape
SDK integration, server-side verification, continuous session monitoring.

## Alternatives
- MaxMind GeoLite2 (current, free tier — IP-only, no VPN detection)
- MaxMind GeoIP2 (paid, still IP-only)

## Decision Rationale
MaxMind free tier → GeoComply at real-money launch. GLI certification makes it the only serious option for regulated gaming.
