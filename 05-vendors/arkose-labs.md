---
type: vendor
date: 2026-04-19
tags: [vendor, #domain/vendor, #post-funding]
status: future
category: Bot Defense
---

# Arkose Labs

## Category
Bot defense — real-money grade.

## Current State
Future — post-funding. Using Cloudflare Turnstile (free) pre-funding.

## Why
Real-money grade bot defense. Turnstile is sufficient for credit-only demo; real-money requires stronger guarantees.

## Integration Shape
JavaScript SDK, server-side verification API.

## Alternatives
- Cloudflare Turnstile (current, free tier)
- reCAPTCHA Enterprise
- hCaptcha

## Decision Rationale
Turnstile free tier → Arkose paid tier at real-money launch. Step function in bot defense quality.
