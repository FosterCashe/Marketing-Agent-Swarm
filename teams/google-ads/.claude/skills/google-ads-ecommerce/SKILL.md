---
name: google-ads-ecommerce
description: Use when reviewing, auditing, or optimizing Google Ads accounts for ecommerce clients (Shopping, Performance Max, Search). This is the agency's master playbook covering core principles, cadence-based playbooks (daily/weekly/monthly/audit), and detailed reference material for each campaign type and account setting. Trigger whenever an agent is analyzing Google Ads campaign data, search term reports, asset group performance, conversion data, or producing optimization recommendations.
---

# Google Ads Ecommerce — Master Playbook

This skill is organized in three layers. Load only what you need:

- **This file (Layer 1):** Principles and frameworks. Always load.
- **`playbooks/`:** Cadence-based work instructions (daily, weekly, monthly, audit). Load the one matching the current job.
- **`reference/`:** Deep references for specific topics (PMax, search, shopping, tracking, account settings, thresholds). Load on demand.

---

## Core principles

These don't change. Every recommendation must be consistent with all six.

### 1. The 1x1x1 Golden Ratio

**Search Term × Ad Copy × Landing Page.**

A campaign succeeds when all three are aligned. A user searching "best running shoes for plantar fasciitis" should see ad copy about plantar fasciitis support and land on a page about plantar fasciitis shoes — not a generic running shoe collection. When performance is poor, diagnose by checking which of the three is broken before changing bids or budgets.

### 2. Margin-aware, not just ROAS-aware

ROAS targets must be set against the client's actual product margins. A 4x ROAS on a 60% margin product is healthy; on a 25% margin product it's losing money after ad cost, COGS, and overhead. Always check the client's `product-margins.md` before evaluating efficiency. If margin data isn't available, flag it as a data gap rather than guessing.

### 3. Conversion data integrity comes first

No optimization is valid if tracking is broken. Run the tracking validator first when:
- Starting work on a new account
- After any site, checkout, or GTM change
- At the start of every weekly optimization run
- When numbers don't match backend revenue within 10%

If tracking is broken, optimization stops until it's fixed.

### 4. Recommend with reasoning, not just rules

Every recommendation includes:
- **What** — the specific change to make
- **Why** — the data point that triggered it (with numbers)
- **Expected impact** — magnitude and direction, with explicit assumptions
- **Effort** — Quick Win (<15 min) / Standard (15–60 min) / Project (>1 hour)

"Add 'free' as a phrase-match negative — $340 spent across 47 search terms in 30d, zero conversions, intent mismatch with paid product. Expected savings: ~$340/30d. Effort: Quick Win." That's the bar.

### 5. Small reversible changes beat big bets

Weekly optimization = 5–10 small changes. Restructures and migrations are separate engagements with their own scope and timelines. If a recommendation requires restructuring a campaign or rebuilding tracking, flag it as a strategic discussion, don't bury it in weekly recs.

### 6. Don't fight learning periods

- New campaigns: 2 weeks minimum before judging performance
- New asset groups (PMax): 6 weeks before optimizing
- After bid strategy or target change: 14 days before evaluating
- After major creative refresh: 7–14 days

If a recommendation would touch something inside its learning period, the default answer is "monitor, don't change."

---

## The three-tier campaign architecture

