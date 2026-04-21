---
type: vendor
date: 2026-04-19
tags: [vendor, #domain/vendor, #status/active]
---

# Vendor Stack Overview

| Category | Pre-Funding (Free Tier) | Post-Funding (Paid) |
|----------|------------------------|---------------------|
| Hosting | Self-hosted Postgres + Hetzner/Railway | Scale as needed |
| Error Tracking | [[05-vendors/sentry\|Sentry]] free tier | Sentry paid |
| CDN/Security | [[05-vendors/cloudflare\|Cloudflare]] free + Turnstile | Cloudflare Pro |
| Email | [[05-vendors/resend\|Resend]] free (3K/mo) | Resend paid |
| Analytics | [[05-vendors/posthog\|PostHog]] self-host | PostHog Cloud |
| Support | [[05-vendors/crisp\|Crisp]] free tier | Crisp paid |
| GeoIP | [[05-vendors/maxmind\|MaxMind]] GeoLite2 free | [[05-vendors/geocomply\|GeoComply]] |
| Fingerprint | [[05-vendors/fingerprintjs\|FingerprintJS]] open-source | [[05-vendors/arkose-labs\|Arkose Labs]] |
| KYC | Email verification only | [[05-vendors/sumsub\|Sumsub]] |
| Crypto PSP | None | [[05-vendors/nowpayments\|NOWPayments]] → [[05-vendors/coinspaid\|CoinsPaid]] |
| Fiat PSP | None | [[05-vendors/praxis\|Praxis]] |
| RNG Cert | None | [[05-vendors/itech-labs\|iTech Labs]] or [[05-vendors/gli\|GLI]] |
| Banking | None | [[05-vendors/bank-frick\|Bank Frick]] |

## Related
- [[05-vendors/current-free-tier]]
- [[05-vendors/post-funding-stack]]
