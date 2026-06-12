# Marketing Agent Swarm

A multi-agent AI system for paid media and CRO work at a marketing agency, built on Claude Code. Specialist agents run performance audits, hunt wasted spend, validate conversion tracking, and synthesize findings into client-ready reports — replacing hours of manual analysis per account per week.

This repo contains the **Google Ads team** (fully built: 1 orchestrator + 7 specialists), a fictional client dataset with planted data-quality issues, and real sample outputs showing the system catching them.

## Why this exists

Agency analytics work is highly repetitive and highly skilled at the same time. Every week, for every account: pull search terms, hunt negatives, check PMax health, validate tracking, review bids, write it up. The judgment is real but the process is documented — which makes it automatable, *if* the documentation is good enough to be an agent's brain.

That's the core idea here: **the SOP is the system.** The agency's standard operating procedures were rewritten into a three-layer skill that both humans and agents read. Improving the agents means editing markdown, not code.

## Architecture

```
marketing-agent-swarm/
├── teams/
│   ├── google-ads/              ✅ Fully built
│   │   ├── .claude/
│   │   │   ├── agents/          # 1 lead + 7 specialists
│   │   │   └── skills/
│   │   │       └── google-ads-ecommerce/
│   │   │           ├── SKILL.md       # Layer 1 — principles (every agent loads)
│   │   │           ├── playbooks/     # Layer 2 — cadence-based work
│   │   │           └── reference/     # Layer 3 — deep references (load on demand)
│   ├── meta-ads/                🔜 Roadmap
│   ├── cro/                     🔜 Roadmap
│   └── reporting/               🔜 Roadmap
└── sample-client/
    └── lumiere-beauty/
        ├── data/                # Fictional DTC beauty brand — 30d of exports
        └── outputs/             # What the swarm actually produced
```

### Key design decision: no master orchestrator

The original design had a master orchestrator routing work to team leads. It was cut. Requests route directly to the relevant team lead (e.g., `google-ads-lead`), which delegates to its own specialists and synthesizes their outputs.

Why: a master orchestrator added a hop, a failure point, and context dilution without adding judgment. The person prompting already knows which team they need — "run the weekly optimization for lumiere-beauty" is unambiguous. Team leads own the full workflow: playbook selection, input verification, delegation order, conflict resolution, synthesis.

### The Google Ads team

| Agent | Job |
|---|---|
| `google-ads-lead` | Orchestrator. Picks the playbook, verifies inputs, delegates, synthesizes, surfaces tradeoffs. |
| `conversion-tracking-validator` | **Always runs first.** Returns a binding PROCEED / PAUSE verdict. Broken tracking halts the swarm. |
| `search-terms-analyst` | Wasteful term hunting + positive keyword opportunities |
| `neg-keyword-hunter` | Structural negatives: brand safety, cross-campaign pollution, shared lists, pattern mining |
| `pmax-auditor` | Asset group health, product-level performance, PMax failure modes |
| `bid-strategy-reviewer` | Strategy fit, target alignment, learning states |
| `ad-copy-analyst` | RSA health, asset ratings, pinning audits, message-intent alignment |
| `budget-pacing-monitor` | Spend projection, month-end outlook, limited-by-budget opportunities |

### The three-layer SOP

- **Layer 1 — `SKILL.md`:** Evergreen principles every agent loads. Margin-aware optimization, the 1x1x1 rule (search term × ad copy × landing page), learning-period discipline, hard do-not-do rules.
- **Layer 2 — `playbooks/`:** Cadence-based work: daily check, weekly optimization, monthly review, new-account audit, tracking validation, synthesis rules. One playbook per request.
- **Layer 3 — `reference/`:** Deep dives loaded on demand: PMax, Search, Shopping, tracking failure modes, account settings, creative testing, and a single source of truth for every numerical threshold.

Agents load only what their job requires — keeps context lean and behavior consistent.

## The demo: catching planted data-quality issues

The fictional client (Lumière Beauty, premium DTC skincare, $60k/mo blended budget) has deliberately corrupted data — most importantly, **two purchase conversion actions both marked Primary**, double-counting every sale. Reported Google conversion value: ~$301k. Actual Shopify-attributed revenue: ~$94k.

What the swarm did with it ([see the actual outputs](./sample-client/lumiere-beauty/outputs/)):

1. The tracking validator caught the duplicate, quantified the reconciliation gap, and returned a binding **PAUSE** verdict
2. The orchestrator halted all bid/budget optimization, per synthesis rules
3. It still surfaced the findings that *don't* depend on conversion counting (five wasteful search terms with zero conversions — ~$2,400/30d in waste) as safe-to-act Quick Wins
4. It connected the tracking issue to the client's stated concern ("Meta ROAS feels low") — if Google double-counts, Meta looks artificially weak by comparison
5. It flagged that the upcoming Black Friday budget increase should not proceed on a miscalibrated bidding signal

That's the behavior that matters in production: **knowing when not to optimize.**

## Hard rules (every agent)

- Recommendations only — never direct changes; a human reviews and executes
- Never optimize against broken tracking
- Never invent data — missing files get flagged, not guessed
- Respect learning periods (14 days post-bid-change, 6 weeks for new PMax asset groups)
- Restructures are never buried inside weekly recommendations

## Running it

Requires [Claude Code](https://docs.claude.com/en/docs/claude-code).

```bash
cd teams/google-ads
claude
```

Then:
> Run the weekly optimization playbook for lumiere-beauty.

(Point the data path at `sample-client/lumiere-beauty/data/` or drop your own exports in following the same naming convention.)

## Roadmap

- **Meta Ads team** — same pattern, Meta-specific SOP (sample data already in repo)
- **CRO team** — GA4 funnel analysis, landing page audits (sample data already in repo)
- **Reporting team** — consumes other teams' outputs, produces the monthly client deck
- **MCP integration** — swap CSV exports for a Google Ads MCP server once the workflow is proven
