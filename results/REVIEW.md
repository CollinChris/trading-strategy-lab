# Lab review — is anything beating the market?

Generated 2026-12-03 · 1860 settled paper trades over 70 sessions (2026-08-24 → 2026-12-03) · 1860 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 18 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 452 | $-1.58 | $-18.70 | $-34.32 to $-2.76 | loses beyond the market |
| high_break_trail | 331 | $-3.65 | $-23.06 | $-38.43 to $-9.42 | loses beyond the market |
| vwap_pullback | 326 | $+0.55 | $-14.88 | $-24.40 to $-5.42 | loses beyond the market |
| ar_forecast | 324 | $-2.00 | $-19.64 | $-30.61 to $-8.81 | loses beyond the market |
| rsi2_reversion | 219 | $-4.55 | $-16.95 | $-28.40 to $-5.38 | loses beyond the market |
| ema_crossover | 95 | $-1.17 | $-13.27 | $-28.33 to $+2.29 | no evidence of edge |
| squeeze_breakout | 62 | $-6.25 | $-7.01 | $-24.93 to $+11.34 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 15 | $+49.16 | $-36.55 | $-91.48 to $+23.10 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 946 | $-21.47 | $-29.79 | $-38.95 to $-21.10 | loses beyond the market |
| short | 914 | $+17.03 | $-7.71 | $-14.68 to $-0.56 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 259 | $-13.58 | $-45.87 | $-67.88 to $-23.53 | loses beyond the market |
| NVDA | 243 | $+11.15 | $-17.56 | $-39.13 to $+0.95 | no evidence of edge |
| TSLA | 226 | $-7.13 | $-23.78 | $-34.71 to $-12.22 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 108 | $-6.26 | $-39.15 | $-52.69 to $-26.04 | loses beyond the market |
| AMZN | 107 | $-8.39 | $-10.58 | $-25.58 to $+4.85 | no evidence of edge |
| LLY | 101 | $+3.41 | $+4.29 | $-9.04 to $+18.30 | no evidence of edge |
| JPM | 100 | $+6.95 | $-5.57 | $-15.23 to $+4.55 | no evidence of edge |
| UNH | 99 | $+14.14 | $+8.02 | $-18.49 to $+38.08 | no evidence of edge |
| WMT | 97 | $-3.63 | $-2.08 | $-17.13 to $+12.87 | no evidence of edge |
| XOM | 94 | $+19.41 | $+20.55 | $+7.44 to $+34.36 | promising (needs more trades) |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1105 | $-7.35 | $-11.49 | $-13.00 to $-9.98 | loses beyond the market |
| ar_forecast | 745 | $-9.71 | $-12.89 | $-15.92 to $-9.85 | loses beyond the market |
| vwap_pullback | 687 | $-6.12 | $-13.01 | $-18.28 to $-7.89 | loses beyond the market |
| ema_crossover | 620 | $-10.10 | $-14.70 | $-18.09 to $-10.99 | loses beyond the market |
| orb | 499 | $-10.88 | $-20.84 | $-31.05 to $-10.64 | loses beyond the market |
| high_break_trail | 449 | $-9.13 | $-23.57 | $-31.35 to $-15.50 | loses beyond the market |
| squeeze_breakout | 399 | $-12.01 | $-15.45 | $-19.71 to $-10.84 | loses beyond the market |
| news_momentum | 41 | $+11.46 | $+15.27 | $-8.85 to $+42.65 | no evidence of edge |
| gap_and_go | 5 | $-60.90 | $-12.68 | $-81.19 to $+71.55 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 452 | $-18.70 | $-34.89 to $-3.09 | loses beyond the market |
| ORB, backtest | 499 | $-20.84 | $-31.48 to $-10.10 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
