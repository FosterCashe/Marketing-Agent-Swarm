# Thresholds Reference

Single source of truth for the numerical decisions agents make. When in doubt, use these. When the situation calls for a different threshold, document why in the report.

## Account size tiers

Many thresholds scale to account size. Definitions:

| Tier | Monthly Spend | Description |
|---|---|---|
| Small | <$5k/mo | Single-channel, often single-product |
| Mid | $5k–$25k/mo | Multi-campaign, established |
| Large | $25k–$100k/mo | Multi-channel, segmented |
| Enterprise | >$100k/mo | Complex, multi-team, often multi-account |

## Search terms — negative keyword candidates

| Account Size | Spend Threshold (no conv) | Time Window |
|---|---|---|
| Small | $25 | 30 days |
| Mid | $50 | 30 days |
| Large | $200 | 30 days |
| Enterprise | $500 | 30 days |

Alternative trigger: spend ≥ 3x campaign target CPA with zero conversions. Use whichever fires first.

## Search terms — positive keyword candidates

Surface as opportunities when a search term has:
- 3+ conversions in 30 days
- Not currently an active keyword
- Conversion rate > campaign average

## PMax — wasted spend on products

| Account Size | Spend Threshold (no conv) | Time Window |
|---|---|---|
| Small | $50 | 30 days |
| Mid | $100 | 30 days |
| Large | $500 | 30 days |
| Enterprise | $1,000 | 30 days |

## PMax — asset group health

| Metric | Healthy | Warning | Critical |
|---|---|---|---|
| Conversions/30d | 30+ | 5–30 | <5 |
| ROAS vs target | within ±20% | 50–80% of target | <50% of target |
| Ad strength | Excellent / Good | Average | Limited / Poor |
| Asset count: images | 10+ | 5–9 | <5 |
| Asset count: videos | 1+ | 0 (auto-generated) | — |
| Age | 6+ weeks | 0–6 weeks (no opt) | — |

## Bid strategy targets

### tROAS hit-rate alignment
| Performance vs target | Action |
|---|---|
| Within ±20% | Healthy, no change |
| 30%+ over target consistently (30+ days) | Target too conservative, recommend loosening |
| 30%+ under target consistently | Too aggressive OR tracking issue → investigate first |
| 50%+ off in either direction | Strategic intervention needed |

### tCPA hit-rate alignment
Same logic as tROAS.

### Minimum data requirements
- tROAS / tCPA: minimum 30 conversions in 30 days
- Maximize Conv / Maximize Conv Value: any volume
- Manual CPC: any volume (but rarely the right choice in 2026)

### Cooldown after change
- Any target change: 14 days minimum before evaluation
- Bid strategy switch: 14 days
- Major budget change: 7 days

## Budget pacing

| Status | Indicator | Action |
|---|---|---|
| Healthy | Spending 90–110% of daily budget on average | None |
| Underspending | Spending <80% of daily budget consistently | Diagnose: bid too low, ad rank issue, low search volume |
| Limited by budget | Spending 130–200% of daily budget consistently (Google can spend up to 2x) | Raise budget if profitable |
| Erratic | High day-to-day variance (>50%) | Check for ad disapprovals, daypart issues |

## Account-level health

| Metric | Healthy | Warning | Critical |
|---|---|---|---|
| Brand Search IS | 85%+ | 70–85% | <70% |
| Brand IS lost to budget | <5% | 5–15% | >15% |
| Brand IS lost to rank | <10% | 10–20% | >20% |
| Non-brand IS lost to rank | <40% | 40–60% | >60% |
| Account-level CPA vs target | within ±20% | 20–40% off | >40% off |
| Account-level ROAS vs target | within ±20% | 20–40% off | >40% off |
| Tracking discrepancy vs backend | <10% | 10–25% | >25% |

## Creative testing

| Metric | Threshold |
|---|---|
| Clicks before declaring ad winner | 100–200 per ad |
| Clicks before killing new ad with no conversions | Lesser of 300 OR 3x target CPA in spend |
| Clicks before killing new ad with poor CTR | 200 with CTR <50% of ad group avg |
| Days to wait between creative refresh per ad group | 14 days minimum |

## Ad group structure

| Metric | Healthy |
|---|---|
| Active RSAs per ad group | 2–3 |
| Active keywords per ad group | 5–20 |
| New ad group conversion threshold for confidence | 30+ in 30 days |

## Repeat rate (conversion tracking)

| Range | Status |
|---|---|
| <1.10 | Healthy |
| 1.10–1.30 | Warning |
| >1.30 | Critical |

## Reconciliation gap (Ads vs backend revenue)

| Range | Status |
|---|---|
| <10% | Healthy |
| 10–25% | Warning |
| >25% | Critical |

## When to deviate from these

These thresholds are defaults. Override when:
- The client's business context demands it (unique seasonality, very high or very low margins, etc.)
- The data window is non-representative (post-launch, post-promotion, etc.)
- A specific account has documented different thresholds in `account-context.md`

When deviating, document the reasoning in the report so the human reviewer can validate the call.
