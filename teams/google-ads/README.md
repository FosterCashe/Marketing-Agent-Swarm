# Google Ads Agent Swarm

A Claude Code-based agent swarm for ongoing ecommerce Google Ads optimization (Shopping, PMax, Search). Built around a layered SOP that doubles as both team documentation and the agents' shared brain.

## Project structure

```
google-ads-swarm/
├── .claude/
│   ├── agents/                          # Subagent definitions
│   │   ├── google-ads-lead.md           # Orchestrator
│   │   ├── conversion-tracking-validator.md   # Always runs first
│   │   ├── search-terms-analyst.md
│   │   ├── neg-keyword-hunter.md
│   │   ├── pmax-auditor.md
│   │   ├── bid-strategy-reviewer.md
│   │   ├── ad-copy-analyst.md
│   │   └── budget-pacing-monitor.md
│   └── skills/
│       └── google-ads-ecommerce/
│           ├── SKILL.md                 # Layer 1 — Principles & frameworks
│           ├── playbooks/               # Layer 2 — Cadence-based work
│           │   ├── daily-check.md
│           │   ├── weekly-optimization.md
│           │   ├── monthly-review.md
│           │   ├── new-account-audit.md
│           │   ├── tracking-check.md
│           │   └── synthesis-rules.md
│           └── reference/               # Layer 3 — Deep references
│               ├── pmax.md
│               ├── search.md
│               ├── shopping.md
│               ├── tracking.md
│               ├── account-settings.md
│               ├── creative-testing.md
│               ├── thresholds.md
│               └── output-formats.md
├── data/                                # Drop CSV exports here, per account
│   └── [account-slug]/
│       ├── search-terms-30d.csv
│       ├── campaigns-30d.csv
│       ├── pmax-asset-groups-30d.csv
│       ├── pmax-listing-groups-30d.csv
│       ├── conversion-actions.csv
│       ├── account-context.md           # Client business context
│       ├── product-margins.md           # Margin tiers if known
│       └── backend-revenue.md           # Shopify/backend revenue
└── outputs/                             # Agent reports land here, per account
    └── [account-slug]/
        ├── audit-YYYY-MM-DD.md
        ├── weekly-YYYY-MM-DD.md
        ├── monthly-YYYY-MM.md
        ├── tracking-YYYY-MM-DD.md
        ├── search-terms-YYYY-MM-DD.md
        ├── pmax-YYYY-MM-DD.md
        ├── bid-strategy-YYYY-MM-DD.md
        ├── daily-checks.md              # Appended log
        └── creative-tests/              # Per-ad-group test logs
```

## The three-layer SOP

The skill folder is structured in three layers. Agents load only what they need.

**Layer 1 — `SKILL.md`** is the evergreen brain: core principles (margin awareness, tracking-first, 1x1x1 Golden Ratio), the three-tier campaign architecture, account health benchmarks, output format, hard rules. Loaded by every agent.

**Layer 2 — `playbooks/`** is cadence-based work instructions:
- `daily-check.md` — 5-minute scan
- `weekly-optimization.md` — the main recurring work
- `monthly-review.md` — strategic + reporting
- `new-account-audit.md` — onboarding
- `tracking-check.md` — runs first in every workflow
- `synthesis-rules.md` — how the orchestrator combines specialist outputs

The orchestrator picks one playbook per request based on what was asked.

**Layer 3 — `reference/`** is deep reference:
- `pmax.md` — PMax-specific guide (most ecom budget lives here)
- `search.md` — Search campaign guide
- `shopping.md` — Standard Shopping (when not on PMax)
- `tracking.md` — Conversion tracking deep-dive
- `account-settings.md` — Including the critical Auto-Apply warning
- `creative-testing.md` — Ad copy test methodology
- `thresholds.md` — Single source of truth for numerical decisions
- `output-formats.md` — Standard report templates

Specialists load whichever reference files match their job.

## How to run a weekly optimization

```bash
cd google-ads-swarm
claude
```

Then prompt:
> Run the weekly optimization playbook for [account-slug].

The lead will:
1. Load the SOP and the weekly playbook
2. Verify required data files exist in `data/[account-slug]/`
3. Run conversion-tracking-validator first
4. If tracking is healthy, run search-terms-analyst, pmax-auditor, and bid-strategy-reviewer in parallel
5. Synthesize into one report at `outputs/[account-slug]/weekly-[date].md`

## The feedback loop (read this part carefully)

The agents will be 50% useful on day one and 80%+ useful by week six — but only if you run the feedback loop.

After each run, spend 15 minutes:
1. Read the agent's report alongside what your buyer would have caught
2. Note every gap (agent missed something, agent flagged something fine)
3. Update the right file:
   - Missed because the SOP doesn't cover that pattern → update `SKILL.md` or a `reference/*.md`
   - Flagged something fine because it lacked client context → update `account-context.md`
   - Wrong threshold → update `reference/thresholds.md`
   - Specialist did the wrong job → update that agent's `.md`
4. Commit the change to git

Within 4–6 weeks of doing this faithfully, the agents will be doing 70–80% of weekly optimization cognitive work, and you'll have a documented, versioned playbook that survives team turnover.

## Onboarding a new client

Set up `data/[account-slug]/` with these files:

**Required:**
- `search-terms-30d.csv`
- `campaigns-30d.csv`
- `conversion-actions.csv`
- `pmax-asset-groups-30d.csv` (if running PMax)
- `pmax-listing-groups-30d.csv` (if running PMax)

**Highly recommended:**
- `account-context.md` — write this from the new-account-audit playbook
- `product-margins.md` — margin tiers, even if approximate
- `backend-revenue.md` — Shopify/backend revenue for the period

Then run:
> Audit account [account-slug].

The lead will run the new-account-audit playbook (deeper than weekly), populate `account-context.md` with first-run findings, and produce a 30-60-90 day plan.

## Connecting Google Ads directly (later)

Once the CSV workflow is solid, swap to a Google Ads MCP server so agents can pull data on demand. Several open-source options on GitHub. Add to `.claude/settings.json`:

```json
{
  "mcpServers": {
    "google-ads": {
      "command": "...",
      "args": [...]
    }
  }
}
```

This eliminates the manual export step. Don't do this until the CSV workflow is working — getting the SOP and agents right is more important than removing one manual step.

## Expanding the swarm

Once Google Ads is dialed in on one client, the same pattern applies to:
- **Meta Ads** — different SOP, similar specialist structure (Campaign Auditor, Creative Reviewer, Audience Analyst, etc.)
- **Checkout monitoring** — anomaly detection, different beast
- **CRO** — adjacent, fits this model
- **Reporting** — a Client Reporting agent that takes outputs from all the above and produces the weekly client deck

Don't build all of this at once. Get Google Ads producing real value on one client first, then clone the pattern.

## Hard rules (every agent follows these)

- Recommendations only, never direct changes
- Never optimize against broken tracking
- Never invent data — flag missing data, don't guess
- Never violate learning periods (14 days for bid changes, 6 weeks for new PMax asset groups)
- Never propose restructures inside weekly scope — flag as separate engagement
- Always document data caveats in the Notes & Caveats section
