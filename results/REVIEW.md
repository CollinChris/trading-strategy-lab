# Lab review — is anything beating the market?

Generated 2026-12-21 · 2257 settled paper trades over 82 sessions (2026-08-24 → 2026-12-21) · 2257 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 550 | $-1.55 | $-18.64 | $-31.66 to $-5.08 | loses beyond the market |
| vwap_pullback | 410 | $+2.45 | $-13.58 | $-21.76 to $-5.89 | loses beyond the market |
| high_break_trail | 403 | $-4.90 | $-23.04 | $-35.66 to $-10.81 | loses beyond the market |
| ar_forecast | 374 | $-3.40 | $-20.68 | $-30.33 to $-10.33 | loses beyond the market |
| rsi2_reversion | 271 | $-2.46 | $-12.59 | $-21.97 to $-3.24 | loses beyond the market |
| ema_crossover | 114 | $-2.00 | $-14.21 | $-27.06 to $-0.98 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1145 | $+15.17 | $-8.78 | $-14.65 to $-2.70 | loses beyond the market |
| long | 1112 | $-20.11 | $-27.89 | $-35.72 to $-20.37 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 298 | $-12.52 | $-46.09 | $-66.24 to $-25.53 | loses beyond the market |
| NVDA | 289 | $+11.69 | $-13.06 | $-31.55 to $+2.30 | no evidence of edge |
| TSLA | 268 | $-7.55 | $-23.04 | $-33.27 to $-12.96 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| AMZN | 149 | $-4.04 | $-14.19 | $-25.21 to $-2.67 | loses beyond the market |
| CAT | 149 | $-7.90 | $-31.99 | $-42.94 to $-20.71 | loses beyond the market |
| JPM | 145 | $+7.62 | $-8.37 | $-16.97 to $+0.27 | no evidence of edge |
| MSTR | 143 | $+3.95 | $-30.67 | $-61.72 to $-0.79 | loses beyond the market |
| UNH | 136 | $+14.85 | $+7.10 | $-13.37 to $+30.78 | no evidence of edge |
| LLY | 133 | $-4.85 | $-4.91 | $-16.52 to $+6.99 | no evidence of edge |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.36 to $-6.81 | loses beyond the market |
| WMT | 133 | $-4.96 | $-5.98 | $-17.84 to $+6.20 | no evidence of edge |
| XOM | 131 | $+15.27 | $+14.81 | $+3.61 to $+26.19 | **beats the market** |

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
| ORB, paper | 550 | $-18.64 | $-32.46 to $-5.20 | loses beyond the market |
| ORB, backtest | 502 | $-20.38 | $-30.68 to $-9.55 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
