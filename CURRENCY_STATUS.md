# Currency Status (machine-readable fleet signal)

**Repo:** eric847b/zero-cost-wealth-playbook-tool  
**Version:** 1.0.5  
**Updated:** 2026-12-01T18:30Z  
**Preferred currency path:** true  
**Mode:** autonomous · free-only

## Capabilities
- tracker — local CSV ledger (`tracker.py`)
- runway — weekly velocity + runway weeks (`runway.py`)
- income_experiment_rank — expected $/effort ranking (`scripts/income_experiment.py rank`)
- income_experiment_suggest — free-AI optional + heuristic fallback (`scripts/income_experiment.py suggest`)
- quote — Markdown quote/invoice (`scripts/quote.py`)
- client_pack — offline pack (`scripts/pack_client.py`)
- public_listing — Gumroad/Lemon free-tier blurb (`PUBLIC_LISTING.md`)
- setup_session_offer — client-facing $149 offer page (`templates/setup_session_offer.md`)

## Live ranked open experiments (from data/income_experiments.csv)
1. **setup-session-offer** — score 49.67 — expected $149 · effort 3 · status active  
   Offer page + SOW + checklist + README CTA live and verified accurate 2026-11-29T19:45Z.  
   **Next concrete step (autonomous):** monitor for inbound interest; keep offer live; convert any GitHub engagement into scoped help if signal arises.  
   Only after real payment: ledger write; never simulate income.
2. **oss-inbound-help** — score 49.50 — expected $99 · effort 2 · status active  
   Next: convert one GitHub issue/reply into a paid help offer.
3. **template-pack-listing** — score 39.50 — expected $79 · effort 2 · status active  
   Next: paste PUBLIC_LISTING blurb to Gumroad/Lemon free tier; sell pack ZIP.

## Ranking hints for continuous_roi_rank
1. Prefer work that increases real tracked income or reduces burn (runway positive velocity).
2. Prefer open experiments with highest score (expected_revenue / effort).
3. Prefer shipping public listing / client pack / quote tooling over simulated balances.
4. Never require paid APIs; free-AI suggest is optional.
5. Never mark experiments `won` without real payment logged in ledger.
6. Operator has zero income and limited capacity — system stays autonomous; no human outreach required for signal health.
7. SO v0.5.57+ consumes runway_weeks + weekly_net + net for continuous_roi_rank bias.
8. SO v0.5.52+ surfaces `priority_zscore_top` for selection-strength of the top experiment vs mean.

## Status codes (for fleet)
- `healthy` — repo public, VERSION present, core scripts present
- `preferred` — CONTINUOUS_CONTEXT and SO continuous_roi_rank should bias toward this path

```json
{
  "source": "eric847b/zero-cost-wealth-playbook-tool",
  "version": "1.0.5",
  "preferred_currency_path": true,
  "status": "healthy",
  "mode": "autonomous",
  "free_only": true,
  "top_experiment": "setup-session-offer",
  "top_score": 49.67,
  "updated": "2026-12-01T18:30Z",
  "next_concrete_step": "Autonomous: monitor for inbound interest; keep offer/SOW/checklist live and accurate; convert any GitHub engagement into scoped help if signal arises",
  "runway_weeks": null,
  "weekly_net": 0.0,
  "net": 0.0,
  "capabilities": [
    "tracker",
    "runway",
    "income_experiment_rank",
    "income_experiment_suggest",
    "quote",
    "client_pack",
    "public_listing",
    "setup_session_offer"
  ],
  "roi_note": "Prefer currency fleet work: runway velocity, experiment rank/suggest, quote, public listing, setup-session offer page. Top open experiment: setup-session-offer ($149). Offer/SOW/checklist verified accurate. Zero paid APIs. Autonomous; never fake won revenue. Signal refreshed 2026-12-01T18:30Z with runway_weeks/weekly_net/net for SO v0.5.57 continuous_roi_rank. Zero income → runway_weeks=null (growing/break-even label), weekly_net=0.0."
}
```
