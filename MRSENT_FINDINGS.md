# MR × Sentiment-Widget-v2 Calibration Study — FINDINGS

**Date:** 2026-08-05
**Scripts:** `mrsent_trades.py` → `mrsent_fetch.py` → `mrsent_metrics.py` → `mrsent_report.py`
**Data:** `mrsent_trades.csv`, `mrsent_daily.csv`, `mrsent_joined.csv`, console in `mrsent_report_console.txt`
**Trade set:** 1,362 v54-gated MR trades over 330 days, 2024-08-22 .. 2026-07-30
(the 2022–24 extension symbol-days are not in the shared cache under v54 gates, so the
effective window is ~23 months; internally consistent, full-window + past-6-months columns
throughout).

## Question

Does the v2 sentiment widget's point-in-time market read (rolling 1-h chop, composite
sentiment, 30-min momentum, sector breadth, VWAP crosses) separate MR trade outcomes —
i.e., should any of it gate or size MR trades, and are the display bands calibrated?

**Method integrity:** logged `market_sentiment_daily` was NOT used (old 4 AM-anchored
formula, EOD aggregates = look-ahead, ~6 weeks deep). All metrics recomputed from
1-min SIP bars for SPY/QQQ/IWM/VIXY + 6 sector SPDRs, resampled to the widget's 5-min
view, using only bars **fully completed at each trade's entry minute**. Prev-close anchors
from a single consistent daily pull; per-day rescale guards against split-baseline
mismatch between intraday fetch epochs (VIXY reverse splits).

## Verdict: NULL for trade selection. The widget is situational awareness, not a signal.

**1. Day-level permutation placebos are all null.** The day's average metric does not
predict the day's mean netR (1,000 perms, day-shuffled):

| metric | days | lo-vs-hi tercile spread | perm p | Spearman ρ |
|---|---|---|---|---|
| chop_now (1h) | 251 | −0.090 | 0.607 | +0.042 |
| chop_sess | 326 | −0.035 | 0.792 | −0.008 |
| sentiment score | 330 | −0.035 | 0.788 | −0.014 |
| 30-min momentum | 298 | −0.033 | 0.804 | +0.036 |

**2. No trade-level bucket survives day-clustering + the recent-vs-full rule.**
Per-trade t-stats look impressive everywhere (day clustering inflates them ~3×); on
day-clustered t the spreads collapse. The chop terciles are the cautionary example:
T1-clean is the best cohort full-window per-trade (+0.528) but t_day is **−0.33**, and in
the past 6 months it INVERTS (clean +0.074 vs choppy +0.681). Regime artifact, not edge.

**3. The apparent structure is the entry-time gradient in disguise.** Every "na" cohort
(metric not yet computable → earliest entries) is the best bucket. Direct check:

| entry band | n | netR | t_day |
|---|---|---|---|
| 9:35–9:49 | 303 | +0.629 | +9.37 |
| 9:50–10:04 | 303 | +0.252 | +3.05 |
| 10:05–10:29 | 458 | +0.444 | +3.43 |
| 10:30–11:00 | 298 | +0.344 | +1.32 |

Early entries are best — already known (MR_ADAPTIVE_SCALE, quality-sizing 11:00
correction) and already exploited by ENTRY_HI. The widget adds nothing on top of it.

**4. The one candidate cell died on inspection.** short/bear (shorting a gapper while the
composite reads bearish) was +0.065 full / −0.030 recent — but splitting by entry time it
flips: late entries −0.064 (t_day −0.44, n=49), early entries +0.227 (t_day +2.05, n=39).
Sign instability inside its own sample = noise, and it was 1 cell of ~30 examined.
Not a candidate for a gate. (Echoes MR_SECTOR_CAP: market-context conditioners rotate.)

## What the study DID settle: the display bands are well calibrated

Observed distribution of the rolling 1-h chop at MR entry times (n=756):
p10 1.27 · p25 1.36 · **p50 2.22** · p75 4.09 · p90 12.15. The widget bands land at
**55% Clean (<2.5) / 22% Mixed (2.5–4.5) / 24% Choppy (>4.5)** — a sensible split, no
retuning needed. (Morning SPY windows trend more than the random-walk ≈3.5 baseline,
so the theory-derived cuts sit right of the median, as they should.) The gauge's display
clamp at 8 saturates ~12% of readings — cosmetic, fine. chop_sess: p50 1.91, long tail.

## Decisions

- **Do NOT wire any widget metric into MR gating, sizing, or exits.** Chop, sentiment,
  momentum, breadth: all fail day-clustered inference and the permutation placebo.
- **Ship the v2 widget as staged** (Proposed/, → v5.8.31). Its value is a correct
  market read (RTH anchoring, real prev-close %, honest chop scale) — not trade selection.
- **Keep bands 2.5 / 4.5.** Empirically balanced; no data-driven retune is justified
  (and none would matter, since the metric doesn't predict outcomes).
- Closes the widget-calibration question. Do not re-test market-regime conditioners on
  MR without a genuinely new mechanism — this is now the third null in the family
  (sector rotation, mid-trade momentum, session regime).

## Coverage notes

- chop_now readable for 55% of trades (rest enter before ~10:05 — by construction).
- Point-in-time contract is conservative: completed 5-min bars only; live widget may see
  up to ~5 min fresher (partial candle + refresh timer). Cannot flip a null this size.
- 900 ETF symbol-days backfilled into bars_hist (additive); daily anchors in
  `mrsent_daily.csv`.
