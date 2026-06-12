# Account Settings Reference

Critical account-level settings that affect every campaign. Most of these are first-run setup; some need monthly verification because Google reverts them.

## #1 — Auto-Apply Recommendations (TURN OFF)

**This is the single most important account setting.**

If left at default, Google can automatically change anything in your account: bidding strategies, keywords, ad copy, audiences, targeting. Clients who say "Google keeps doing weird things" usually have this turned on.

### Three places to check (yes, three)

**Place 1 — Account Settings → Ad suggestions**
- Set to: "Don't automatically apply ad suggestions"
- NEVER set to "14 days" or "Apply automatically" — this gives Google authorization to change your ad copy without notice

**Place 2 — Recommendations tab → Auto-apply settings**
At the campaign and account level:
- Bids: ALL OFF
  - Enhanced CPC, Maximize Conversions, Target CPA, Target ROAS, Target Impression Share, Maximize Clicks
- Ads & extensions: ALL OFF
  - Optimized ad rotation, Search Partners expansion, Dynamic Search Ads, Responsive Search Ads
- Keywords & targeting: ALL OFF
  - Add new keywords, broad match versions, optimized targeting, audience reporting, remove redundant/non-serving/conflicting keywords

**Place 3 — Auto-Apply Recommendations Control Center (HIDDEN URL)**
- Direct URL: search "Auto Apply Recommendations Control Center" in Google Ads help
- This is a separate hidden interface that overrides per-account settings
- Status must show "NOT ACTIVATED" for every account
- If you don't disable here too, Google still has control even after disabling at the account level

### Why this matters
Google's recommendations are designed to increase Google's revenue, not yours. They're often net-negative for ROAS. Auto-apply means changes happen without your review or your client's. We make recommendations; humans implement after review. Always.

### Drift detection
Add a monthly check: confirm auto-apply is still off. Google has been known to "re-prompt" enrollment in ways that flip the setting on if a user clicks through carelessly.

## Time zone

- Set to client's primary business time zone
- Cannot be changed after creation without contacting Google support
- Wrong time zone breaks dayparting, daily budget pacing, and reporting comparisons

## Currency

- Cannot be changed after creation
- If wrong, you have to create a new account
- Verify on every audit

## Auto-tagging

- Should be ON
- Auto-appends gclid parameter for accurate attribution in GA4 / analytics
- If off, you're probably losing attribution data

## Tracking template (URL parameters)

Account-level tracking template appends UTMs/parameters to every click URL across the account.

Standard template:
```
{lpurl}?utm_source=google&utm_medium=cpc&utm_campaign={campaignid}&utm_term={keyword}&utm_content={creative}&gclid={gclid}
```

Adjust to match the client's analytics setup. If the client uses a custom UTM convention, mirror it here.

## Call reporting

- ON if client takes phone orders
- Records calls (configure retention per client preference)
- Tracks call conversions
- OFF if no phone sales

## Existing customers list

- Conversions → Settings → Existing customers
- Upload past customer list
- Used to optimize PMax / Smart Shopping for new customer acquisition
- Refresh weekly or monthly

## Data protection contacts

- Fill in for compliance / GDPR readiness
- Especially relevant for accounts with EU traffic

## Excluded content

- Review excluded content types and labels
- Decide per client whether to exclude:
  - Inventory types: Limited / Standard / Expanded
  - Sensitive content categories
  - Specific topic exclusions

## Lead form ads terms

- Accept if client will use lead form extensions

## Sharing & access

Monthly: review who has access to the account.
- Remove ex-employees
- Verify Google support access (if any) is intentional
- Audit MCC linkages

## Version-controlled settings

For each account, document the as-is state of these settings in `data/[account]/account-context.md`:

```markdown
## Account Settings Snapshot — [Date]
- Time zone: [verified]
- Currency: [verified]
- Auto-apply ad suggestions: OFF (verified [date])
- Auto-apply recommendations (account level): OFF (verified [date])
- Auto-apply recommendations (control center): NOT ACTIVATED (verified [date])
- Auto-tagging: ON
- Tracking template: [paste current value]
- Call reporting: [ON/OFF]
- Existing customers list: [list name, size, last refresh date]
```

Re-verify monthly. Diff against last month. Any change that wasn't a deliberate decision is suspicious.
