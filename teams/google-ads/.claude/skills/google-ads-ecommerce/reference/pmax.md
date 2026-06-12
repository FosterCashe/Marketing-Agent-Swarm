# Performance Max Reference

PMax is where most ecommerce ad budget lives in 2026. It's also the hardest to optimize because Google automates most decisions. Your job: pull the levers humans still control.

## What humans actually control in PMax

1. **Asset group structure** — how products are grouped
2. **Asset variety** — what creative inputs Google has to work with
3. **Audience signals** — what we tell Google about ideal customers
4. **Search themes** — what queries we want to be eligible for
5. **Brand exclusions** — what NOT to bid on
6. **Campaign-level tROAS / target** — efficiency target
7. **Product feed** — titles, images, prices, attributes, custom labels
8. **Budget** — how much, allocated where
9. **Negative keywords** — at the account level (not yet at campaign level for PMax in all accounts)

Everything else is Google's call. Recommendations that try to control things outside this list are wasted breath.

## Asset group health checks

For each asset group, evaluate:

### Conversion volume
- ≥30 conversions/30d → fully out of learning, optimize freely
- 5–30 conversions/30d → working but limited signal
- <5 conversions/30d → insufficient learning, do NOT optimize aggressively
- 0 conversions/30d AND >2 weeks old AND >$200 spent → asset group is broken, investigate

### Efficiency vs target
- ROAS within ±20% of campaign target → healthy
- ROAS 50–80% of target → flag, but check if asset group is in learning
- ROAS <50% of target AND not in learning → recommend pause/restructure
- ROAS >150% of target → flag as opportunity (target may be too conservative)

### Ad strength
- "Excellent" / "Good" → fine
- "Average" → opportunity to add assets
- "Limited" / "Poor" → fix immediately, missing critical asset types

### Asset count minimums
Asset groups should have at least:
- 5 images (recommended: 10–15)
- 1 logo (recommended: 2 — square + landscape)
- 5 headlines (recommended: 10–15)
- 5 descriptions (recommended: 5)
- 1 video (recommended: 2–3)
- 1 long headline (90 char)

Most common gap: video. If no video, Google generates one from images — these auto-generated videos perform poorly. Recommend adding even a simple video.

### Age (learning runway)
- 0–6 weeks: monitor only, do not optimize
- 6–12 weeks: light optimization (asset additions, audience signal updates)
- 12+ weeks: full optimization

## Product-level performance (listing groups)

Pull `pmax-listing-groups-30d.csv` for these checks.

### Top performers (top 20% by revenue)
- Are they getting 80%+ impression share?
- If not, why? (budget-limited, bid-limited, ad rank)
- Should they be broken into their own asset group with their own budget?

### Wasted spend candidates
Products with:
- ≥$100 spend in 30d AND zero conversions → exclusion candidate
- ≥3x target CPA in spend AND zero conversions → exclusion candidate
- Spend > 5% of campaign budget AND ROAS <30% of target → strong exclusion candidate

Threshold scaling by account size:
- Small accounts (<$5k/mo PMax): use $50 spend threshold
- Mid accounts ($5k–$25k/mo): use $100 spend threshold
- Large accounts (>$25k/mo): use $500 spend threshold

### Dark inventory (zero impressions)
Products with zero impressions in 30d are usually one of:
- Disapproved in Merchant Center → fix the feed
- Out of stock → expected, but flag if it persists
- Excluded by an asset group filter → check filter logic
- Lost auctions due to low bid → budget/bidding issue

Always check Merchant Center diagnostics before recommending product-level changes.

### Margin awareness
If `data/[account]/product-margins.md` exists:
- Cross-reference top spend products with margin tiers
- Flag spend on low-margin products that's crowding out high-margin
- A high-revenue, low-margin product might be a worse use of budget than a lower-revenue, high-margin one

## Asset group structure recommendations

