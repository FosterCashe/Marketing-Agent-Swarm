# SOP Rewrite — What Changed

This is a transparent summary of how the original `Google_Ads_SOP.pdf` was restructured. Use it to validate that no important content was lost and to understand where each original section now lives.

## Structural changes

### From: one document mixed by topic
### To: three layers separated by purpose

| Original SOP section | New location |
|---|---|
| "Expectations" + daily check guidance | `playbooks/daily-check.md` |
| "Identifying Wasteful Search Terms" | `reference/search.md` (procedure) + `playbooks/weekly-optimization.md` (cadence) |
| "1x1x1 Golden Ratio" | `SKILL.md` (core principle) |
| "Testing Ad Copy" / Ad Testing | `reference/creative-testing.md` |
| "Master Task List for Campaign Upkeep" | Split across `playbooks/daily-check.md`, `playbooks/weekly-optimization.md`, `playbooks/monthly-review.md` |
| "Campaign Creation" + diagram | `SKILL.md` (three-tier architecture section) |
| "Search Campaigns" (Brand/Non-Brand/Dynamic) | `SKILL.md` (campaign tiers explained) |
| "Paid Search Ecom Strategy" + priority table | `SKILL.md` (three-tier architecture, with expanded explanation) |
| "Google Shopping Analysis" / Audits | `reference/shopping.md` + `reference/pmax.md` (PMax additions) |
| "Search Query Level Bidding" / multi-campaign Shopping | `reference/shopping.md` |
| "Google Ads Audit Checklist" | `playbooks/new-account-audit.md` |
| "Account Settings" / Auto-Apply warning | `reference/account-settings.md` |
| "Conversions" / tracking checklist | `playbooks/tracking-check.md` + `reference/tracking.md` |
| "Search Campaign Audit" checklist | `playbooks/new-account-audit.md` |
| "Search Results Page Observations" | `playbooks/new-account-audit.md` |

## Content additions (new material not in original SOP)

### PMax (the biggest gap in the original)
The original SOP mentioned PMax in passing. PMax is now where most ecommerce ad budget lives, so this got a full reference: `reference/pmax.md`. New content includes:
- What humans actually control in PMax
- Asset group health checks with explicit thresholds
- Product-level performance audit procedure
- Audience signals guidance
- Search themes guidance
- Brand exclusion list requirements
- Campaign segmentation strategy (by margin tier vs category)
- Common PMax failure modes

### Thresholds reference
The original had thresholds scattered (e.g., "200-300 clicks to kill an ad") and some were ambiguous about scale. `reference/thresholds.md` consolidates all numerical decisions in one place, with account-size-tiered scaling. New thresholds added:
- Tier-scaled spend thresholds for negative keyword candidates ($25 / $50 / $200 / $500)
- Tier-scaled product-spend thresholds for PMax exclusions
- Specific definitions for bid strategy "healthy/warning/critical"
- Cooldown periods after changes
- Account-level health benchmarks (Brand IS, IS-lost-to-rank, etc.)

### Definition of done for every recurring task
The original was unclear when a weekly task was "done." Each playbook now has explicit exit conditions.

### Margin-aware optimization principle
The original implicitly assumed ROAS is the right efficiency metric. Added explicit margin awareness as a core principle, with hooks for client-specific `product-margins.md`.

### Cross-specialist conflict resolution
The original didn't address what to do when, e.g., bid recommendations conflict with PMax learning state. `playbooks/synthesis-rules.md` is new.

### Hard "do not do" list
The original implied rules. Now they're explicit:
- No tROAS for <30 conv/30d
- No changes inside 14-day learning windows
- No killing PMax asset groups <6 weeks old
- No negating brand terms without checking campaign segmentation
- etc.

## Content corrections

### Cadence consistency
The original had contradictions ("daily" vs "daily/weekly" for search terms, the author's own admission of inconsistent budget cadence). Now: each task has a single cadence and each playbook has a clear scope.

### Empty headers filled in
The original had section headers with no content (Audience Manager, Relevance Targeting, Account Strategy Evaluation). These are now either populated (Audience Manager → covered in `reference/pmax.md` audience signals + `playbooks/monthly-review.md` audience layer) or removed.

### Stray references cleaned up
- The "8.3k budget monthly" floating line was removed (client-specific)
- External links to CXL/blog posts were removed (links rot; concepts incorporated where relevant)

### Scaled thresholds replaced fixed ones
- "Kill new ad after 200-300 clicks" became "lesser of 300 clicks OR 3x target CPA in spend OR 14 days with <0.5% CTR"
- Fixed $50 negative threshold became tier-scaled

## Content preserved

These were strong in the original and kept (sometimes lightly edited):

- **1x1x1 Golden Ratio** — preserved as a core principle
- **Three-tier campaign architecture** with the priority/CPC/negatives table — preserved and expanded with the Nike example
- **Auto-Apply Recommendations warning** with the three places to check — preserved and emphasized as a first-run setup item
- **Brand CPA target ~20% of account target** — preserved
- **Multi-campaign Shopping with priority/negatives strategy** — preserved with full explanation
- **CPC ceiling and product feed levers (price, title)** — preserved
- **Repeat rate <1.10** as tracking health threshold — preserved
- **Full ecom funnel tracking** (page view → view content → ATC → checkout → purchase) — preserved
- **Search results page observation checks** — preserved in audit playbook

## What's intentionally NOT in the rewrite

- Specific UI screenshots from the PDF (these go stale fast as Google Ads UI changes)
- External links (link rot risk)
- The author's reflective notes ("I should actually get better about my cadence with this") — replaced with a single defined cadence
- Smart Shopping migration detail (Smart Shopping has been replaced by PMax for several years; mentioning it as a current option would be misleading)

## How to validate

To check the rewrite captured your SOP:
1. Open `Google_Ads_SOP.pdf` and `SKILL.md` side-by-side
2. For each section in the PDF, check the table above for where it now lives
3. Read the new file and confirm the substance matches
4. Note anything that feels wrong or missing — that's the highest-priority edit

Things you should expect to add or change as you read through:
- Your specific account-size definitions may differ from my defaults
- Your specific thresholds may differ from my defaults
- Your specific kill-metrics for tests may differ
- Your client mix may need different campaign architecture defaults
- You probably have additional tribal knowledge that didn't make it into the original PDF and should now
