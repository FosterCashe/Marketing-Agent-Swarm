# Creative Testing Reference

How we run ad copy tests, evaluate winners, and maintain creative freshness.

## The principle: differentiated tests, not duplicates

Each ad group should have 2–3 active responsive search ads. Each ad has ONE specific differentiated focus. Two ads with the same headlines in different orders are not a test — they're a duplicate.

## Differentiation dimensions

When writing a new variant, change ONE primary dimension:

| Dimension | Variant A | Variant B |
|---|---|---|
| Value prop emphasis | Price-led: "Save 30% Today" | Quality-led: "Premium Materials, Crafted to Last" |
| Audience framing | Beginner: "First Time Trying Skincare?" | Expert: "For Serious Skincare Enthusiasts" |
| Offer angle | Free shipping: "Free Shipping on All Orders" | % Off: "20% Off This Week" |
| Proof type | Reviews: "4.8★ from 12,000+ Customers" | Awards: "As Seen in Vogue, Voted #1" |
| Urgency | Time-bound: "Sale Ends Sunday" | Scarcity: "Only 24 Left in Stock" |
| Risk reduction | Guarantee: "60-Day Money-Back Guarantee" | Trial: "Try Free for 30 Days" |

Test ONE dimension at a time. Two ads that differ across multiple dimensions tell you nothing about which change drove the result.

## Test cadence

### Per ad group, weekly
1. Pull last 7-day performance for both ads
2. Check if one has a clear winner: significantly higher CTR + CVR
3. If yes: pause loser, duplicate winner, write new variant on a new dimension
4. If no clear winner after 200+ clicks each: ads too similar, write a more differentiated variant

### Sample size before declaring a winner
- Minimum 100 clicks per ad
- Ideal: 200+ clicks per ad
- For high-CPC accounts, may need to wait 14 days for sufficient signal

### What "clear winner" means
- CTR delta of 20%+ AND CVR delta of 15%+
- OR CTR delta of 30%+ if CVR is roughly equal
- Below these thresholds: more data needed

## RSA composition

Each Responsive Search Ad supports:
- 15 headlines (max), each 30 chars
- 4 descriptions (max), each 90 chars

Recommended composition:
- 12–15 headlines
- 4 descriptions
- Mix of asset types within: brand mentions, value props, offers, calls to action, social proof, audience callouts

### Asset mix template (15 headlines)
1. Brand + product (1)
2. Primary value prop (2 variations)
3. Offer/discount (2 variations)
4. Social proof / reviews (2)
5. Specific feature / benefit (3)
6. Audience callout (2)
7. Call to action (2)
8. Urgency / freshness (1)

This gives Google enough variety to test combinations effectively.

### Pinning rules
- Pin sparingly. Pinning lowers ad strength.
- When pinning is necessary (legal text, brand requirement), pin 2–3 headlines to the same position so Google can still test.
- Never pin all positions — that defeats the purpose of RSAs.

## Asset (component) optimization within RSAs

Inside each RSA, individual assets get rated:
- **Best:** keep, expand into other RSAs in the account
- **Good:** keep
- **Low:** rewrite or replace
- **Pending:** still gathering data, leave for now

### Refresh cadence
- Review asset performance every 2 weeks
- Replace any "Low" rated assets every 4 weeks
- If 3+ assets in an RSA are "Low," the entire RSA is degrading — write a fresh variant rather than patching

## Ad strength

Ad strength signal levels and what they mean:

| Level | Means | Action |
|---|---|---|
| Excellent | Diverse asset mix, no pinning, full asset count | Maintain |
| Good | Solid mix, minor opportunities | Add 1–2 more assets |
| Average | Asset gaps, low diversity, or pinning issues | Add assets, reduce pinning |
| Limited / Poor | Major asset gaps | Rebuild — too thin to optimize |

Ad strength is an input to ad rank. "Average" or below has a real efficiency cost.

## When NOT to test creative

- Campaign in learning (let bid strategy stabilize first)
- Account has tracking issues being investigated
- Inside 14 days of any major campaign change
- Holiday / promotional period where messaging is non-standard (test in normal periods instead)
- Account so small that getting 200 clicks per ad takes >30 days (test less frequently, run longer cycles)

## Documenting tests

For each ad group with active testing, maintain a test log:

```markdown
## [Ad Group Name] — Test Log

### Test [N] — [start date]
- **Hypothesis:** [what we're testing]
- **Variant A:** [primary differentiator]
- **Variant B:** [primary differentiator]
- **Result after [days/clicks]:** [winner, by what margin]
- **Decision:** [paused loser, duplicated winner, wrote next variant on dimension X]
- **Next test:** [what dimension comes next]
```

Test logs live in `outputs/[account]/creative-tests/[campaign-or-adgroup].md`. Append over time. The pattern of what works for THIS client is more valuable than any individual test result.

## YouTube creative (when applicable)

For YouTube/video campaigns:
- Length: longer than 30 seconds (give algorithms time to optimize against view-through)
- Hook: in the first 5–15 seconds (decide attention before the skip button)
- Brand: visible in first 5 seconds for skipped views
- CTA: explicit at end + on-screen overlay throughout
- Multiple aspect ratios for full network coverage (16:9, 9:16, 1:1)

## Display creative (when applicable)

For Responsive Display Ads:
- 5+ images (1.91:1 landscape, 1:1 square, logo)
- 5 short headlines (30 char), 1 long headline (90 char)
- 5 descriptions (90 char)
- Test images more aggressively than copy — image differentiation drives most performance variance in display
