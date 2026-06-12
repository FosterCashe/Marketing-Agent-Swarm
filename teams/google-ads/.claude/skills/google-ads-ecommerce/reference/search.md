# Search Campaign Reference

Detailed guidance for Search campaign management. Loads in addition to SKILL.md when working on search-specific tasks.

## The wasteful search term hunt — detailed procedure

This is the highest-frequency optimization task. Procedure:

### Step 1 — Find broad match keywords with high spend, low conversion
1. Go to non-brand search campaign
2. Click Keywords
3. Filter: Match Type = Broad
4. Sort by spend descending
5. Look for keywords with high impressions/clicks but low/no conversions

### Step 2 — Drill into search terms
1. Check the box for the wasteful keyword(s)
2. Click "Search Terms" in the action bar
3. Now you see the actual user queries that triggered the keyword

### Step 3 — Categorize
For each wasteful query, classify:
- **Off-product:** wrong product category entirely → exact match negative
- **Wrong intent modifier:** "free", "diy", "how to make", "review of" → phrase match negative on the modifier
- **Wrong demographic/age:** "kids", "men's" when you sell women's, etc. → phrase match negative
- **Geo mismatch:** searches with locations you don't serve → fix targeting, not negative keywords
- **Competitor:** competitor brand names → negative (or move to a competitor campaign with explicit strategy)
- **Brand leak:** your brand showing in non-brand campaign → structural issue, see below

### Step 4 — Add as negative
- Select the wasteful queries
- Click "Add as negative keyword"
- Choose the right scope:
  - **Ad group level:** rare, only when the term is fine in another ad group
  - **Campaign level:** standard for campaign-specific waste
  - **Account-level negative list:** for waste that applies across all non-brand campaigns

### Step 5 — Find positive opportunities
Same search terms view — sort by conversions descending. Look for queries with 3+ conversions that aren't already keywords. These are candidates to add as exact match keywords (with their own ad group and ad copy if intent is distinct).

## The brand-leak problem (don't just negate)

When brand terms appear in non-brand campaigns, the right fix depends on cause:

**Cause: weak brand campaign**
- Brand campaign isn't bidding aggressively enough → brand traffic falls through to non-brand
- Fix: increase brand campaign budget, raise impression share target, raise bids
- Do NOT add brand as negative until brand campaign captures the traffic

**Cause: missing brand negatives**
- Brand campaign exists and is healthy, but non-brand isn't excluding brand
- Fix: add brand terms (and variants) as negatives to non-brand campaign

**Cause: missing campaign segmentation**
- No brand campaign exists at all
- Fix: build brand campaign first, THEN add negatives to non-brand

The default mistake: just adding brand as negative without checking which cause applies. If there's no brand campaign capturing the traffic, you're now blocking high-intent buyers entirely.

## Match types — when to use which

### Exact match
- Use for: known high-intent terms with proven conversion
- Use case: scaling proven winners with controlled spend
- Watch out: still includes close variants (Google's "exact" is fuzzy)

### Phrase match
- Use for: tightly-related search variations of a known winner
- Use case: capturing variations without going broad
- Watch out: less control than it used to have, treat closer to broad

### Broad match
- Use for: discovery, finding new search terms
- Use case: paired with smart bidding (tROAS/tCPA) to let the algorithm explore
- Watch out: requires aggressive negative keyword maintenance — broad match without active negatives wastes money

### The default modern setup
- 1 broad match keyword per ad group with tROAS or tCPA bid strategy + active negative keyword maintenance
- Layered with: exact match for proven winners, phrase match for variations
- Negative keyword lists at multiple levels

## Ad copy testing — the proper procedure

Each ad group should have 2–3 active responsive search ads, each with one specific differentiated focus.

### Weekly cadence
1. Look at the 2 ads in each ad group
2. After 100–200 clicks per ad, check CTR + CVR
3. Pause the loser
4. Duplicate the winner
5. Write a NEW variant with one differentiated element (different headline angle, different proof point, different offer framing)

### What "differentiated" means
Two ads with the same headlines in different orders are NOT differentiated. Differentiation means:
- Different value prop emphasis (price vs quality vs convenience)
- Different audience framing (beginner vs expert)
- Different offer angle (free shipping vs % off vs bundle)
- Different proof type (testimonials vs awards vs guarantees)

### When ads tie
If both ads have similar CTR and CVR after 200+ clicks, they're too similar. Write a more differentiated variant rather than continuing the test.

### Asset (RSA component) optimization
Within each RSA, asset performance shows as:
- **Best:** keep, expand into other RSAs
- **Good:** keep
- **Low:** rewrite or replace
- **Pending:** still gathering data

Refresh "Low" assets every 2–4 weeks. RSAs with multiple "Low" assets degrade overall ad strength.

## Ad strength

Ad strength signal levels:
- **Excellent:** 14+ headlines, 4+ descriptions, no pinning, high asset diversity
- **Good:** 10+ headlines, 3+ descriptions
- **Average:** Below 10 headlines, low diversity → opportunity
- **Poor / Limited:** Major asset gaps → fix immediately

Ad strength affects ad rank. "Average" or below is a real efficiency cost.

## Pinning headlines

Pin sparingly. Pinning headlines reduces Google's ability to test combinations and lowers ad strength. When to pin:
- Position 1: brand name (legal/trademark requirement)
- Position 1: required disclaimer text
- Otherwise: don't pin

If you must pin, pin 2–3 headlines to position 1 (not just one) so Google still has rotation options.

## Search campaign hygiene checklist

For each search campaign, monthly:
- 2–3 active RSAs per ad group
- 5–20 active keywords per ad group
- Negative keyword list applied at campaign and account level
- Brand terms negative on non-brand campaigns
- Sitelinks, callouts, structured snippets, promotion extensions deployed
- Geo targeting matches client service area
- Language targeting set
- Network: Search only (not Search + Display) unless explicitly chosen
- Audiences attached for observation: customer list, past converters, remarketing
