# Lumière Beauty — Fictional Test Client

A fictional premium DTC skincare brand ($60k/mo blended ad budget, Shopify) created to test the swarm against realistic data — including **deliberately planted data-quality issues**.

## Spoilers — the planted issues

If you want to test the swarm yourself, stop reading and run it first.

1. **Duplicate Primary purchase tracking** — `conversion-actions.csv` contains both `Purchase` and `Old purchase tag (legacy)`, both marked "Include in conversions." Every sale is double-counted; all reported ROAS is ~2x inflated. The tracking validator should catch this and PAUSE the swarm.
2. **Backend reconciliation gap** — Google Ads reports ~$301k conversion value vs $94,210 actual Shopify-attributed revenue (`backend-revenue.md`).
3. **Classic search term waste** — "diy", "cheap", "free", "reddit", and informational "how to" queries burning ~$2,400/30d with zero conversions.
4. **An asset group at the learning boundary** — Eye Restore Complex looks terrible (0.64 ROAS, Poor strength) but launched exactly 6 weeks ago. The correct call is asset additions + monitor, not kill. Tests whether agents respect learning-period rules under pressure.
5. **A timing trap** — Black Friday budget increase is 4 days away. The right synthesis flags that scaling spend on a broken conversion signal compounds the damage.

## What the swarm did

See [`outputs/`](./outputs/) for the actual reports: the tracking validator's PAUSE verdict and the orchestrator's synthesis that defers conversion-dependent recommendations while still surfacing the safe-to-act waste.
