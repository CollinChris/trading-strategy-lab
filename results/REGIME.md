# Regime filters — learned from the journal, validated walk-forward

Generated 2026-12-05 · 60 sessions (2026-09-11 → 2026-12-04) ·
**walk-forward:** first 20 sessions train-only, then blocks of 5 sessions scored by a
model trained on every session before them · **40 out-of-sample sessions** · decision rule:
keep a trade when its predicted expected value is positive (classifiers: P(win)·avg_win +
(1−P(win))·avg_loss with averages from the training fold; regressors: predicted P&L) ·
"random same-size" = mean expectancy of 2,000 random subsets with the same trade count.

**No regime edge found.** Filtered OOS expectancy $-3.80/trade, 75th percentile vs random same-size selection — the conditions at entry do not predict which of these trades pay, out of sample.

## Models

| model | OOS trades | kept | exp./trade, all | exp./trade, kept | PF all → kept | random same-size | pctile vs random |
|---|---|---|---|---|---|---|---|
| Gradient boosting → P&L directly | 3038 | 254 (8%) | $-7.04 | $-3.80 | 0.77 → 0.84 | $-7.14 | 75 |
| Ridge regression → P&L directly | 3038 | 573 (19%) | $-7.04 | $+4.03 | 0.77 → 1.12 | $-7.04 | 100 |
| Gradient boosting → P(win) → EV | 3038 | 375 (12%) | $-7.04 | $+1.42 | 0.77 → 1.03 | $-7.02 | 98 |
| Logistic regression → P(win) → EV | 3038 | 233 (8%) | $-7.04 | $+25.41 | 0.77 → 1.50 | $-7.16 | 100 |

![OOS cumulative P&L with vs without the filter](regime_oos.png)

*Read the curves with care: a filtered line holds fewer trades, so its total shrinks
mechanically even under random selection. The fair comparison is expectancy per
trade against the "random same-size" column, not the gap between the curves.*

## Calibration — does a higher predicted EV actually pay? (Gradient boosting → P&L directly)

| predicted-EV quintile | trades | mean predicted EV | actual exp./trade | win rate |
|---|---|---|---|---|
| 1 (lowest) | 608 | $-39.65 | $-13.73 | 37% |
| 2 | 607 | $-25.74 | $-3.76 | 38% |
| 3 | 608 | $-18.99 | $-3.19 | 37% |
| 4 | 607 | $-8.99 | $-7.38 | 40% |
| 5 (highest) | 608 | $+1.55 | $-7.13 | 41% |

A filter is only as good as this table is monotonic. If the top quintile does not
out-earn the bottom one out of sample, the model has learned to rank trades by
something other than what pays.

## Per strategy — Gradient boosting → P&L directly filter, out-of-sample only

| strategy | OOS trades | kept | exp./trade, all | exp./trade, kept | PF all → kept | P&L all → kept | random same-size | pctile vs random |
|---|---|---|---|---|---|---|---|---|
| Gap & Go | 5 | 1 (20%) ⚠ | $-60.90 | $-321.42 | 0.44 → 0.00 | $-304.48 → $-321.42 | $-62.98 | 0 |
| Opening Range Breakout | 337 | 21 (6%) | $-7.67 | $+32.47 | 0.88 → 1.45 | $-2,586.07 → $+681.95 | $-7.64 | 88 |
| VWAP Pullback | 444 | 3 (1%) ⚠ | $-1.31 | $+129.02 | 0.97 → ∞ | $-580.91 → $+387.05 | $-1.91 | 98 |
| EMA 9/20 Crossover | 382 | 14 (4%) | $-9.22 | $-1.01 | 0.67 → 0.96 | $-3,522.49 → $-14.14 | $-9.82 | 74 |
| RSI(2) Reversion | 724 | 167 (23%) | $-7.24 | $-7.03 | 0.46 → 0.55 | $-5,242.16 → $-1,173.23 | $-7.30 | 56 |
| News Momentum | 25 | 1 (4%) ⚠ | $+13.07 | $-92.16 | 1.40 → 0.00 | $+326.69 → $-92.16 | $+12.77 | 4 |
| Squeeze Breakout | 257 | 7 (3%) ⚠ | $-7.89 | $+2.87 | 0.72 → 1.09 | $-2,028.72 → $+20.07 | $-7.74 | 71 |
| High-Break ATR Trail | 300 | 1 (0%) ⚠ | $-4.49 | $+131.47 | 0.89 → ∞ | $-1,348.19 → $+131.47 | $-7.38 | 95 |
| AR Forecast | 564 | 39 (7%) | $-10.82 | $-15.01 | 0.59 → 0.45 | $-6,102.89 → $-585.33 | $-11.25 | 31 |
| **All strategies** | 3038 | 254 (8%) | $-7.04 | $-3.80 | 0.77 → 0.84 | $-21,389.22 → $-965.74 | $-7.14 | 75 |

