# Weekly Optimization Playbook

**Time budget:** 30–60 minutes per account
**Cadence:** Once weekly, same day each week (typically Monday or Tuesday)
**Goal:** Make 5–10 small reversible improvements based on the prior week's data

## Definition of done

Done when:
1. Tracking validator has run and returned non-Critical status (or Critical issues are documented and optimization is paused)
2. Search terms review has logged all candidates >$50 wasted in 30d
3. PMax/Shopping audit has reviewed every active asset group and flagged any Warning-tier issues
4. Bid strategy review has checked every active campaign against its target
5. A synthesized report has been written to `outputs/[account]/weekly-[date].md`
6. The report includes a ranked recommendation list with explicit effort tags

## Order of operations

**Tracking validator runs FIRST. Always.** If it returns Critical, stop and report. All other agents run in parallel after it clears.

```
[1] Conversion Tracking Validator
        ↓
   ┌────┴───┬──────────┬──────────┬──────────┐
   ↓        ↓          ↓          ↓          ↓
[2] Search [3] Neg KW [4] PMax/  [5] Bid    [6] Ad Copy
    Terms      Hunter     Shopping   Strategy   Analyst
    Analyst               Auditor    Reviewer
        ↓        ↓          ↓          ↓          ↓
        └────────┴──────────┴──────────┴──────────┘
                            ↓
                [7] Budget Pacing Monitor
                            ↓
                [8] Synthesize → Report
```

Budget pacing monitor runs last — it uses the campaign data already pulled by other agents and provides spend projection context for the synthesis.

## Step 1 — Conversion tracking validation

See `playbooks/tracking-check.md` (run by the conversion-tracking-validator agent).

**Exit conditions:**
- ✅ Healthy → proceed
- ⚠️ Warnings → proceed with caveats noted in report
- 🚨 Critical → stop, document, escalate to human

## Step 2 — Search terms review

**Inputs:** `data/[account]/search-terms-30d.csv`

**Process:**
1. Filter search terms with spend ≥ $50 in 30d AND zero conversions
2. Filter search terms with spend ≥ 3x campaign target CPA AND zero conversions
3. Group candidates by intent pattern: informational, competitor, off-product, geo-mismatch, free/cheap modifiers
4. For each candidate, recommend match type:
   - **Exact match negative** for one-off wasteful terms
   - **Phrase match negative** for recurring patterns ("free", "diy", "cheap", "how to make")
   - **Account-level negative list** for terms wasteful across multiple campaigns
   - **Campaign-level negative** for terms wasteful in one campaign but valuable in another (e.g., brand terms in non-brand)
5. Find positive opportunities: search terms with 3+ conversions that aren't current keywords
6. Add to negative keyword list, output recommendations

**Skip these (do not negate without human review):**
- Brand terms appearing in non-brand campaigns → structural issue, see `reference/search.md`
- Seasonal terms — check year-over-year if available
- High-volume informational terms — check assisted conversions before negating
- Terms with <$50 spend AND <30 days of data — too small to act on

**Output format:** See `reference/output-formats.md#search-terms-report`

## Step 3 — PMax / Shopping audit

**Inputs:**
- `data/[account]/pmax-asset-groups-30d.csv`
- `data/[account]/pmax-listing-groups-30d.csv`
- `data/[account]/shopping-products-30d.csv`
- `data/[account]/campaigns-30d.csv`

See `reference/pmax.md` for the full audit procedure. Summary:

**Asset group health:**
- Conversions <5/30d → insufficient learning, flag
- ROAS <50% of target → flag (skip if asset group <6 weeks old)
- Ad strength "Limited" or "Below average" → asset variety problem
- Asset count: <5 images, <5 headlines, <5 descriptions, no video → fix

**Product-level:**
- Top 20% revenue products: are they getting impression share they need?
- Products with ≥$100 spend in 30d, zero conversions → exclusion or move-out candidates
- Products with zero impressions in 30d → likely feed issue
- Margin awareness: if `product-margins.md` exists, factor it in

**Structural:**
- Are PMax campaigns segmented by margin tier or category? (Should be yes for accounts >$10k/mo spend)
- Brand exclusion list applied? (Almost always yes)
- Search themes used and relevant?
- Customer lists / audience signals attached?

**Output format:** See `reference/output-formats.md#pmax-audit`

## Step 4 — Bid strategy review

**Inputs:** `data/[account]/campaigns-30d.csv`, `data/[account]/account-context.md`

**Process for each active campaign:**

1. **Strategy check:** Is current bid strategy appropriate for campaign goal and volume?
   - tROAS needs ~30 conv/30d minimum
   - Brand campaigns usually want Maximize Conversions or Target Impression Share, not tROAS
   - Maximize Conv/Value only appropriate when budget is the constraint, not bidding

2. **Target alignment:**
   - tROAS within ±20% of target? → healthy
   - 30%+ over target → target too conservative, leaving volume on table → recommend loosening
   - 30%+ under target → too aggressive OR tracking issue → investigate before changing
   - Same logic for tCPA

3. **Learning status:**
   - "Learning" → why? (recent change, low volume, new campaign)
   - "Limited" → diagnose (budget, bid, search volume, ad rank)
   - Recently changed (<14 days) → no recommendations, monitor only

4. **Budget pacing:**
   - At/near 2x daily budget consistently → "Limited by budget" → consider raising
   - Underspending → not bid-limited, look elsewhere

**Output format:** See `reference/output-formats.md#bid-strategy-review`

## Step 5 — Synthesize

The orchestrator consolidates the four specialist reports into one. See `playbooks/synthesis-rules.md` for how to handle conflicts and prioritize.

Final report goes to `outputs/[account]/weekly-[date].md`.

## What NOT to do in a weekly run

- Don't restructure campaigns. Flag the need for restructure as a separate engagement.
- Don't change tracking setup. Flag it; humans implement.
- Don't roll out new campaigns. New campaign proposals go to the campaign pipeline (see monthly review playbook).
- Don't change >5 things on any single campaign in one week. Too many simultaneous changes destroys learning.
- Don't change campaigns currently in learning mode unless the learning trigger was your previous change (and 14 days have passed).
