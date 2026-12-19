# Lab review — is anything beating the market?

Generated 2026-12-19 · 2226 settled paper trades over 81 sessions (2026-08-24 → 2026-12-18) · 2226 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 2 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 543 | $-1.08 | $-18.41 | $-32.38 to $-4.92 | loses beyond the market |
| vwap_pullback | 404 | $+1.99 | $-14.03 | $-21.84 to $-6.27 | loses beyond the market |
| high_break_trail | 399 | $-4.51 | $-23.00 | $-35.29 to $-10.87 | loses beyond the market |
| ar_forecast | 371 | $-3.04 | $-20.34 | $-30.18 to $-9.97 | loses beyond the market |
| rsi2_reversion | 264 | $-4.32 | $-14.71 | $-24.26 to $-4.89 | loses beyond the market |
| ema_crossover | 110 | $-2.52 | $-15.23 | $-28.48 to $-1.79 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1131 | $+15.39 | $-8.87 | $-14.79 to $-3.01 | loses beyond the market |
| long | 1095 | $-20.59 | $-28.41 | $-36.42 to $-20.74 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 294 | $-11.53 | $-45.39 | $-65.24 to $-24.61 | loses beyond the market |
| NVDA | 285 | $+10.91 | $-14.13 | $-32.19 to $+1.69 | no evidence of edge |
| TSLA | 265 | $-8.86 | $-24.62 | $-34.51 to $-13.94 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| AMZN | 146 | $-2.92 | $-13.20 | $-24.21 to $-1.67 | loses beyond the market |
| CAT | 146 | $-8.53 | $-32.91 | $-43.91 to $-21.66 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.23 to $-0.24 | loses beyond the market |
| JPM | 140 | $+8.33 | $-8.52 | $-17.12 to $+0.37 | no evidence of edge |
| UNH | 134 | $+15.15 | $+7.30 | $-13.48 to $+30.87 | no evidence of edge |
| PLTR | 133 | $-21.04 | $-24.23 | $-40.94 to $-6.24 | loses beyond the market |
| LLY | 131 | $-5.43 | $-5.45 | $-17.08 to $+6.60 | no evidence of edge |
| WMT | 131 | $-4.21 | $-5.22 | $-17.29 to $+7.09 | no evidence of edge |
| XOM | 128 | $+14.80 | $+14.41 | $+3.23 to $+25.68 | **beats the market** |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1112 | $-7.31 | $-12.04 | $-13.62 to $-10.53 | loses beyond the market |
| ar_forecast | 809 | $-8.03 | $-12.59 | $-15.41 to $-9.73 | loses beyond the market |
| vwap_pullback | 692 | $-4.28 | $-12.52 | $-17.66 to $-7.12 | loses beyond the market |
| ema_crossover | 573 | $-8.67 | $-14.61 | $-18.45 to $-10.77 | loses beyond the market |
| orb | 502 | $-8.03 | $-20.38 | $-30.85 to $-9.86 | loses beyond the market |
| high_break_trail | 462 | $-7.54 | $-23.45 | $-31.69 to $-15.72 | loses beyond the market |
| squeeze_breakout | 394 | $-8.61 | $-12.33 | $-17.11 to $-7.50 | loses beyond the market |
| news_momentum | 37 | $+16.14 | $+14.12 | $-10.71 to $+42.18 | no evidence of edge |
| gap_and_go | 6 | $+109.14 | $-52.80 | $-144.43 to $+38.12 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 543 | $-18.41 | $-31.37 to $-4.86 | loses beyond the market |
| ORB, backtest | 502 | $-20.38 | $-30.68 to $-9.55 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
