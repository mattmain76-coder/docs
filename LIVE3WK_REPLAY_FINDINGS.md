# How the CURRENT live auto-trade setup would have done: 2026-07-14 .. 2026-08-03

**v54 revision, 2026-08-04 (evening).** Supersedes the v53 run earlier the same day: v54 was
deployed mid-afternoon and is now the live engine. **Gap-fail is out of scope** at the user's
direction (net negative, not traded) — this is the MR book only.

Short answer: **+13.13 R over 15 sessions on 33 trades — about +$3,280 at the ~$250/trade risk
budget the live sends imply.** Day-clustered SE is ±0.253 R against a +0.398 mean, so this is
**~1.6 sigma: a good three weeks consistent with a real edge, not on its own proof of one.**

---

## 1. What "the current live setup" is (all pinned before anything ran)

| Layer | State | How it was verified |
|---|---|---|
| Engine | **mr-engine v54** | Supabase edge function **version 58**, deployed 2026-08-04 16:39 UTC |
| Local file | **matches deployed** | Diffed `mr-engine-v54.ts` vs deployed: 690 code lines, **0 functional diffs** (only em-dash encoding in comments) |
| Widget | **TradeFlow v5.8.27** `mrFire` | index.html |
| Bridge | **`mode=test`** — no live order has ever been sent | `bridge_orders`: every row `mode=test` |

v54's four changes and how each is handled:

| change | modelled? |
|---|---|
| `PRICE_LO` 50 → **25** | yes |
| `MIN_TARGET_PS` = **$0.10** (TTP floor) | yes — **bound 0 times** in this window |
| `MR_BLOCKED_SECTORS` = Utilities, Real_Estate, Financials | yes, incl. **fail-open** on unknown sector |
| RESCORE (alert_score/tier re-weight) | **no, deliberately** — `mrFire` keys off `planned_rr`/stop/target/spread and never reads the score, so the AUTO book cannot be affected |

**The sector gate fails open.** Engine line 583 is
`MR_BLOCKED_SECTORS.has(_mstSector.get(sym) ?? '')` — an unknown sector is *not* blocked. The
replay reproduces that. Source is `mr_symbol_sectors.csv` (4,076 rows), which covers **100%** of
the names this window trades. Cross-checked against the live `master_symbols.sector`: of the 37
traded symbols it has 35 enriched and blocks **exactly the same 6** the CSV blocks. (The live
table is only ~18% enriched overall — 15,143 nulls — but those are the illiquid tail that never
clears the ADV/$ADV gates.)

## 2. Why a replay, not the live logs

* v54 has been live for **hours**, not weeks — there is no live v54 record to read.
* `mr_outcomes` starts 2026-07-28 and is mostly unresolved.
* `mr_candidates` has **no rows** for 07-17, 07-20, 07-21, 07-22.
* Every send so far was `mode=test` — no fills, no broker P&L.

## 3. Method

1. `live3wk_stage1_daily.py` — daily bars for all 18,412 `master_symbols` names, 2026-06-01..08-03.
   **Universe coverage checked, not assumed:** of the 889 `gap_leaders` names on 2026-07-30 that
   are in `master_symbols` and priced $25–200 — the engine's actual universe that day — the fetch
   is missing **2 (0.2%)**. (Only 4,976 of 18,412 symbols return SIP daily bars at all; the rest
   are delisted/OTC/no-data.) Loose pre-gates → **2,113 candidate symbol-days** (was 1,541 at the
   v53 price floor).
2. `live3wk_stage2_minute.py` — 1-min bars for exactly those symbol-days. **Coverage verified
   2,113/2,113, zero missing.**
3. `live3wk_stage3_mr.py` — v54 gates re-applied **exactly**, with the open re-read from the 9:30
   1-min bar so the daily bar's pre-market-contaminated open never decides membership. Entry/exit
   math **imported verbatim** from `mr_price_tier_study.simulate`.
4. `live3wk_stage4_ticks.py` — **SIP NBBO**, two one-minute windows per fill.

### The tick stage was required, and it needed a correction

Three widget rails are functions of the spread at the fire instant and are invisible to bars:
insane-quote kill; hard `net R:R ≥ 0.5`; and **the v5.8.27 AUTO gate**
`expNet = edge(RR bucket) − max(0, sp−0.05)/risk ≥ 0.15`. The third is the whole point of the
current setup and is *entirely* a spread question.

**Bug found and fixed.** Alpaca's historical `/quotes` with `feed=sip` returns **every
participant's quote, not the consolidated NBBO**. Checked, not assumed: AAPL 2026-07-30 10:00
returns 13,196 quotes with a **median row-width of 6.0c** — AAPL's real NBBO is a penny. Stage 4
walks the minute keeping each exchange's latest bid/ask (`bx`/`ax`) and takes max-bid / min-ask;
that returns **exactly 1.0c** on the AAPL control. Uncorrected, it would have blocked a third of
the book for a cost never paid.

