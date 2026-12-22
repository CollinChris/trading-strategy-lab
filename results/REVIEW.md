# Lab review — is anything beating the market?

Generated 2026-12-22 · 2290 settled paper trades over 83 sessions (2026-08-24 → 2026-12-22) · 2290 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 560 | $-1.76 | $-18.52 | $-32.14 to $-5.53 | loses beyond the market |
| vwap_pullback | 418 | $+2.63 | $-13.24 | $-21.08 to $-5.46 | loses beyond the market |
| high_break_trail | 409 | $-5.26 | $-23.05 | $-35.31 to $-11.12 | loses beyond the market |
| ar_forecast | 377 | $-3.32 | $-20.50 | $-30.49 to $-10.33 | loses beyond the market |
| rsi2_reversion | 276 | $-2.48 | $-12.45 | $-21.67 to $-2.84 | loses beyond the market |
| ema_crossover | 115 | $-2.44 | $-14.55 | $-27.87 to $-1.12 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1159 | $+14.80 | $-8.84 | $-14.74 to $-2.68 | loses beyond the market |
| long | 1131 | $-19.82 | $-27.52 | $-35.17 to $-19.85 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 302 | $-12.30 | $-45.45 | $-65.47 to $-24.53 | loses beyond the market |
| NVDA | 292 | $+10.75 | $-13.68 | $-31.48 to $+1.24 | no evidence of edge |
| TSLA | 271 | $-6.84 | $-22.34 | $-32.43 to $-11.94 | loses beyond the market |
| CAT | 153 | $-7.81 | $-31.16 | $-41.95 to $-20.42 | loses beyond the market |
| AMZN | 152 | $-3.52 | $-13.57 | $-24.46 to $-2.59 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-35.71 to $-5.79 | loses beyond the market |
| JPM | 149 | $+7.25 | $-8.41 | $-16.45 to $+0.02 | no evidence of edge |
| MSTR | 143 | $+3.95 | $-30.67 | $-61.72 to $-0.79 | loses beyond the market |
| UNH | 139 | $+14.73 | $+7.29 | $-12.87 to $+30.45 | no evidence of edge |
| LLY | 136 | $-5.01 | $-5.01 | $-16.81 to $+6.47 | no evidence of edge |
| WMT | 136 | $-6.00 | $-7.02 | $-19.03 to $+4.77 | no evidence of edge |
| XOM | 134 | $+14.38 | $+13.89 | $+3.56 to $+24.91 | **beats the market** |
| PLTR | 133 | $-21.04 | $-24.23 | $-40.86 to $-6.61 | loses beyond the market |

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
| ORB, paper | 560 | $-18.52 | $-32.10 to $-5.26 | loses beyond the market |
| ORB, backtest | 502 | $-20.38 | $-30.68 to $-9.55 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