### When to break out a new asset group
- Different product category that needs distinct creative angle
- Different price tier (luxury vs budget)
- Different audience signal (gift-buyers vs self-buyers)
- Different margin tier (where you want different efficiency targets)
- Top performer that warrants its own creative + audience treatment

### When to consolidate asset groups
- Two asset groups with <5 conversions each, similar product mix → consolidate to get out of learning
- Asset groups with overlapping audience signals and similar performance

### Common structural mistakes
- One asset group covering the entire catalog → no segmentation, can't optimize
- Asset groups split by demographics rather than product → demographics belong as audience signals, not group structure
- Too many asset groups → conversion volume diluted, none get out of learning

## Audience signals

Audience signals tell Google who you think your customers are. They're guidance, not targeting — Google still decides who to show to.

Effective signals to attach:
- **Customer match list:** past purchasers (set as new customer acquisition signal too)
- **Website visitor list:** 30d, 60d, 180d
- **Cart abandoners:** powerful signal
- **Custom segment:** "people who searched [your category]"
- **In-market segments:** Google's purchase-intent audiences for your category
- **Detailed demographics:** if your product has clear demo skew

Best practice: attach 3–5 strong signals per asset group, not a kitchen sink.

## Search themes

Search themes are explicit hints to Google about queries you want eligibility for. Use when:
- You have keyword research showing high-intent queries Google may not surface
- Launching a new product/category
- Defending against competitor bidding

Don't go overboard — 5–10 strong themes per asset group is plenty. Themes don't override negatives; if a query matches both a search theme AND a negative keyword, it won't serve.

## Brand exclusions

For non-brand PMax campaigns, **always** apply a brand exclusion list with all variations of:
- Your brand name
- Common misspellings
- Sub-brand and product line names
- Trademarked terms

Exception: if you've intentionally not built a separate brand campaign and want PMax to handle brand traffic, leave brand inclusions on. But this is rare — separate brand handling is almost always better.

## Campaign segmentation strategy

For accounts >$10k/mo PMax spend, segment campaigns by:

### By margin tier (preferred for most ecom)
- High-margin PMax: aggressive tROAS target, larger budget
- Mid-margin PMax: standard target
- Low-margin PMax: conservative target, smaller budget (or excluded)

### By category (where catalog is diverse)
- Each category gets distinct creative, audience signals, search themes
- Allows category-specific tROAS targets reflecting category economics

### By promotional state
- "Always-on" PMax: standard products
- "Promo" PMax: discounted/sale products with their own creative

Don't segment by:
- Geography (use location targeting within campaigns)
- Device (PMax doesn't allow device-only campaigns; use bid adjustments)
- New vs returning customer (use new customer acquisition value bonus instead)

## Reporting limitations to know

PMax reporting is intentionally limited. These are the realistic data points you have:
- Campaign-level performance
- Asset group performance (limited — conversion attribution within asset group)
- Listing group / product-level performance (good — use this heavily)
- Asset performance (good/best/low — coarse but useful)
- Search themes performance (limited)
- Insights tab: audience insights, search categories, asset insights

You do NOT have:
- Search term–level data at the granularity of standard search
- Bid-level control
- Day-of-week / hour-of-day reporting in detail
- Placement-level reporting

Optimization recommendations must be feasible given these constraints. "Bid up on Tuesdays" is not a PMax recommendation; it's a Search recommendation.

## Common PMax failure modes

- **Asset group never escapes learning:** conversion volume too low, consolidate or pause
- **Spend concentrated on 5 products:** Google found cheap conversions and won't explore — break out top performers, force diversification with separate asset groups
- **Brand cannibalization:** non-brand PMax bidding on brand queries — apply brand exclusion list immediately
- **Cheap-traffic spiral:** low ROAS but high volume on low-value products — set higher tROAS or exclude cheap products
- **Feed disapproval cascading:** one product issue triggers broader scrutiny — clean Merchant Center diagnostics weekly
- **New campaign cold-start:** new PMax with no audience signals takes 4–6 weeks; impatience kills good campaigns
