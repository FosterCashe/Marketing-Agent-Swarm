# Daily Check Playbook

**Time budget:** 5 minutes per account
**Cadence:** Once daily, ideally morning
**Goal:** Catch fires before they become disasters. Do not optimize.

## Definition of done

Done when all six items below have been checked across all active accounts and any anomalies have been logged in the daily check file.

## The checklist

### 1. Spend pacing (60 seconds)
- Did any campaign spend >150% of daily budget yesterday? → Flag
- Did any campaign spend <50% of daily budget yesterday? → Flag
- Is monthly pacing on track (within ±10% of expected)? → Flag if not

### 2. Campaign status (30 seconds)
- Any campaign showing "Limited" or "Eligible (Limited)"? → Note reason
- Any campaign that should be running but is paused? → Critical flag
- Any campaign showing disapprovals? → Flag for fix

### 3. Conversion volume sanity check (60 seconds)
- Did conversion volume drop >30% vs 7-day average? → Critical flag (likely tracking issue)
- Did any major conversion action stop firing in last 24 hours? → Critical flag
- Sudden zero-conversion days on previously-converting campaigns? → Critical flag

### 4. Errors and warnings (60 seconds)
- Open the Recommendations tab — anything Google flagged as Critical? → Note
- Any disapproved ads or assets? → Flag for fix
- Any feed errors in Merchant Center? → Flag

### 5. Big swings (60 seconds)
- CPC up >25% day over day? → Flag for investigation
- CTR down >25% day over day? → Flag for investigation
- New campaign launches yesterday? → Confirm they're running

### 6. Log it (30 seconds)
Append to `outputs/[account]/daily-checks.md`:
```
## [Date]
- Spend: [on/off pace]
- Issues found: [bullet list or "none"]
- Action needed: [yes/no, what]
```

## What this is NOT

- Not the time to optimize
- Not the time to add negatives
- Not the time to change budgets unless it's a fire
- Not the time to refactor anything

If something needs more than a 2-minute fix, flag it for the weekly run.

## Red lines that require immediate human action

- Conversion tracking stopped firing entirely
- A campaign is hemorrhaging spend (>3x daily budget)
- Critical product feed disapproval affecting top sellers
- Account-level disapproval or suspension warnings
- Auto-apply recommendations turned itself back on (yes, this happens)

For these, stop and notify the account lead immediately. Do not wait for the weekly cycle.
