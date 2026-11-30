# Lab review — is anything beating the market?

Generated 2026-11-30 · 1766 settled paper trades over 67 sessions (2026-08-24 → 2026-11-30) · 1766 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 21 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 427 | $+0.78 | $-16.63 | $-32.97 to $-0.12 | loses beyond the market |
| high_break_trail | 315 | $-2.58 | $-22.35 | $-37.18 to $-8.48 | loses beyond the market |
| vwap_pullback | 307 | $+1.07 | $-14.58 | $-24.71 to $-4.80 | loses beyond the market |
| ar_forecast | 305 | $-1.13 | $-18.41 | $-29.85 to $-6.66 | loses beyond the market |
| rsi2_reversion | 211 | $-3.81 | $-16.62 | $-27.78 to $-5.10 | loses beyond the market |
| ema_crossover | 94 | $-2.74 | $-15.04 | $-30.32 to $+0.47 | no evidence of edge |
| squeeze_breakout | 59 | $-6.44 | $-7.40 | $-26.13 to $+11.36 | no evidence of edge |
| news_momentum | 35 | $-46.26 | $-57.21 | $-150.82 to $+13.10 | no evidence of edge |
| gap_and_go | 13 | $+80.43 | $-24.67 | $-84.46 to $+38.86 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 885 | $-20.61 | $-27.88 | $-37.27 to $-18.76 | loses beyond the market |
| short | 881 | $+17.85 | $-8.22 | $-15.49 to $-0.96 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 249 | $-7.84 | $-40.15 | $-62.45 to $-17.68 | loses beyond the market |
| NVDA | 231 | $+16.69 | $-13.57 | $-36.45 to $+5.94 | no evidence of edge |
| TSLA | 217 | $-9.19 | $-24.02 | $-35.96 to $-12.50 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 99 | $-4.80 | $-39.12 | $-52.87 to $-24.94 | loses beyond the market |
| AMZN | 98 | $-13.74 | $-15.28 | $-30.50 to $+0.81 | no evidence of edge |
| LLY | 92 | $+1.40 | $+1.47 | $-12.00 to $+15.54 | no evidence of edge |
| JPM | 91 | $+10.68 | $-2.71 | $-13.07 to $+8.18 | no evidence of edge |
| UNH | 89 | $+18.63 | $+12.35 | $-16.86 to $+44.82 | no evidence of edge |
| WMT | 88 | $-2.38 | $-0.61 | $-16.68 to $+14.94 | no evidence of edge |
| XOM | 86 | $+17.60 | $+18.77 | $+4.19 to $+34.30 | promising (needs more trades) |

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
| ORB, paper | 427 | $-16.63 | $-33.06 to $-0.34 | loses beyond the market |
| ORB, backtest | 499 | $-20.84 | $-31.48 to $-10.10 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