> `tickio.Tape.nbbo()` takes the last row verbatim and has the same flaw. **Not** used here and
> **not** modified. The **0.198 R median spread in `RR_FLOOR_FINDINGS.md` §5b — which set the MR
> R:R floor at 0.75** — was measured that way and is likely overstated by a similar factor.
> **Not re-checked here; it should be.**

## 4. The funnel

```
18,412 symbols × 15 sessions
  → 2,113 loose candidate symbol-days
  →   530 pass the exact v54 MR universe  (−269 blocked sector, −246 $ADV, −518 gap/ATR, ...)
  →    83 arm and simulate
  →    55 survive the v54 ticket gates    (−28 planned R:R < 0.50; MIN_TARGET_PS bound 0×)
  →    33 SENT after the tape-priced rails (−17 AUTO gate, −5 net R:R < 0.5)
```

## 5. Result — the v54 AUTO book, measured spread cost

| | trades | net R/trade | day-clustered SE | win rate | total net R |
|---|---|---|---|---|---|
| **MR (v54)** | **33** | **+0.398** | **±0.253** | 54.5% | **+13.13** |

Median measured cost **$0.040/share = 0.044 R**. Median NBBO spread at the fire minute **11.0c**
(mean 24.2c, p90 56c) = 0.092 R.

Per session (15 trading days, 12 with a fire):

```
07-14  1  −0.12    07-22  3  +3.76    07-29  4  −4.16
07-15  2  +2.53    07-23  1  −1.04    07-30  4  +1.91
07-16  1  +0.71    07-24  5  +4.07    07-31  3  +3.00
07-21  3  +0.99    07-28  4  +3.99    08-03  2  −2.52
```

Best: ARWR +2.57 R, EQT +2.23 R (07-22), RBLX +2.23 R (07-31).
Worst: TSN −1.27 R, TWST −1.25 R (08-03), UHS −1.15 R (07-28).

Splits of the 33 sent trades:

| price tier | n | net R/trade | sum | median spread |
|---|---|---|---|---|
| **$25-50** (new in v54) | 10 | **+0.387** | +3.87 | **1.0c** |
| $50-100 | 13 | +0.490 | +6.37 | 8.0c |
| $100-200 | 10 | +0.289 | +2.89 | 9.0c |

| | n | net R/trade | sum |
|---|---|---|---|
| long | 9 | +0.901 | +8.11 |
| short | 24 | +0.209 | +5.02 |

Exits: target n=17 (+1.606), stop n=13 (−1.089), maxhold n=3 (−0.009).
Max concurrent fills in one session: **5**. Free-BP rail not modelled; at 5 it is unlikely to bind.

### Dollars

Live `bridge_orders` sends imply **≈$250/trade** (ULS and TSN both solve to $250 almost exactly).

| risk/trade | 3 weeks | per session |
|---|---|---|
| **$250** | **+$3,282** | +$219 |
| $500 | +$6,564 | +$438 |
| $1,000 | +$13,128 | +$875 |

## 6. What each v54 change actually did — attribution

Each gate toggled independently (`--price-lo 50`, `--no-sector-gate`), so a row is that gate's
contribution, not a whole-version diff. **Sent book, measured spread cost:**

| variant | sent | net R/trade | total net R |
|---|---|---|---|
| **v53 equivalent** (price 50, no sector gate) | 27 | +0.433 | +11.69 |
| price 50 + sector gate ON | 23 | +0.403 | +9.26 |
| price 25 + sector gate OFF | 39 | +0.456 | +17.80 |
| **v54 as deployed** (price 25 + sector ON) | **33** | +0.398 | **+13.13** |

* **`PRICE_LO` 50 → 25 is the win: +10 trades, +3.87 R** (sector held on); +12 trades, +6.11 R
  with sector off. And the new $25–50 band quotes **tighter** than the expensive bands (1.0c
  median vs 8–9c), so it is cheap volume, not marginal volume.
* **The sector exclusion COST −4.67 R over this window** (−6 trades, price held at 25); −2.43 R
  at price 50. The 8 names it removed from the engine book netted **+2.94 R** at 5c:

```
07-21 LAZ  Financials short +0.61 target      07-30 TW   Financials long −0.04 maxhold
07-22 WAL  Financials short +0.74 target      07-30 TRP  Utilities  long +0.51 maxhold
07-28 SF   Financials short −1.09 stop        07-30 GFL  Utilities  long +1.46 target
07-28 CINF Financials short −0.44 maxhold     07-31 COIN Financials long +1.18 maxhold
```

* **Net v53 → v54: +11.69 → +13.13 R (+1.44 R)** — the price-floor gain minus the sector-gate cost.

