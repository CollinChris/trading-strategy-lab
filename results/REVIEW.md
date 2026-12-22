# Lab review — is anything beating the market?

Generated 2026-12-22 · 2265 settled paper trades over 83 sessions (2026-08-24 → 2026-12-22) · 2265 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 551 | $-1.67 | $-18.71 | $-32.19 to $-5.72 | loses beyond the market |
| vwap_pullback | 413 | $+2.62 | $-13.39 | $-21.16 to $-5.50 | loses beyond the market |
| high_break_trail | 404 | $-5.04 | $-23.14 | $-35.49 to $-10.91 | loses beyond the market |
| ar_forecast | 375 | $-3.64 | $-20.78 | $-30.88 to $-10.17 | loses beyond the market |
| rsi2_reversion | 272 | $-2.84 | $-12.92 | $-22.77 to $-3.06 | loses beyond the market |
| ema_crossover | 115 | $-2.44 | $-14.55 | $-27.87 to $-1.12 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1149 | $+15.09 | $-8.81 | $-14.75 to $-2.69 | loses beyond the market |
| long | 1116 | $-20.29 | $-27.99 | $-35.63 to $-20.63 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 300 | $-12.15 | $-45.66 | $-65.76 to $-25.09 | loses beyond the market |
| NVDA | 291 | $+11.06 | $-13.36 | $-32.04 to $+2.52 | no evidence of edge |
| TSLA | 268 | $-7.55 | $-23.04 | $-33.27 to $-12.96 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| CAT | 150 | $-8.20 | $-32.13 | $-42.95 to $-21.28 | loses beyond the market |
| AMZN | 149 | $-4.04 | $-14.19 | $-25.11 to $-2.75 | loses beyond the market |
| JPM | 146 | $+7.10 | $-8.69 | $-17.27 to $-0.30 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-61.72 to $-0.79 | loses beyond the market |
| UNH | 136 | $+14.85 | $+7.10 | $-13.37 to $+30.78 | no evidence of edge |
| LLY | 134 | $-5.17 | $-5.24 | $-16.54 to $+6.76 | no evidence of edge |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.36 to $-6.81 | loses beyond the market |
| WMT | 133 | $-4.96 | $-5.98 | $-17.84 to $+6.20 | no evidence of edge |
| XOM | 132 | $+14.67 | $+14.24 | $+3.35 to $+25.28 | **beats the market** |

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
| ORB, paper | 551 | $-18.71 | $-32.05 to $-5.76 | loses beyond the market |
| ORB, backtest | 502 | $-20.38 | $-30.68 to $-9.55 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
