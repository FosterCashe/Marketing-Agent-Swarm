# Tracking Validation Playbook

**Time budget:** 5–15 minutes
**Cadence:** First step in every weekly run; full version monthly; deep version on new accounts
**Goal:** Confirm conversion data is trustworthy before any optimization is performed

## Definition of done

Done when:
1. Every check below has a Pass / Warning / Critical status
2. The agent's recommendation to the orchestrator is explicit: PROCEED / PROCEED WITH CAVEATS / PAUSE
3. Any Critical issues have a documented fix recommendation

## The checklist

For each item: ✅ Pass / ⚠️ Warning / 🚨 Critical

### 1. Conversion action status
- Every conversion action shows "Recording conversions"
- No conversion actions in "Inactive" or "No recent conversions" status
- No conversion actions that should fire daily but haven't fired in 7+ days

### 2. Duplicate / overlapping actions
- Exactly ONE conversion action per checkout flow marked "Primary"
- No legacy conversion actions still active (e.g., "Purchase (old)" + "Purchase" both firing)
- Multiple Primary purchase actions = 🚨 Critical

### 3. Primary vs Secondary configuration
- Purchase = Primary
- Add to cart, view content, sign up = Secondary (observation only)
- Any non-purchase event marked Primary in ecom = 🚨 Critical
- Primary purchase has "Don't include in Conversions" set = 🚨 Critical

### 4. Repeat rate
- Healthy: <1.10
- Warning: 1.10–1.30
- Critical: >1.30 (suggests duplicate firing)

### 5. Value tracking
- Revenue is variable, not fixed at $1
- Currency matches account currency
- Static value of $1, $0, or any fixed number on a Purchase action = 🚨 Critical for ecom

### 6. Attribution model
- Data-driven attribution where eligible (account has sufficient volume)
- If set to last-click, document reason in account-context
- Recently changed (<30 days) = ⚠️ Warning, recent reports affected

### 7. Enhanced conversions
- Enabled for all primary conversion actions
- No errors flagged in setup
- Disabled in ecom = ⚠️ Warning (cross-device attribution suffers)

### 8. Full-funnel tracking (ecom)
Should have all of these, in order:
- Page view
- View content (product page)
- Add to cart
- Initiate checkout
- Purchase
- Email signup / lead

Missing any of view content / add to cart / initiate checkout = ⚠️ Warning (no funnel diagnosis possible)

### 9. Backend revenue reconciliation
Compare last-30-day Google Ads reported conversion value vs Shopify/backend revenue (last-click attribution model for fairest comparison):
- Within 10%: ✅ Healthy
- 10–25% gap: ⚠️ Likely attribution differences but worth investigating
- >25% gap: 🚨 Critical, something is broken

If backend data not provided, note this and request it. Don't skip the check silently.

### 10. Existing customers list
- Audience list of past customers uploaded
- Used as new customer acquisition signal in PMax / Smart Shopping
- Last refresh within 30 days

### 11. Recent changes context
Check `account-context.md` for:
- Recent site replatforms (Shopify migrations, theme changes)
- Recent checkout changes
- Recent GTM container updates
- Recent tag manager / pixel updates

After any of the above, apply extra scrutiny — tracking often breaks silently.

### 12. UTM / tracking template
- Account-level tracking template appended (if client uses one)
- Auto-tagging is ON
- ValueTrack parameters where used

## Output format

```markdown
# Conversion Tracking Health Check — [Account] — [Date]

## Overall Status: [✅ Healthy / ⚠️ Warnings / 🚨 Critical]

## Recommendation to Orchestrator
[ONE of:
 - "PROCEED — tracking is healthy"
 - "PROCEED WITH CAVEATS — warnings exist but optimization can continue: [list]"
 - "PAUSE — Critical issues require fix before optimization: [list]"]

## Critical Issues
| Issue | Impact | Fix |
|---|---|---|

## Warnings
| Issue | Impact | Fix |
|---|---|---|

## Checklist Results
| Check | Status | Notes |
|---|---|---|
| Conversion action status | | |
| Duplicates | | |
| Primary/Secondary config | | |
| Repeat rate | | |
| Value tracking | | |
| Attribution model | | |
| Enhanced conversions | | |
| Full-funnel tracking | | |
| Backend reconciliation | | |
| Existing customers list | | |
| Recent changes | | |
| UTM / tracking template | | |
```

## Hard rules

- **Be paranoid, not polite.** Loud 🚨 on real issues. Optimizing on broken data wastes client money worse than doing nothing.
- **Don't fix anything yourself.** Diagnose only. Humans implement fixes.
- **Don't skip checks because data is missing.** Report the missing data as its own finding.
- **The final recommendation line is binding** — if it says PAUSE, downstream specialists do not run.