**Do not act on the sector result.** Six trades over three weeks cannot overturn a gate set on
636 fills with barely-overlapping confidence intervals (v54 header §3). It is recorded because it
is currently running the wrong way and is worth watching, not because it is evidence.

## 6b. Could all 33 actually have been taken? BP ledger, $100,000 account

**Yes — all 33, in full, at $250/trade risk. Buying power never binds.** Peak exposure
**$74,915 of $100,000** (2026-07-24), peak **3 concurrent positions**. Zero blocked, zero
part-sized.

Method (`live3wk_stage5_bp.py`): trades walked in (date, fire-minute) order; notional
= shares x entry RESERVED at the fire minute and RELEASED at the exit minute — the
`bpReserve`/`bpRelease` pair in index.html. Releases at minute *m* are processed **before**
entries at minute *m*, so freed BP is immediately reusable. Exit minute = fire minute + the
hold `simulate()` returned for the exit actually taken.

**This is not a simple overlap count.** The widget does not skip a trade it cannot fully
afford — `shares()` returns `min(floor(budget/netRisk), floor(bpFree/price))`, so a tight book
gets **sized down**, not rejected. Only `use == 0` is a true miss. The ledger labels every row
FULL / PARTIAL / BLOCKED for that reason.

| date | fired | taken | peak exposure | P&L |
|---|---|---|---|---|
| 07-14 | 1 | 1 | $24,275 | −$30 |
| 07-15 | 2 | 2 | $19,258 | +$564 |
| 07-16 | 1 | 1 | $18,848 | +$175 |
| 07-21 | 3 | 3 | $53,614 | +$234 |
| 07-22 | 3 | 3 | $63,286 | +$876 |
| 07-23 | 1 | 1 | $20,406 | −$255 |
| 07-24 | 5 | 5 | **$74,915** | +$989 |
| 07-28 | 4 | 4 | $33,757 | +$821 |
| 07-29 | 4 | 4 | $53,499 | −$1,009 |
| 07-30 | 4 | 4 | $64,951 | +$463 |
| 07-31 | 3 | 3 | $35,213 | +$750 |
| 08-03 | 2 | 2 | $35,715 | −$466 |
| **total** | **33** | **33** | — | **+$3,111** |

Why 5 trades on 07-24 still fit in $75k: they do not overlap much. CHTR (09:46–09:59) and
RNG (09:56–10:01) are both flat before BAH opens at 10:06; the peak is just BAH + SLB.
MR holds are short — **median 19 minutes** — so the book turns over fast.

Where the cap *does* start to bind (same 33 trades, $100k BP):

| risk/trade | full | partial | blocked | P&L capped | P&L uncapped |
|---|---|---|---|---|---|
| **$250** | **33** | 0 | 0 | **+$3,111** | +$3,111 |
| $500 | 26 | 6 | 1 | +$6,630 | +$6,226 |
| $750 | 21 | 9 | 3 | +$9,272 | +$9,347 |
| $1,000 | 15 | 13 | 5 | +$12,026 | +$12,461 |
| $1,500 | 7 | 18 | 8 | +$13,797 | +$18,697 |
| $2,000 | 1 | 21 | 11 | +$13,956 | +$24,930 |

$100k of BP absorbs roughly **$750–1,000 of risk per trade** before the cap starts eating
real money; beyond ~$1,500 more than a quarter of the intended P&L is left on the table. The
$500 row showing capped **above** uncapped is luck — the trade that got cut was a loser — not
a benefit of the constraint.

Caveat: BP = $100,000 flat as specified. index.html's `getBuyingPower()` falls back to
`account x 0.95` = $95,000 when `buyingPower` is unset, and a margin account would show more;
`--bp` overrides. $250/trade is **inferred** from the live `bridge_orders` sends (ULS 282 sh x
$0.885 = $249.6; TSN 490 x $0.51 = $249.9), not read from settings — if the real figure differs,
use the sweep row.

## 7. The caveat on trade count

The replay arms whenever the bars say the geometry occurred. The live engine only sees what its
per-minute cron sampled and carries the v47 fast-path lag (a new gap name waits up to 5 scans
≈ 5 min to enter). On the 5 sessions where `mr_candidates` overlaps, live published **16**
triggered rows vs the replay's **28** — so **trade count is optimistic ~1.75×**.

Geometry on shared names reproduces closely (SOLV rr 2.14 vs live 2.28, risk 0.515 vs 0.512;
COIN 1.23 vs 1.34, 2.387 vs 2.372), and 27 of 28 replayed names were in that day's `gap_leaders`.
So the universe and the arming are right; the **sampling rate** is what differs.
**Per-trade R is the trustworthy figure; haircutting the total gives ~+7.5 R as a conservative floor.**

## 8. Known modelling differences (stated, not patched)

