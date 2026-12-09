# Lab review — is anything beating the market?

Generated 2026-12-09 · 1965 settled paper trades over 74 sessions (2026-08-24 → 2026-12-09) · 1965 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 12 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 476 | $-1.47 | $-17.63 | $-33.02 to $-2.77 | loses beyond the market |
| high_break_trail | 349 | $-5.36 | $-22.47 | $-35.91 to $-8.86 | loses beyond the market |
| vwap_pullback | 346 | $-0.43 | $-15.13 | $-24.33 to $-6.48 | loses beyond the market |
| ar_forecast | 338 | $-2.95 | $-20.14 | $-30.74 to $-8.87 | loses beyond the market |
| rsi2_reversion | 235 | $-3.77 | $-15.91 | $-26.45 to $-5.40 | loses beyond the market |
| ema_crossover | 99 | $-1.67 | $-13.73 | $-28.62 to $+1.00 | no evidence of edge |
| squeeze_breakout | 71 | $-6.77 | $-7.38 | $-23.24 to $+8.27 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 15 | $+49.16 | $-36.55 | $-91.48 to $+23.10 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 987 | $+14.89 | $-8.20 | $-14.59 to $-1.43 | loses beyond the market |
| long | 978 | $-21.28 | $-28.96 | $-37.79 to $-20.10 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 270 | $-12.77 | $-43.36 | $-64.58 to $-20.85 | loses beyond the market |
| NVDA | 255 | $+9.89 | $-16.06 | $-36.63 to $+0.90 | no evidence of edge |
| TSLA | 238 | $-7.92 | $-24.16 | $-34.87 to $-13.52 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 118 | $-11.05 | $-39.37 | $-51.94 to $-26.86 | loses beyond the market |
| AMZN | 117 | $-6.45 | $-11.40 | $-24.80 to $+2.98 | no evidence of edge |
| JPM | 114 | $+4.79 | $-6.47 | $-15.91 to $+3.22 | no evidence of edge |
| LLY | 109 | $-0.79 | $+0.49 | $-12.47 to $+14.05 | no evidence of edge |
| UNH | 108 | $+15.74 | $+9.66 | $-15.71 to $+36.24 | no evidence of edge |
| WMT | 107 | $-4.58 | $-3.46 | $-17.20 to $+10.48 | no evidence of edge |
| XOM | 103 | $+17.03 | $+18.10 | $+5.31 to $+30.65 | **beats the market** |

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
| ORB, paper | 476 | $-17.63 | $-33.16 to $-2.28 | loses beyond the market |
| ORB, backtest | 500 | $-21.35 | $-31.86 to $-10.90 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
