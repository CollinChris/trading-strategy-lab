# Lab review — is anything beating the market?

Generated 2026-12-10 · 1996 settled paper trades over 74 sessions (2026-08-24 → 2026-12-09) · 1996 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 11 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 483 | $-1.82 | $-17.40 | $-31.81 to $-1.69 | loses beyond the market |
| vwap_pullback | 355 | $-0.70 | $-15.31 | $-24.18 to $-6.75 | loses beyond the market |
| high_break_trail | 354 | $-4.81 | $-22.32 | $-36.60 to $-9.15 | loses beyond the market |
| ar_forecast | 342 | $-3.08 | $-19.86 | $-30.43 to $-9.14 | loses beyond the market |
| rsi2_reversion | 238 | $-3.70 | $-15.67 | $-26.01 to $-5.21 | loses beyond the market |
| ema_crossover | 101 | $-2.73 | $-14.66 | $-29.13 to $+0.13 | no evidence of edge |
| squeeze_breakout | 72 | $-5.68 | $-6.52 | $-21.71 to $+9.11 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 15 | $+49.16 | $-36.55 | $-91.48 to $+23.10 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1001 | $+15.83 | $-7.91 | $-14.38 to $-1.36 | loses beyond the market |
| long | 995 | $-22.26 | $-28.96 | $-37.52 to $-20.75 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 273 | $-14.17 | $-43.37 | $-64.92 to $-21.04 | loses beyond the market |
| NVDA | 257 | $+9.00 | $-16.01 | $-36.33 to $+0.96 | no evidence of edge |
| TSLA | 242 | $-4.84 | $-22.74 | $-33.53 to $-11.68 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 122 | $-12.02 | $-37.95 | $-50.18 to $-25.98 | loses beyond the market |
| AMZN | 120 | $-2.90 | $-10.78 | $-23.91 to $+3.44 | no evidence of edge |
| JPM | 117 | $+5.75 | $-5.94 | $-15.33 to $+3.88 | no evidence of edge |
| UNH | 112 | $+13.42 | $+8.82 | $-14.68 to $+35.79 | no evidence of edge |
| LLY | 111 | $-2.55 | $-0.86 | $-14.07 to $+12.61 | no evidence of edge |
| WMT | 110 | $-5.41 | $-4.75 | $-18.07 to $+9.38 | no evidence of edge |
| XOM | 106 | $+15.06 | $+16.17 | $+3.53 to $+27.88 | **beats the market** |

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
| ORB, paper | 483 | $-17.40 | $-32.37 to $-2.78 | loses beyond the market |
| ORB, backtest | 500 | $-21.35 | $-31.86 to $-10.90 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
