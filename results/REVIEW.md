# Lab review — is anything beating the market?

Generated 2026-12-11 · 2027 settled paper trades over 75 sessions (2026-08-24 → 2026-12-10) · 2027 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 10 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 493 | $-0.11 | $-18.08 | $-32.54 to $-3.47 | loses beyond the market |
| high_break_trail | 362 | $-3.52 | $-22.62 | $-35.85 to $-9.75 | loses beyond the market |
| vwap_pullback | 361 | $+0.93 | $-15.53 | $-23.99 to $-7.14 | loses beyond the market |
| ar_forecast | 344 | $-2.94 | $-19.76 | $-29.66 to $-8.71 | loses beyond the market |
| rsi2_reversion | 240 | $-3.34 | $-15.28 | $-25.47 to $-4.68 | loses beyond the market |
| ema_crossover | 101 | $-2.73 | $-14.66 | $-29.13 to $+0.13 | no evidence of edge |
| squeeze_breakout | 74 | $-5.61 | $-7.01 | $-22.34 to $+7.86 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1030 | $+17.83 | $-8.87 | $-15.25 to $-2.34 | loses beyond the market |
| long | 997 | $-22.59 | $-28.85 | $-37.58 to $-20.04 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 276 | $-12.41 | $-45.17 | $-66.74 to $-23.84 | loses beyond the market |
| NVDA | 260 | $+10.02 | $-18.22 | $-38.65 to $-1.44 | loses beyond the market |
| TSLA | 245 | $-6.33 | $-22.26 | $-33.44 to $-11.51 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 125 | $-7.46 | $-37.91 | $-49.45 to $-26.08 | loses beyond the market |
| AMZN | 124 | $+0.60 | $-10.75 | $-23.55 to $+2.66 | no evidence of edge |
| JPM | 121 | $+7.32 | $-5.45 | $-14.66 to $+4.02 | no evidence of edge |
| UNH | 115 | $+15.98 | $+9.61 | $-13.15 to $+35.23 | no evidence of edge |
| LLY | 114 | $-0.02 | $+0.26 | $-12.37 to $+13.32 | no evidence of edge |
| WMT | 112 | $-6.12 | $-5.92 | $-19.34 to $+7.93 | no evidence of edge |
| XOM | 109 | $+15.60 | $+16.20 | $+3.70 to $+28.56 | **beats the market** |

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
| ORB, paper | 493 | $-18.08 | $-33.07 to $-3.94 | loses beyond the market |
| ORB, backtest | 500 | $-21.35 | $-31.86 to $-10.90 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
