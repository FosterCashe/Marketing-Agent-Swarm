# Monthly Review Playbook

**Time budget:** 2–4 hours per account
**Cadence:** Once per month, aligned with client reporting cycle
**Goal:** Strategic assessment beyond weekly tactical optimization

## Definition of done

Done when:
1. All weekly checks for the month have been reviewed (look for patterns)
2. Account-wide structural assessment is complete
3. Audience and targeting layer has been reviewed
4. Creative testing performance has been documented
5. New campaign opportunities have been identified
6. Monthly client report draft is in `outputs/[account]/monthly-[YYYY-MM].md`

## Monthly-specific tasks (in addition to a weekly run)

### Structural review

Review the three-tier architecture against current account state:

- **Brand campaign:** Is impression share 85%+? If lost-IS-to-rank is high, ad rank issue (CPC or quality score). If lost-IS-to-budget, budget issue.
- **Non-brand campaign:** Is brand leakage controlled? Pull search terms — any brand terms slipping through?
- **Catch-all/Dynamic:** Producing useful learnings? Mine for new keyword candidates and seed new campaigns/ad groups.
- **PMax campaigns:** Segmented appropriately by category or margin tier? Cross-account: are top-margin products getting their fair share of spend?

### Campaign trimming

Once per month, prune:
- Keywords with >$X spend, zero conversions in 60d → pause (threshold scales to account size)
- Ad groups with <5 active keywords → consolidate or expand
- Ads where one variant has been clearly losing for 30+ days → pause and replace
- Campaigns with consistently <50% impression share AND can't justify budget increase → consider consolidation

Threshold guidance for spend-based pruning:
- Small accounts (<$5k/mo): pause keyword if >$50 spent with no conversion in 60d
- Mid accounts ($5k–$25k/mo): >$200 spent
- Large accounts (>$25k/mo): >$500 spent OR >3x target CPA

### Audience & targeting layer

Check monthly:
- **Dayparting:** Pull hour-of-day and day-of-week performance. Bid adjustments where clear patterns exist (>30% CPA delta).
- **Location:** Review geo performance. Bid adjust or exclude underperforming regions. Watch for unintended geo expansion.
- **Demographics:** Age, gender, household income performance. Bid adjustments where data supports it.
- **Audiences:** Are remarketing, customer lists, and similar audiences attached for observation? Move to bid adjustment when data is sufficient.

### Creative testing review

For each ad group with RSAs:
- Pull ad-level performance for the month
- For each ad group: is there a clear winner (CTR + CVR)?
- If yes: pause loser, duplicate winner, write a new variant with one differentiated element
- If no clear winner: ads are too similar — write a more differentiated variant

Reference: `reference/creative-testing.md`

### New campaign opportunities

Sources to mine monthly:
- Dynamic search campaign search terms → seed new keyword campaigns
- High-converting search terms in catch-all not yet broken out
- Auction insights → competitor campaigns we should match
- Merchant Center: new product launches that need their own asset groups
- Customer feedback / sales themes that suggest new ad angles

For each opportunity, draft a one-paragraph proposal: goal, expected scale, budget needed, structural fit. Add to `outputs/[account]/campaign-pipeline.md`.

### Month-over-month trend check

Compare this month vs prior month vs same month last year:
- Spend
- Conversions
- ROAS / CPA
- New customer % (if tracked)
- AOV

Flag any trend >20% off expected. Distinguish between:
- Seasonality (expected, document for next year)
- Account changes (something we did)
- External factors (market, competition, client product/pricing changes)
- Tracking artifacts (changes to attribution, tag setup, GA versions)

## Monthly client report

The monthly report follows a standard template. See `reference/output-formats.md#monthly-client-report`.

Sections:
1. Headline performance (vs last month, vs target)
2. What we did (changes made, tests run)
3. What worked
4. What didn't work and why
5. Next month's plan (3–5 priorities)
6. Open questions for the client

The agent writes the draft. The human reviews and adds qualitative context, client-relationship nuance, and strategic framing before sending.