* **ATR14.** Live `calcATR14` takes the last 14 TRs from a Schwab 1-month daily pull, which
  **includes the forming current-day candle**. The replay uses the 14 sessions strictly before
  (validated convention, no look-ahead). Live ATR runs slightly larger on gap days, shifting
  stretch arming.
* **Split vs raw adjustment.** Stages 1–2 fetch split-adjusted; the pre-existing 07-14..07-23 bars
  on disk are raw. No splits among the traded names in this window.
* **NBBO reconstruction** ignores round-lot/odd-lot and quote-condition rules, so it can run a
  shade tight on odd-lot-quoting names — i.e. costs slightly understated.
* **Free-BP rail** not modelled (peak 5 concurrent).

## 9. Files

| file | role |
|---|---|
| `live3wk_stage1_daily.py` | universe daily fetch + loose candidates (`--no-fetch` to rebuild gates only) |
| `live3wk_stage2_minute.py` | 1-min bars for candidates |
| `live3wk_stage3_mr.py` | MR replay, v54 gates (`--price-lo` / `--no-sector-gate` / `--out` for attribution) |
| `live3wk_stage4_ticks.py` | NBBO reconstruction + spread rails (`--in` to price a variant) |
| `live3wk_stage5_bp.py` | BP-constrained ledger (`--bp` / `--risk`) |
| `live3wk_bp_ledger.csv` | per-trade entry/exit clock times, size, status, P&L |
| `live3wk_stage3_gf.py` | gap-fail replay — **out of scope**, kept but not part of this book |
| `live3wk_auto_book.csv` | **the 33 trades the automation would have sent** |
| `attr_v5*.csv` | the four attribution variants |

Reproduce: `python live3wk_stage1_daily.py && python live3wk_stage2_minute.py &&
python live3wk_stage3_mr.py && python live3wk_stage4_ticks.py`
(stages 1–2 are resumable; add `--no-fetch` to stage 1 when only a gate changed).

---

## 10. CORRECTION (2026-08-04, late): which spread statistic the AUTO gate sees

**A claim made earlier this session was wrong and is retracted here.** On finding that the
widget's `spread_at_detect` (e.g. DD 1.10, JXN 1.72 on 2026-08-04) far exceeded the *median*
reconstructed NBBO for the same minute, I concluded the widget's live quote was per-venue and
systematically inflated — the same defect found in the historical API.

**That was a bad test.** It compared a point-in-time sample against a minute median. Rebuilt as a
range check, 4 of 6 samples sit INSIDE the minute's true NBBO range:

| sym | widget | NBBO min | med | p90 | max | inside range? |
|---|---|---|---|---|---|---|
| WGS | 2.050 | 0.100 | 0.420 | 1.210 | 1.540 | no (+33%) |
| JXN | 1.720 | 0.430 | 0.860 | 1.720 | 1.730 | **yes** |
| DD | 1.100 | 0.090 | 0.350 | 1.450 | 1.580 | **yes** |
| WLK | 1.120 | 0.020 | 0.150 | 0.820 | 1.030 | no (+9%) |
| ULS | 0.230 | 0.030 | 0.160 | 0.200 | 0.310 | **yes** |
| PLTR | 0.010 | 0.000 | 0.010 | 0.040 | 0.080 | **yes** |

The two misses exceed the widest reconstructed NBBO by 33% and 9%, inside what this
reconstruction's known tightness (no round-lot/odd-lot or quote-condition rules) explains. The
widget's quote comes from the **Schwab** streamer, not Alpaca, and is a legitimate instantaneous
NBBO reading.

### The real issue, which survives the correction

Stage 4 evaluates the AUTO gate on the **median** NBBO over the fire minute (chosen so a single
stub print could not decide a send — correct for measuring COST). The widget evaluates it on
**one instantaneous quote at the moment of the cross**, and a live cross happens during fast
movement, i.e. when the book is at its widest. On these samples the instantaneous reading runs
~2.5x the minute median. **The replay therefore judged the gate on a friendlier spread than the
live system will ever see.**

Sensitivity, same 55 engine fills, cost model held at median NBBO:

| spread stat at fire | sent | netR/trade | total netR |
|---|---|---|---|
| median (as published above) | 32 | +0.442 | +14.14 |
| p75 | 29 | +0.489 | +14.18 |
| **p90 (closest to live)** | **22** | **+0.583** | **+12.82** |
| max (worst case) | 14 | +1.107 | +15.50 |

**The headline is robust.** Trade count falls from 32 to 14 across the range while total netR
stays in +12.8..+15.5 — a stricter gate selects better tickets and per-trade R rises to
compensate. The AUTO rail is discriminating, not arbitrarily rejecting.

**Revised live expectation: about two-thirds the replay's trade count (~22 rather than 33 over
three weeks), at higher R per trade, for a similar total.** Quote the total, not the count.
