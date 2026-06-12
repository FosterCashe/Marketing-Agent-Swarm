# Synthesis Rules

How the orchestrator combines specialist outputs into one coherent report.

## Order of priority

When recommendations conflict, the more conservative one wins. When they reinforce each other, the pattern is the headline.

## Conflict resolution

### Tracking issues vs optimization recommendations
**Tracking always wins.** If conversion-tracking-validator returns Critical, all other recommendations are paused with a note: "Pending tracking fix." The optimization specialists may have run and produced reports, but their recommendations are deferred.

### Aggressive vs conservative bid recommendations
If bid-strategy-reviewer recommends loosening tROAS but pmax-auditor flags asset groups still in learning, default to no change. Document both perspectives in the synthesized report.

### Negative keywords vs structural fixes
If search-terms-analyst flags brand terms in non-brand campaigns, do not add them as negatives — flag the campaign segmentation issue instead. Negative keywords are a symptom; the structure is the disease.

### New opportunities vs current optimization
If a specialist surfaces a "should we test X" idea inside a weekly run, document it in the "Watching" section, not "Recommendations." Weekly runs are for optimizing what exists, not launching what doesn't.

## Cross-specialist patterns to surface

The orchestrator's unique value is connecting findings across specialists. Surface patterns like:

- **Wasted spend correlates with low margin:** search-terms-analyst flags wasteful "free" terms AND pmax-auditor flags low-margin product getting volume → there's a strategic intent mismatch worth discussing
- **Tracking warnings explain bid strategy misses:** tracking validator shows 18% backend reconciliation gap AND bid-strategy-reviewer shows campaigns missing tROAS by 20% → the "miss" is partially a tracking artifact
- **Asset variety problems show up in multiple places:** pmax-auditor flags "Limited" ad strength AND search-terms-analyst notices PMax getting odd search themes → asset feed needs work
- **Budget pacing connects to product mix:** bid-strategy-reviewer shows campaigns budget-limited AND pmax-auditor shows top performers losing impression share → not a bid problem, a budget problem

When you see a pattern, lead the report with it. Cross-functional insights are more valuable than five disconnected findings.

## Effort calibration

Tag every recommendation as one of:
- **Quick Win** (<15 min execution): negative keywords, pause obvious losers, deploy missing extensions
- **Standard** (15–60 min): bid target adjustments, ad copy tests, asset group asset additions, budget reallocations
- **Project** (>1 hour): campaign restructures, new campaign builds, audience strategy overhaul, tracking implementation

This helps the human prioritize: knock out all Quick Wins same-day, schedule Standards for the week, plan Projects for the month.

## Ranking recommendations

Within each effort tier, rank by expected $ impact per hour of effort. A Quick Win that saves $300/month beats a Quick Win that saves $50/month.

Where impact is hard to estimate, default to:
1. Things that stop money loss > things that increase money gain (loss aversion is rational here)
2. Things that improve data quality > things that optimize against existing data (compounding)
3. Things that reduce risk > things that improve performance

## What to leave OUT of the synthesized report

- Specialist reasoning that's redundant across specialists (consolidate)
- "No action needed" findings (move to a brief Healthy section)
- Speculation without data (move to Watching)
- Anything outside the scope the user requested (note for next time)

## Final format

See `reference/output-formats.md#weekly-synthesis-report`.

The synthesized report is what the human actually reads. Specialist reports are evidence — they live in the outputs folder but aren't the deliverable. The deliverable is the synthesis.
