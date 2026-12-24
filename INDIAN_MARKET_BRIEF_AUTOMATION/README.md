# Indian Market Brief Automation (n8n)

> Market Brief v6 — AM/PM NIFTY 50, SENSEX & BANK NIFTY brief with a deterministic Flow Score, a Market Regime Gate, and full predicted-vs-actual accuracy tracking.

Twice-daily automated market analysis for Indian equities: a pre-market brief (7:30 AM IST, Mon–Fri) with index-level predictions and a 50-stock technical scan, and a post-market recap (8:00 PM IST, Mon–Fri) that grades every call against what actually happened and emails both, while logging everything to Google Sheets for an ongoing accuracy track record.

## Why this isn't "just an LLM prompt"

Pure LLM-scored market sentiment tends to average itself to 0 even when the real data is strongly directional (FII net short, rising VIX, a live -0.75% tape) — the model hedges. This workflow fixes that by doing the scoring in deterministic code, not narrative reasoning:

- **Flow Score** (`Build prompt` node) — computed from FII futures net position, FII options put/call skew, and India VIX direction. The AI's own index score is then blended 50/50 with this, so a one-sided real tape can't be smoothed away to a flat 0.00%.
- **Market Regime Gate** (`Morning report` / `Quant scan` nodes) — when the Flow Score says BEARISH, stock calls that go against it get flagged `⚠ COUNTER-TREND` in the email and sheet, and the same score lightly tilts each stock's own expected move so the 50-stock aggregate actually moves with the regime instead of individual signals cancelling out to ~0.
- **Data-anomaly filter** — any stock with an implausible single-day move (`|%| > 8`, usually a stale/split-adjusted Yahoo base) is graded `ANOMALY` and excluded from hit/miss/mixed counts instead of silently corrupting the score.
- **Ticker verification** — every AI-claimed ticker is checked against NSE's live `EQUITY_L.csv` and the Nifty 50 constituent list, not trusted on the model's say-so. A small alias table catches known AI ticker-guess mismatches (e.g. `MOTHERSUMI` → `MOTHERSON`).

## Pipeline

**Morning (7:30 AM IST, Mon–Fri):**
`Feeds` (9 RSS/NSE sources) → `Build prompt` (dedupe, Flow Score, OI parsing) → `AI primary` (OpenRouter, free-tier models, JSON-schema output) → `Validate` → `AI fallback` (Groq, on primary failure) → `Morning report` (predictions, ticker verification, regime gate) → `Quant scan` (50-stock EMA/RSI/VWAP/volatility scan, Nifty probability model) → `AI evaluator` (self-check pass) → `Final mail` → email + `Index_Summary`/`Stock_Signals` sheets.

**Evening (8:00 PM IST, Mon–Fri):**
`Read log` + `Read stocks` → `Evening data` (grades every call against the actual close, unified ±0.35% deadband) → `AI cause` (Groq, explains the gap) → `Evening report` (heatmap, predicted-vs-actual table) → email + sheet update (same day's row).

## Credentials required

See `.env.example` in this folder. You'll need: an OpenRouter API key, a Groq API key, Gmail SMTP (or app password), and a Google Sheets OAuth2 credential bound to a spreadsheet with two tabs — `Index_Summary` and `Stock_Signals`.

## Google Sheets schema

**`Index_Summary`** — one row per trading day, matched on `date`:
```
date, am_time, pm_time, market_bias, nifty_prev, nifty_close,
nifty_pred_pct, nifty_actual_pct, nifty_err_pct, nifty_result,
sensex_pred_pct, sensex_actual_pct, bnf_pred_pct, bnf_actual_pct,
calls_hit, calls_miss, calls_mixed, hit_rate_pct, breadth_adv, breadth_dec,
ai_review, am_summary, pm_cause
```
`hit_rate_pct` must be a **plain number / text** column, not Date — Sheets will otherwise reinterpret a value like `34.6` as a date serial.

**`Stock_Signals`** — one row per Nifty 50 stock per day, matched on `id` (`${date}_${ticker}`):
```
id, date, ticker, in_nifty50, news_sentiment, technical, expected_pct,
actual_pct, verdict, headline, source_url, ema9, ema20, ema50,
vwap_prev, rsi14, volatility_20d, volume_ratio
```

Sample real output from both tabs is in `sample_data/`.

## Known, deliberate limitations

- **No BANKEX.** The only Yahoo symbol found for the BSE Bankex index (`BSE-BANK.BO`) has just 1 day of history — not enough for any calculation. Rather than fake a proxy (the closest alternative, `BANKBEES`, tracks Bank Nifty, not Bankex), it's dropped entirely.
- **Nifty 50 weights are a static 9-stock approximation**, not a live factsheet feed. NSE only publishes exact weights in a monthly PDF that isn't machine-parseable for free, and third-party "weightage" pages found online turned out to report % of top-10 market cap, not real index weight. Update the `W` constant in `Morning report`/`Quant scan` by hand from `niftyindices.com`'s factsheet if you want fresher numbers.
- **GIFT Nifty gap is not included** in the Flow Score — no free, verified data source for it was found.

## Running in CI (GitHub Actions)

`.github/workflows/market-brief.yml` at the repo root runs this workflow on a schedule (08:00 and 20:00 IST, Mon–Fri) and on demand (`workflow_dispatch`, with an `AM`/`PM` choice). Each run spins up a throwaway `n8n` Docker container, imports credentials and the workflow, executes it once with `n8n execute --id`, then tears the container down.

Because the canonical `market_brief_v6.json` has two Schedule Trigger nodes (one per branch) and `n8n execute --id` has no way to pick between them, the morning and evening branches are also exported as two standalone, single-trigger files for CI to run unambiguously:

- `workflow/morning.json` — `7:30 Mon-Fri` → ... → `Save AM` / `Save stocks` (16 nodes)
- `workflow/evening.json` — `8 PM Mon-Fri` → ... → `Save PM` / `Save results` (11 nodes)

`market_brief_v6.json` (with the on-canvas guide notes) stays the source of truth for editing in the n8n UI; the two split files are regenerated from it, not edited by hand.

**Secret required:** only `N8N_CREDS` — the output of `n8n export:credentials --all --decrypted` from your own n8n instance. Every node authenticates through an n8n Credential object (Google Sheets OAuth2, OpenRouter/Groq header auth, Gmail SMTP), never a raw environment variable, so that one decrypted credentials export is the only thing the CI container needs to run the workflow for real. Set it with `gh secret set N8N_CREDS < creds.json` from your own machine — never paste real credential values into an AI assistant or a chat window.

## Real sample run (2026-12-24)

From an actual AM+PM run against live data: regime called **BEARISH** (Flow Score −0.39, FII net short), Nifty closed −0.74% vs a −0.11% morning call. 17 of the day's bullish-technical calls were flagged `COUNTER-TREND`. Two genuine Yahoo data anomalies (`BOSCHLTD` −10.4%, `KIOCL` +13.3%) were caught and excluded rather than miscounted. Final tally: 15 hit / 23 miss / 16 mixed / 2 anomaly, out of 56 scanned stocks. See `sample_data/` for the full rows.
