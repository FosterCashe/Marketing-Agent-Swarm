# Standard Shopping Reference

For accounts running standard Shopping campaigns (alongside or instead of PMax). PMax has largely replaced Smart Shopping, but standard Shopping campaigns still have valid use cases.

## When to run standard Shopping vs PMax

**Standard Shopping advantages:**
- More control: bid by product group, see search term data
- Better for accounts where you need to actively manage product-level bids
- Better when feed strategy is a competitive moat

**PMax advantages:**
- More signals (audience, search themes, full network)
- Less manual management
- Stronger for accounts with limited operational time

Most ecom accounts in 2026 should default to PMax. Standard Shopping makes sense when:
- Account has dedicated team capable of granular product group management
- Catalog has clear winner products that need explicit bid control
- Want search term visibility unavailable in PMax

## Quality over quantity — Shopping principle

For Shopping to be profitable, focus on QUALITY of traffic, not QUANTITY. High-quality means:
- Good CTR
- Low bounce rate
- Decent conversion rate
- Healthy margin per conversion

Cheap traffic that doesn't convert is the enemy. The work is making the campaign more selective, not more visible.

## Search Terms Report — Shopping audit

Pull search terms for Shopping campaigns and look for:

### Irrelevant queries (negate)
- Products you don't sell ("vegan version" when your products contain animal ingredients)
- Slight variations, models, colors you don't carry
- Different age/gender than your product line
- These all add as negatives at the right scope

### Competitor queries
- Amazon, Walmart, Target searches → negate (you'll lose to them on price/Prime)
- Direct competitor brand names → negate unless competitor strategy is intentional
- "[Brand X] vs [Brand Y]" comparisons → consider, sometimes you want to be in these

### Generic search queries with low CTR
- "shoes" with 0.3% CTR → too generic, costing money on impressions and clicks that don't convert
- Add as negatives or strongly increase bid floors to prevent serving on these

## Focus on winners (product selection)

For the same ad cost, would you rather make $5 in profit or $65? You don't have to advertise every product.

Filter your Shopping inventory by:
- **Category:** advertise only profitable categories
- **Brand:** advertise only profitable brands (when you carry multiple)
- **Minimum price:** floor at your AOV-friendly price point
- **Minimum margin:** floor at margin tier where you're profitable post-ad-cost
- **Specific products:** override-list of proven winners

How to implement:
1. Use custom labels in your feed (custom_label_0 through custom_label_4)
2. Tag products by margin tier, AOV tier, category, seasonality, etc.
3. In Shopping campaigns, use product groups based on custom labels
4. Bid aggressively on high-margin custom labels, conservatively (or exclude) on low-margin

## Auction Insights — competitive benchmarking

Shopping campaigns → ad groups → Auction insights. Read:

- **Impression share:** % of impressions vs total available. 100% = always showing.
- **Search lost IS (budget):** budget is too low → raise budget if profitable
- **Search lost IS (rank):** ad rank is too low → bid issue, quality score, or feed quality
  - Possible fixes: refine search queries to improve CTR, improve product feed data, raise bids
- **Search abs top IS:** % of impressions where you're position 1. High = best seller for that search.
- **Click share:** % of clicks vs total clicks available. Low click share = unattractive offer (price, image, title)
- **Overlap rate:** how often you face a competitor in the same auction
- **Outranking share:** how often you beat a competitor when you compete

## Product Group benchmarks

Within Shopping reports, view benchmark CTR and CPC for your product groups.

- Beating benchmark CTR with healthy CPC: winning the auction efficiently
- Below benchmark CTR: copy/offer/image problem (not bid problem)
- Above benchmark CPC but average CTR: probably overbidding
- Below benchmark CPC and CTR: under-investing, room to scale

## Product feed optimization

The two biggest levers in Shopping are price and product title.

### Price
- Price = product price + shipping (Google merges them)
- Lowering price hurts profitability
- Raising price below margin floor isn't viable
- The lever to pull: free shipping thresholds, bundle promotions, sale events

### Product title
- The MOST important feed field for relevance
- Include primary search query terms in the title
- Mine the search terms report for generic terms you should add to titles
- Watch character cutoffs — most-important keywords go FIRST (left to right)
- Good title structure: [Brand] [Product Type] [Key Attributes] [Color/Size/Material] [Use Case]

Example:
- Bad: "Cool Coffee Mug — Limited Edition"
- Good: "Stainless Steel Insulated Coffee Travel Mug 16oz — Black, BPA-Free Tumbler"

### Other feed fields that matter
- Image: clean white background, product fills frame, multiple angles where allowed
- Product type / Google product category: specific, not generic
- GTIN: required for branded products, helps eligibility
- Condition: new/used/refurbished
- Availability: in stock / out of stock — keep accurate
- Price valid until: for sale prices

## Search query level bidding (multi-campaign Shopping)

Run multiple Shopping campaigns with the same products, segmented by query intent:

### Setup
- **Brand campaign (low priority, high CPC):** captures branded queries that fall through
- **Non-brand category campaign (medium priority, medium CPC):** captures category queries
- **Generic catch-all campaign (high priority, low CPC):** captures everything else, mostly generic

### How priority works
1. User searches "nike running shoes"
2. Google checks all eligible campaigns
3. Looks at highest-priority campaign first → "Generic" (high priority, $0.50 CPC)
4. Generic has "nike" as negative → blocked, falls through
5. Next: "Brand" (low priority, $1.50 CPC) — qualifies → serves at $1.50 CPC

User searches "running shoes for flat feet":
1. Generic (high priority) qualifies → serves at $0.50 CPC

This way: cheap generic queries cost less, expensive branded queries cost more, and the same products work in all campaigns.

### Required setup elements
- Brand keywords as negatives in the non-brand and generic campaigns
- Negative keyword list of generic terms in the brand campaign (so brand only triggers on brand)
- Different CPCs reflecting query intent value
- Different campaign priorities (the trick that makes it work)

## Hygiene checklist

For each Shopping campaign monthly:
- Search terms reviewed, negatives added
- Product groups segmented (don't run "All products" — at minimum split by category)
- Custom labels used in feed
- Top performers identified, getting fair impression share
- Underperformers excluded or bid down
- Auction insights reviewed
- Feed errors in Merchant Center cleaned
- Product titles optimized for top traffic-driving products
- Negative keyword list applied
