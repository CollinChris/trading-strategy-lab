# Lab review — is anything beating the market?

Generated 2026-12-07 · 1897 settled paper trades over 72 sessions (2026-08-24 → 2026-12-07) · 1897 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 14 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 462 | $-1.18 | $-18.60 | $-34.38 to $-3.39 | loses beyond the market |
| high_break_trail | 337 | $-3.97 | $-22.99 | $-38.14 to $-9.02 | loses beyond the market |
| vwap_pullback | 333 | $-0.07 | $-15.36 | $-24.87 to $-6.18 | loses beyond the market |
| ar_forecast | 329 | $-1.81 | $-19.56 | $-30.59 to $-7.93 | loses beyond the market |
| rsi2_reversion | 224 | $-4.68 | $-17.23 | $-28.05 to $-5.77 | loses beyond the market |
| ema_crossover | 96 | $-0.72 | $-13.41 | $-28.51 to $+1.67 | no evidence of edge |
| squeeze_breakout | 65 | $-6.07 | $-7.06 | $-24.21 to $+10.05 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 15 | $+49.16 | $-36.55 | $-91.48 to $+23.10 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 957 | $-21.82 | $-29.91 | $-38.95 to $-21.13 | loses beyond the market |
| short | 940 | $+17.03 | $-7.87 | $-14.49 to $-0.83 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 262 | $-12.07 | $-44.72 | $-67.25 to $-21.88 | loses beyond the market |
| NVDA | 247 | $+11.12 | $-17.69 | $-38.25 to $+0.15 | no evidence of edge |
| TSLA | 230 | $-6.67 | $-23.81 | $-34.75 to $-12.83 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 113 | $-8.05 | $-38.55 | $-51.21 to $-25.49 | loses beyond the market |
| AMZN | 110 | $-7.84 | $-11.52 | $-26.02 to $+3.47 | no evidence of edge |
| LLY | 105 | $-0.56 | $+0.54 | $-13.31 to $+14.40 | no evidence of edge |
| JPM | 104 | $+7.73 | $-4.71 | $-14.67 to $+5.14 | no evidence of edge |
| UNH | 102 | $+15.57 | $+8.98 | $-17.95 to $+38.00 | no evidence of edge |
| WMT | 102 | $-6.38 | $-5.01 | $-19.11 to $+9.05 | no evidence of edge |
| XOM | 96 | $+19.00 | $+20.19 | $+7.24 to $+33.65 | promising (needs more trades) |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1096 | $-7.61 | $-11.91 | $-13.42 to $-10.40 | loses beyond the market |
| ar_forecast | 775 | $-9.75 | $-13.70 | $-16.81 to $-10.68 | loses beyond the market |
| vwap_pullback | 691 | $-6.80 | $-13.74 | $-19.05 to $-8.23 | loses beyond the market |
| ema_crossover | 611 | $-9.51 | $-14.27 | $-17.90 to $-10.68 | loses beyond the market |
| orb | 500 | $-12.00 | $-21.35 | $-31.54 to $-10.61 | loses beyond the market |
| high_break_trail | 451 | $-10.50 | $-24.43 | $-32.36 to $-16.72 | loses beyond the market |
| squeeze_breakout | 395 | $-10.62 | $-13.85 | $-18.20 to $-9.03 | loses beyond the market |
| news_momentum | 43 | $+11.55 | $+15.56 | $-7.41 to $+41.86 | no evidence of edge |
| gap_and_go | 5 | $-60.90 | $-14.28 | $-84.11 to $+70.28 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 462 | $-18.60 | $-34.03 to $-3.04 | loses beyond the market |
| ORB, backtest | 500 | $-21.35 | $-31.86 to $-10.90 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
