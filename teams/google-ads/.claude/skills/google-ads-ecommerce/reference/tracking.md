# Conversion Tracking Reference

Detailed reference for conversion tracking architecture, validation, and common failure modes. Loads in addition to SKILL.md when working on tracking-specific tasks.

## The full ecom funnel

We track every step:

| Step | Conversion Action | Primary? | Value? |
|---|---|---|---|
| Page view | Page view | No | No |
| Product page view | View content | No (Secondary) | No |
| Add to cart | Add to cart | No (Secondary) | No |
| Begin checkout | Initiate checkout | No (Secondary) | No |
| Purchase | Purchase | YES | YES (revenue) |
| Email signup | Lead | No (Secondary) | Optional |

Only Purchase should be marked Primary / "Include in Conversions." Everything else is Secondary (observation only).

This matters because:
- Google's bidding algorithms optimize toward Primary conversions
- Multiple primaries = optimization target is muddled
- Secondaries still appear in "All Conversions" for reporting and optimization signal

## Repeat rate

Repeat rate measures how often the same user fires a conversion within the conversion window.

- Healthy: <1.10 (same user converts ~10% of the time within window)
- Warning: 1.10–1.30
- Critical: >1.30

High repeat rate usually means:
- Tag fires multiple times on the success page (refresh, back-button)
- Multiple containers/pixels duplicate-firing
- Conversion window too long relative to typical buyer behavior

Fix at the GTM/site level, not in Google Ads.

## Attribution models

| Model | When to use |
|---|---|
| Data-driven | Default for accounts with sufficient volume. Uses ML to assign credit. |
| Last click | When account is too small for data-driven, or for clean A/B testing comparisons |
| First click | Rarely useful; biased toward top-funnel |
| Linear | Even credit; simple but coarse |
| Time decay | Weighted toward recent touches |
| Position-based | 40% first, 40% last, 20% middle |

For most ecom: data-driven if eligible, last click as fallback. Avoid changing attribution models frequently — every change retroactively rewrites historical conversion numbers.

## Enhanced conversions

What it does: matches conversion data with first-party customer data (hashed email, name, phone) to recover conversions lost to:
- Cookie-less browsers (Safari ITP, Firefox tracking protection)
- Cross-device journeys
- Ad blockers
- iOS/privacy restrictions

Should be enabled for every primary purchase action on every ecom account. Setup requires either:
- Tag-based: GTM template setup
- API-based: Server-side via the Google Ads API
- Third-party integration: Shopify app, GA4 sync

Without enhanced conversions, you're under-reporting conversions by 10–30% on most accounts.

## Backend reconciliation

Compare last-30-day Google Ads conversion value to backend revenue:

### How to compare fairly
- Use last-click attribution in Google Ads (matches how most backends attribute)
- Filter backend revenue to only paid-Google traffic where possible
- Match the date ranges exactly
- Account for refunds (negative revenue not always reflected in Ads)

### Acceptable variances
- Within 10%: ✅ healthy, normal attribution differences
- 10–25%: ⚠️ investigate — could be enhanced conversions gap, attribution model diff, or refund handling
- >25%: 🚨 something is broken

### Common causes of reconciliation gaps
- Double-counting: tag fires twice → Ads over-reports
- Missed conversions: tag failures, ad blockers → Ads under-reports
- Attribution model mismatch: Ads using DDA, comparing to backend last-click → Ads over-reports
- Refund handling: backend nets refunds, Ads doesn't → Ads over-reports
- Cross-device: enhanced conversions disabled → Ads under-reports
- Wrong currency: ✅ check currency match
- Static value vs dynamic: tag passing $1 instead of revenue → Ads under-reports value
- Time zone mismatch: Ads in PST, backend in EST → date range comparisons off

## Common failure modes

### Tag fires twice
- Symptom: repeat rate >1.30, conversion count higher than backend orders
- Cause: GTM container duplicated, tag included on multiple pages, third-party app fires same event
- Fix: deduplicate at GTM level, use enhanced conversions API mode for cleaner data

### Static value of $1
- Symptom: every purchase reported as $1 or another fixed value
- Cause: tag template set with default value, dynamic value variable not configured
- Fix: configure conversion value variable in GTM, pass purchase total

### Tracking breaks after replatform
- Symptom: conversion volume drops 50%+ overnight after a Shopify migration / theme change
- Cause: theme updates that strip checkout-complete page tags
- Fix: re-implement tracking, validate with test order

### Ad-blocker gap
- Symptom: enhanced conversions enabled, still 15%+ gap to backend
- Cause: ~15-25% of users block tracking; client-side tags can't recover
- Fix: server-side tagging via Conversion API or sGTM

### iOS conversion lag
- Symptom: conversions reported 24-72 hours late on iOS users
- Cause: SKAdNetwork / privacy-preserving attribution delays
- Fix: nothing technical — adjust expectations, use longer attribution windows

### Smart Bidding breaks after tracking change
- Symptom: campaigns enter "Learning" after any conversion config change
- Cause: tracking changes invalidate prior conversion data signal
- Fix: 14-day stabilization, don't change targets during this window

## Setup checklist for new accounts

When implementing tracking for a new ecom account, verify all of:

- [ ] Google Ads conversion tag installed on every page (or via gtag/GTM site-wide)
- [ ] Purchase conversion fires only on order confirmation page
- [ ] Purchase conversion passes dynamic order value
- [ ] Purchase conversion passes order ID for deduplication
- [ ] Currency matches account currency
- [ ] Enhanced conversions enabled and feeding (check status weekly for first month)
- [ ] Repeat rate stabilizes <1.10 after 7 days
- [ ] Backend reconciliation within 15% after 14 days
- [ ] Existing customer list uploaded
- [ ] Customer match list refreshed monthly
- [ ] GA4 import disabled (we use direct Google Ads tags, not GA4 imports — direct is more accurate)
- [ ] Server-side tagging implemented if budget allows

## Drift detection

Tracking degrades silently. Schedule monthly drift checks:

- Conversion count per campaign vs same week prior month — sudden 30%+ drops are flags
- Repeat rate trending up over time?
- Enhanced conversions match rate dropping?
- New conversion actions appearing that weren't intentional?
- Old conversion actions still firing that should be retired?

Document the answers in `outputs/[account]/tracking-monthly-[YYYY-MM].md`.