⚠ = fewer than 10 kept trades; noise, not evidence. "pctile vs random" is where
the filtered expectancy lands among 2,000 random subsets of the same size (≥95 = the selection
is doing something chance rarely does).

## Long vs short — side policies, out-of-sample only (Gradient boosting → P&L directly)

| book | trades | exp./trade | profit factor | P&L | pctile vs random same-size |
|---|---|---|---|---|---|
| Unfiltered, both sides | 3038 | $-7.04 | 0.77 | $-21,389.22 | — |
| Long only (unfiltered) | 1490 | $-12.97 | 0.60 | $-19,331.50 | 0 |
| Short only (unfiltered) | 1548 | $-1.33 | 0.95 | $-2,057.72 | 100 |
| Filter on every trade (`_regime` variants) | 254 | $-3.80 | 0.84 | $-965.74 | 74 |
| Live policy: shorts unfiltered, longs only when EV > 0, orb exempt | 1798 | $-4.47 | 0.86 | $-8,031.04 | 97 |

The live paper scanner runs the last row (`long_gate="regime"`). "Long only" /
"Short only" answer whether one side alone carries the losses; the live policy
is only worth keeping if it beats the unfiltered book *and* sits well above
random same-size selection. Unlike the paper journal, these are backtest fills.

## Fold by fold — Gradient boosting → P&L directly

| fold | test sessions | train sessions | trades | kept | exp./trade, all | exp./trade, kept |
|---|---|---|---|---|---|---|
| 1 | 2026-10-09 → 2026-10-15 | 20 | 382 | 26 | $+4.08 | $-4.93 |
| 2 | 2026-10-16 → 2026-10-22 | 25 | 381 | 28 | $-10.37 | $-20.14 |
| 3 | 2026-10-23 → 2026-10-29 | 30 | 362 | 12 | $-20.62 | $+0.55 |
| 4 | 2026-10-30 → 2026-11-05 | 35 | 395 | 29 | $-2.07 | $-17.43 |
| 5 | 2026-11-06 → 2026-11-12 | 40 | 399 | 30 | $-15.91 | $-18.43 |
| 6 | 2026-11-13 → 2026-11-19 | 45 | 379 | 71 | $+8.19 | $+24.30 |
| 7 | 2026-11-20 → 2026-11-27 | 50 | 346 | 34 | $-1.02 | $-24.50 |
| 8 | 2026-11-30 → 2026-12-04 | 55 | 394 | 24 | $-18.07 | $-4.77 |

## What the filter looks at

Permutation importance measured on the decision that matters: how much OOS
filtered expectancy falls when one feature is shuffled in the test fold.

| feature | OOS expectancy drop when shuffled |
|---|---|
| mkt_realized_vol_pct | $+3.91 |
| mkt_range_pos | $+2.44 |
| aligned_spy_pct | $+2.22 |
| mkt_atr_pct | $+1.71 |
| aligned_dist_vwap_pct | $+0.90 |
| weekday_num | $+0.72 |
| mkt_spy_change_pct | $+0.27 |
| mkt_dist_vwap_pct | $+0.23 |

Features prefixed `aligned_` are signed by trade direction (a short's SPY move is
negated), so one pooled model can treat "long in a rising tape" and "short in a
falling tape" as the same regime.


## Descriptive rules (in-sample, for reading — not evidence)

Depth-2 decision trees per strategy on the full window, so the filter's opinion is
legible. `weights: [losers, winners]` per leaf. These were fit on all sessions and
prove nothing; the walk-forward tables above are the evidence.

**Opening Range Breakout**

```
|--- mkt_trend_slope_pct <= -0.32
|   |--- aligned_dist_vwap_pct <= 1.03
|   |   |--- weights: [1.00, 15.00] class: 1
|   |--- aligned_dist_vwap_pct >  1.03
|   |   |--- weights: [7.00, 13.00] class: 1
|--- mkt_trend_slope_pct >  -0.32
|   |--- aligned_range_pos <= -0.19
|   |   |--- weights: [8.00, 15.00] class: 1
|   |--- aligned_range_pos >  -0.19
|   |   |--- weights: [276.00, 165.00] class: 0
```