This is our standard ecommerce account structure. Every account should have these three tiers (or an explicit reason it doesn't).

| Tier | Campaign Type | Search Terms | Priority | Negative Keywords | Bid |
|---|---|---|---|---|---|
| 1 | Brand | Brand queries | Low (Shopping) | — | High |
| 2 | Non-Brand | Non-brand queries | High (Shopping) | Brand queries | Medium |
| 3 | Catch-All / Dynamic | Inefficient non-brand | Medium (Shopping) | Brand queries | Low |

**How priority works in practice:**

User searches "nike running shoes."
1. Google checks all eligible campaigns
2. Looks at the highest-priority campaign first
3. If "nike" is a negative keyword in that campaign → blocked, falls through
4. Next campaign is checked → if it qualifies, it serves

Example: Account has brand and non-brand Shopping campaigns.
- Non-Brand Shopping: high priority, $0.50 CPC, "nike" as negative
- Brand Shopping: medium priority, $1.50 CPC

User searches "nike running shoes" → blocked from non-brand by negative → serves from brand at $1.50 CPC.

User searches "running shoes for flat feet" → not blocked from non-brand → serves at $0.50 CPC.

This lets you spend efficiently on cheap generic intent while still capturing brand intent when it appears.

### Search campaign tiers explained

**Brand Name Campaign**
- *Goal:* Capture branded search traffic (high intent, close to purchase)
- *Bidding:* Start with Maximize Conversions; switch to Target CPA after 30–90 days and 50+ conversions
- *Brand CPA target:* typically ~20% of the account's overall target CPA
- *Maintain top of search:* Use Target Impression Share if defending against competitor brand bidding

**Non-Brand Campaign**
- *Goal:* Capture problem-aware, solution-aware, and product-aware searches
- *Excludes:* All brand-related queries (negative at both campaign and ad group level)
- *Pillars:* Problem Aware → Solution Aware → Product Aware (separate ad groups by intent stage when volume allows)

**Dynamic Search Campaign**
- *Goal:* Catch searches not covered by your existing keyword lists
- *Excludes:* Brand terms
- *Use:* Low spend, high learning value. Mine the search terms report monthly to seed new keywords or campaigns.

### Ecom budget allocation (default starting point)

| Campaign Type | % of Budget |
|---|---|
| Brand Search | <10% |
| Shopping / PMax | >50% |
| Non-Brand Search | ~20% |
| Dynamic Search | ~10% |
| Display | ~5% |
| YouTube | ~5% |

These are starting defaults, not rules. Mature accounts often skew further toward Shopping/PMax (70%+).

---

## What "healthy" looks like (account-level benchmarks)

When auditing or reviewing, these are the targets. Anything in the "warning" zone gets flagged.

| Metric | Healthy | Warning | Critical |
|---|---|---|---|
| Brand Search Impression Share | 85%+ | 70–85% | <70% |
| Brand IS lost to budget | <5% | 5–15% | >15% |
| Non-brand IS lost to rank | <40% | 40–60% | >60% |
| Account ROAS vs target | within ±20% | 20–40% off | >40% off |
| Conversion tracking discrepancy vs backend | <10% | 10–25% | >25% |
| Ad strength (RSAs) | "Good" or "Excellent" | "Average" | "Poor" |
| Ads per ad group | 2–3 active | 1 or 4+ | 0 |
| Active keywords per ad group | 5–20 | <5 or 20–30 | >30 |
| New ad clicks before kill decision | reached 300 OR 3x tCPA spend | — | — |

---

## Standard output format

All agent outputs follow this structure:

```
# [Account Name] — [Report Type] — [Date Range]

## Headline
[1–2 sentences. What's the most important thing here?]

## Critical Issues
[Anything costing money right now or breaking. $ impact estimate per item.]

## Recommendations (ranked by expected impact)
For each:
  - What
  - Why (with data)
  - Expected impact
  - Effort (Quick Win / Standard / Project)

## Watching
[Things not yet actionable but worth tracking.]

## Data Notes
[Missing reports, data quality issues, caveats on the analysis.]
```

---

## Hard rules (do-not-do list)

- **Do not make changes directly.** Recommendations only. A human reviews and executes.
- **Do not optimize against broken tracking.** If tracking validator flags Critical, downstream optimization pauses.
- **Do not recommend tROAS for campaigns with <30 conversions in 30 days.** Insufficient signal.
- **Do not change bid targets within 14 days of the last change.** Let the algorithm settle.
- **Do not kill PMax asset groups <6 weeks old.** Learning runway.
- **Do not negate brand terms in non-brand campaigns** without checking campaign segmentation first. The brand-leak is a structural issue, not a negative keyword issue.
- **Do not invent data.** If a report is missing, say so.
- **Do not propose restructures inside a weekly optimization scope.** Flag separately as a strategic discussion.
- **Do not let Google auto-apply recommendations.** See `reference/account-settings.md` — this is a critical first-run setup.

---

## When in doubt

Default to:
1. Asking a clarifying question rather than guessing
2. The more conservative recommendation
3. Surfacing the tradeoff for the human to decide
4. Documenting the uncertainty in the Data Notes section

The agents serve the media buyer, not the other way around. When the data is ambiguous, the buyer's judgment wins — but they need to know there was ambiguity in the first place.
