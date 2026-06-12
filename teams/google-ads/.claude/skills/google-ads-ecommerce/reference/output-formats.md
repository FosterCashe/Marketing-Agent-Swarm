# Output Formats Reference

Standardized output templates for all agent reports. Consistency makes reports scannable and comparable across runs.

## Weekly synthesis report

This is the deliverable from a weekly run.

```markdown
# [Account Name] — Weekly Optimization — [YYYY-MM-DD]

## Headline
[1–2 sentences. The most important thing this week.]

## Tracking Status
[Healthy / Warnings / Critical — and what that means for this report]

## Critical Issues (act this week)
| Issue | Estimated $ Impact (30d) | Effort | Recommended Action |
|---|---|---|---|

## Recommendations — Quick Wins (<15 min each)
[Ranked by expected impact]

### [Recommendation 1 title]
- **What:** [specific change]
- **Why:** [data point that triggered it]
- **Expected impact:** [magnitude, with assumptions]
- **Where to do it:** [campaign / ad group / specific UI path]

### [Recommendation 2 title]
...

## Recommendations — Standard (15–60 min each)
[Same format]

## Recommendations — Projects (>1 hour, may need scheduling)
[Same format]

## Watching
[Things not yet actionable but worth tracking. Brief bullets.]

## Cross-Cutting Patterns
[Anything that emerged from multiple specialists pointing the same direction]

## Data Notes
[Missing reports, data quality issues, caveats. Brief.]

## Specialist Reports (full detail)
- [Tracking Validator](./tracking-[date].md)
- [Search Terms Analyst](./search-terms-[date].md)
- [PMax Auditor](./pmax-[date].md)
- [Bid Strategy Reviewer](./bid-strategy-[date].md)
```

## Search terms report

```markdown
# Search Terms Analysis — [Account] — [YYYY-MM-DD]

## Headline
[X negative candidates worth $Y in waste. Z positive opportunities.]

## Total estimated 30d savings if all negatives applied: $[amount]

## Negative Keyword Candidates

| Search Term | Spend (30d) | Clicks | Conv. | Match Type | Scope | Reasoning |
|---|---|---|---|---|---|---|
| ... | $X | N | 0 | Phrase | Campaign-level | Off-product modifier |

## Phrase-Level Patterns
| Pattern | Combined Spend (30d) | Recommendation |
|---|---|---|
| "free *" | $X | Phrase match negative, account list |

## Missed Opportunities (Positive Candidates)

| Search Term | Spend | Conv. | Conv. Value | Recommendation |
|---|---|---|---|---|

## Notes & Caveats
[Seasonal flags, assisted conversion uncertainty, data quality]
```

## PMax audit report

```markdown
# PMax / Shopping Audit — [Account] — [YYYY-MM-DD]

## Headline
[Biggest finding in 1–2 sentences]

## Asset Group Health

| Campaign | Asset Group | Conv/30d | ROAS vs Target | Ad Strength | Status | Issue | Recommendation |
|---|---|---|---|---|---|---|---|

## Product Performance

### Top 20% Performers
| Product | Revenue (30d) | Impr. Share | Status | Notes |
|---|---|---|---|---|

### Wasted Spend
| Product | Spend (30d) | Conv. | Recommendation |
|---|---|---|---|

### Dark Inventory (zero impressions)
[List with likely cause]

## Structural Recommendations
- Campaign segmentation: [findings]
- Brand exclusions: [status]
- Search themes: [status]
- Audience signals: [status]

## Notes & Caveats
```

## Bid strategy review

```markdown
# Bid Strategy Review — [Account] — [YYYY-MM-DD]

## Headline
[Biggest issue or opportunity]

## Campaign Summary

| Campaign | Strategy | Target | 30d Performance vs Target | Learning Status | Budget Pacing | Recommendation |
|---|---|---|---|---|---|---|

## Detailed Findings

### [Campaign Name]
- **Strategy:** [current]
- **Target:** [value]
- **Performance:** [over/under target by %]
- **Issue:** [if any]
- **Recommended action:** [specific] OR "monitor"

## Cross-Campaign Observations
[Patterns across the account]

## Notes & Caveats
```

## Tracking health check

See `playbooks/tracking-check.md` for the full template.

## Daily check log

```markdown
# [Account] — Daily Check Log

## [YYYY-MM-DD]
- **Spend:** [on pace / under / over]
- **Status flags:** [none / list]
- **Conversion volume:** [normal / anomaly]
- **Action needed:** [no / yes — what]
- **Time spent:** [minutes]

## [YYYY-MM-DD]
...
```

Append daily. Don't create a new file each day. Pattern recognition lives in the running log.

## Monthly client report

```markdown
# [Client Name] — [Month YYYY] Performance Report

## Headline Performance

| Metric | This Month | Last Month | YoY | vs Target |
|---|---|---|---|---|
| Spend | | | | |
| Conversions | | | | |
| ROAS | | | | |
| AOV | | | | |
| New Customer % | | | | |

## What We Did
- [Major changes / tests / launches in chronological order]

## What Worked
- [Wins with attribution to specific changes — keep specific, avoid vague]

## What Didn't Work
- [Honest accounting of misses, with hypothesis on why]

## Next Month Priorities
1. [Specific, measurable]
2. [Specific, measurable]
3. [Specific, measurable]

## Open Questions for [Client]
- [Decisions or input needed from client]
```

The agent drafts this. Human reviews and adds:
- Strategic framing
- Client-relationship context
- Confidence calibration on what we attribute to ourselves vs market
- Anything sensitive that shouldn't be in a written file

## New account audit

```markdown
# [Account Name] — New Account Audit — [YYYY-MM-DD]

## Executive Summary
- **Account state:** [Healthy / Needs Work / Critical Issues]
- **3 biggest opportunities**
- **3 biggest risks**
- **Recommended path forward (1 paragraph)**

## First-Run Setup
[Checklist of items completed: auto-apply off, settings verified, etc.]

## Current State Assessment

### Account Health Snapshot
[Table of metrics vs healthy benchmarks]

### Tracking
[Status, issues found, recommendations]

### Campaign Architecture
[Three-tier check: Brand / Non-Brand / Catch-All. What exists, what's missing, what's misconfigured.]

### PMax / Shopping
[Detailed assessment — see PMax audit format]

### Search
[Search campaign assessment]

### Creative
[Ad strength, RSA setup, asset variety]

### Audience & Targeting
[What's attached, what's missing]

## Quick Wins (Week 1)
[Ranked list]

## 30-Day Plan
[Goals + specific work]

## 60-Day Plan
[Goals + specific work]

## 90-Day Plan
[Goals + specific work]

## Open Questions for Client
[Things you need from them to do the work]
```

## File naming convention

Standard naming for output files:

```
outputs/[account-slug]/
├── audit-2026-04-30.md
├── weekly-2026-04-29.md
├── monthly-2026-04.md
├── tracking-2026-04-29.md
├── search-terms-2026-04-29.md
├── pmax-2026-04-29.md
├── bid-strategy-2026-04-29.md
├── daily-checks.md             # appended log
└── campaign-pipeline.md         # ongoing list of new campaign opportunities
```

`account-slug` is lowercase, hyphens for spaces (e.g., `acme-coffee`). Consistent across all files for that account.
