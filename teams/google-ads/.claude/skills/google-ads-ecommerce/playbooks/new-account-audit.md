# New Account Audit Playbook

**Time budget:** 4–8 hours
**Cadence:** Once per new account at onboarding; revisit at 90 days
**Goal:** Comprehensive baseline assessment, identify quick wins, identify structural issues, document client context

## Definition of done

Done when:
1. First-run setup checklist is complete (see below)
2. All four optimization specialists have completed deep audits (not the weekly version — the audit version, with extended data ranges)
3. Structural assessment is complete with explicit recommendations on what to keep, fix, or rebuild
4. Client context file is populated (`data/[account]/account-context.md`)
5. Quick wins are listed and prioritized
6. A 30-60-90 day plan is drafted

## Phase 1 — First-run setup (do this immediately)

These are one-time-per-account hygiene checks. Critical to do before any optimization.

### 1.1 Auto-Apply Recommendations — TURN OFF

**This is the most important first-run task.** Google has multiple settings that let it auto-apply changes. If left on, Google can change anything in the account.

Steps:
1. Account Settings → Ad suggestions → set to "Don't automatically apply"
2. Visit the **hidden** Auto Apply Recommendations Control Center: ensure status shows "NOT ACTIVATED" for this account
3. Go to Recommendations tab → Auto-apply settings → confirm everything is off

The categories Google can auto-apply (all should be OFF unless explicitly chosen):
- Bids: Enhanced CPC, Target CPA, Target ROAS, Maximize Conversions, Target Impression Share, Maximize Clicks
- Ads & extensions: Optimized ad rotation, Search Partners, Dynamic Search Ads, Responsive Search Ads
- Keywords & targeting: Add new keywords, broad match versions, optimized targeting, audience reporting, remove redundant/non-serving/conflicting

Document the state of these settings in `account-context.md` so you can detect drift later.

### 1.2 Account settings audit

- Time zone: correct?
- Currency: correct?
- Auto-tagging: ON
- Tracking template / UTM template: matches client's analytics setup?
- Data protection contacts: filled in
- Call reporting / call recording: per client preference

### 1.3 Conversion tracking deep validation

Run the tracking validator with extended scope:
- Every conversion action documented
- Repeat rate <1.10 on every action
- Only one conversion marked "Primary" / "Include in Conversions" per checkout
- Data-driven attribution where eligible
- Enhanced conversions enabled
- Full ecom funnel tracked: page view → view content → add to cart → initiate checkout → purchase → email signup
- Existing customers list uploaded (Conversions → Settings → Existing customers)
- Google Ads ↔ Shopify/backend revenue reconciles within 10%

### 1.4 Document the as-is state

Write `account-context.md` with:
- Client business overview
- Product catalog summary (top categories, margin tiers, AOV)
- Seasonality patterns (if known)
- Brand guidelines and restrictions (don't bid on competitor names? specific creative restrictions?)
- Historical performance baseline (last 12 months: spend, conversions, ROAS by month)
- Known issues inherited from previous management
- Client goals and KPIs

This file becomes the agent's context for every future run.

## Phase 2 — Deep specialist audits

Each specialist runs an extended version of its weekly playbook with:
- 90-day data window (vs 30-day)
- Lower thresholds (catch more issues)
- Structural assessment included
- Historical context (compare current state vs 6/12 months ago if data allows)

### Audit checklists

**Conversion tracking** (deep — see `reference/tracking.md`)
- Tracking configuration verified
- Account using Google Ads conversions tag
- Only 1 conversion marked "yes" in "Included in Conversions"
- Repeat rate <1.10
- Data-driven attribution if eligible
- Only one conversion reporting value for "All Conversions"
- Backend revenue reconciliation

**Creative** (deep)
- 2–3 ads per ad group across the account
- Only Responsive Search Ads (no expanded text ads remaining)
- Responsive Display Ads in display campaigns
- YouTube videos: longer than 30s, hook in first 5–15s
- Ad strength distribution: how many "Excellent" / "Good" / "Average" / "Poor"?

**Account-wide structural**
- Daily budget allocation matches strategic priorities
- Extensions deployed at account or campaign level: sitelinks, structured snippets, callouts, promotions, prices
- Brand vs non-brand reporting separation is clean
- Smart bidding deployed where appropriate (Target CPA, Target ROAS, Maximize Conversions)
- Budget mix vs benchmark (Brand <10%, Shopping >50%, Non-brand 20%, Dynamic 10%, Display 5%, YouTube 5%)
- Dynamic search campaigns active
- PMax campaigns active and segmented appropriately
- Smart Shopping migrated to PMax (this should be done by now, but check)
- Discovery / Demand Gen deployed if appropriate
- Search terms reports clean of brand terms in non-brand and dynamic campaigns
- Brand search impression share 85%+
- Negative keyword lists at account, campaign, ad group level
- Audiences attached for observation: previous converters, remarketing, customer lists
- RLSA campaigns or audience layering on search

**Search results page observations**
For top 10 keywords (manually search incognito):
- Product ratings showing on PLAs
- Product titles optimized for search query
- Brand owns PLA for brand search
- Search ads above competitors on brand search
- Brand ads compelling, contain offer
- Triggering 1st page for high-volume non-brand
- Triggering PLA for high-volume non-brand
- Competitive presence on competitor brand searches (where appropriate)

## Phase 3 — Synthesis and 30-60-90 plan

The orchestrator combines all findings into:

### Executive summary (1 page)
- Account state: Healthy / Needs Work / Critical Issues
- 3 biggest opportunities
- 3 biggest risks
- Recommended path forward

### Quick wins (Week 1)
Things that take <2 hours and recoup their effort within 30 days:
- Auto-apply turned off
- Critical tracking fixes
- Top 10 negative keyword adds
- Obvious creative variants paused
- Extensions deployed where missing

### 30-day plan
Deeper optimization within existing structure:
- Bid strategy alignment
- PMax asset group rebuilds where needed
- Negative keyword list buildout
- Audience signal additions
- Creative test cadence established

### 60-day plan
Structural improvements requiring scope:
- Campaign segmentation if needed
- New campaign builds for uncovered intent
- Tracking improvements (server-side, enhanced conversions, etc.)
- Feed optimization (if client owns the feed)

### 90-day plan
Strategic shifts:
- Channel mix rebalancing
- New channel testing (Discovery, YouTube, Demand Gen)
- Restructure if foundation is fundamentally broken

## Output

A single audit document at `outputs/[account]/audit-[YYYY-MM-DD].md` plus the populated `account-context.md` in the data folder.