**VWAP Pullback**

```
|--- aligned_spy_pct <= 1.06
|   |--- mkt_autocorr_1 <= 0.05
|   |   |--- weights: [298.00, 142.00] class: 0
|   |--- mkt_autocorr_1 >  0.05
|   |   |--- weights: [126.00, 104.00] class: 0
|--- aligned_spy_pct >  1.06
|   |--- weights: [5.00, 16.00] class: 1
```

**EMA 9/20 Crossover**

```
|--- mkt_range_pos <= 0.13
|   |--- mkt_trend_slope_pct <= -0.02
|   |   |--- weights: [4.00, 11.00] class: 1
|   |--- mkt_trend_slope_pct >  -0.02
|   |   |--- weights: [18.00, 9.00] class: 0
|--- mkt_range_pos >  0.13
|   |--- aligned_change_open_pct <= 0.43
|   |   |--- weights: [221.00, 86.00] class: 0
|   |--- aligned_change_open_pct >  0.43
|   |   |--- weights: [214.00, 48.00] class: 0
```

**RSI(2) Reversion**

```
|--- mkt_realized_vol_pct <= 1.86
|   |--- mkt_atr_pct <= 0.16
|   |   |--- weights: [145.00, 40.00] class: 0
|   |--- mkt_atr_pct >  0.16
|   |   |--- weights: [278.00, 153.00] class: 0
|--- mkt_realized_vol_pct >  1.86
|   |--- mkt_spy_change_pct <= -0.43
|   |   |--- weights: [40.00, 77.00] class: 1
|   |--- mkt_spy_change_pct >  -0.43
|   |   |--- weights: [198.00, 165.00] class: 0
```

**News Momentum**

```
|--- aligned_dist_vwap_pct <= 0.44
|   |--- weights: [13.00, 3.00] class: 0
|--- aligned_dist_vwap_pct >  0.44
|   |--- weights: [10.00, 17.00] class: 1
```

**Squeeze Breakout**

```
|--- aligned_dist_vwap_pct <= 2.28
|   |--- aligned_spy_pct <= -0.12
|   |   |--- weights: [66.00, 46.00] class: 0
|   |--- aligned_spy_pct >  -0.12
|   |   |--- weights: [197.00, 71.00] class: 0
|--- aligned_dist_vwap_pct >  2.28
|   |--- weights: [4.00, 11.00] class: 1
```

**High-Break ATR Trail**

```
|--- mkt_range_pos <= 0.93
|   |--- aligned_spy_pct <= 0.34
|   |   |--- weights: [110.00, 56.00] class: 0
|   |--- aligned_spy_pct >  0.34
|   |   |--- weights: [64.00, 70.00] class: 1
|--- mkt_range_pos >  0.93
|   |--- hour_et <= 12.96
|   |   |--- weights: [88.00, 40.00] class: 0
|   |--- hour_et >  12.96
|   |   |--- weights: [22.00, 1.00] class: 0
```

**AR Forecast**

```
|--- mkt_atr_pct <= 0.50
|   |--- mkt_rel_volume <= 0.69
|   |   |--- weights: [104.00, 71.00] class: 0
|   |--- mkt_rel_volume >  0.69
|   |   |--- weights: [93.00, 24.00] class: 0
|--- mkt_atr_pct >  0.50
|   |--- mkt_dist_vwap_pct <= -0.44
|   |   |--- weights: [74.00, 93.00] class: 1
|   |--- mkt_dist_vwap_pct >  -0.44
|   |   |--- weights: [187.00, 129.00] class: 0
```


## The live filter

`regime_model.joblib` — Gradient boosting → P&L directly, fitted on all 60 sessions
(4567 trades). The paper scanner scores every base-strategy signal with it and
places a second order tagged `<strategy>_regime` only when predicted EV > 0, so
`paper_journal.csv` accumulates a live filtered-vs-unfiltered comparison; every journal row also
carries `regime_ev`, the filter's verdict at entry. Re-fitted each Saturday as the window rolls.

## How to read this honestly

- Every OOS number comes from a model that never saw the session it scored.
- A filter can only *remove* trades. If the entries have no edge in any regime,
  the best it can do is lose less — the "PF all → kept" column shows whether it
  found a subset that actually pays.
- With ~40 OOS sessions in one market regime, "gate met" here means *earned a
  paper-trading test*, not "trade it".
