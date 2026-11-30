# Lab review — is anything beating the market?

Generated 2026-11-30 · 1732 settled paper trades over 67 sessions (2026-08-24 → 2026-11-30) · 1732 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 21 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 420 | $+2.49 | $-15.68 | $-32.60 to $+1.09 | no evidence of edge |
| high_break_trail | 307 | $-1.48 | $-21.52 | $-36.99 to $-6.92 | loses beyond the market |
| ar_forecast | 302 | $-1.01 | $-18.14 | $-29.68 to $-6.53 | loses beyond the market |
| vwap_pullback | 299 | $+2.57 | $-13.51 | $-23.53 to $-3.59 | loses beyond the market |
| rsi2_reversion | 209 | $-3.40 | $-16.23 | $-27.92 to $-4.23 | loses beyond the market |
| ema_crossover | 90 | $-3.10 | $-13.77 | $-28.92 to $+1.69 | no evidence of edge |
| squeeze_breakout | 58 | $-7.17 | $-8.66 | $-27.89 to $+10.10 | no evidence of edge |
| news_momentum | 34 | $-52.02 | $-61.79 | $-154.73 to $+10.49 | no evidence of edge |
| gap_and_go | 13 | $+80.43 | $-24.67 | $-84.46 to $+38.86 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 871 | $-20.85 | $-27.47 | $-37.22 to $-18.09 | loses beyond the market |
| short | 861 | $+19.84 | $-7.36 | $-14.90 to $+0.34 | no evidence of edge |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 245 | $-7.15 | $-40.85 | $-63.52 to $-18.28 | loses beyond the market |
| NVDA | 226 | $+16.26 | $-13.58 | $-36.13 to $+4.92 | no evidence of edge |
| TSLA | 215 | $-8.15 | $-23.58 | $-35.24 to $-11.99 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 95 | $-2.68 | $-35.44 | $-49.14 to $-21.83 | loses beyond the market |
| AMZN | 94 | $-14.01 | $-13.85 | $-29.78 to $+2.49 | no evidence of edge |
| LLY | 89 | $+5.07 | $+4.68 | $-9.27 to $+18.68 | no evidence of edge |
| JPM | 88 | $+12.12 | $-2.76 | $-13.46 to $+8.59 | no evidence of edge |
| UNH | 86 | $+21.14 | $+14.22 | $-16.42 to $+48.79 | no evidence of edge |
| WMT | 85 | $+0.68 | $+2.35 | $-14.18 to $+17.96 | no evidence of edge |
| XOM | 83 | $+19.25 | $+20.51 | $+5.30 to $+35.81 | promising (needs more trades) |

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
| ORB, paper | 420 | $-15.68 | $-32.27 to $+0.79 | no evidence of edge |
| ORB, backtest | 499 | $-20.84 | $-31.48 to $-10.10 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
