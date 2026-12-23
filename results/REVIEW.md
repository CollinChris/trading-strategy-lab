# Lab review — is anything beating the market?

Generated 2026-12-23 · 2303 settled paper trades over 84 sessions (2026-08-24 → 2026-12-23) · 2303 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 562 | $-2.45 | $-19.07 | $-32.85 to $-5.70 | loses beyond the market |
| vwap_pullback | 425 | $+2.41 | $-13.38 | $-21.13 to $-5.54 | loses beyond the market |
| high_break_trail | 410 | $-5.40 | $-22.98 | $-35.11 to $-10.92 | loses beyond the market |
| ar_forecast | 379 | $-3.79 | $-20.79 | $-30.69 to $-10.89 | loses beyond the market |
| rsi2_reversion | 276 | $-2.48 | $-12.45 | $-21.67 to $-2.84 | loses beyond the market |
| ema_crossover | 116 | $-2.55 | $-14.62 | $-27.63 to $-1.58 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1168 | $+13.93 | $-9.37 | $-15.01 to $-3.24 | loses beyond the market |
| long | 1135 | $-19.62 | $-27.39 | $-35.13 to $-19.99 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 305 | $-13.81 | $-46.44 | $-65.78 to $-26.28 | loses beyond the market |
| NVDA | 293 | $+11.11 | $-13.33 | $-31.52 to $+1.98 | no evidence of edge |
| TSLA | 274 | $-7.93 | $-23.11 | $-32.86 to $-12.59 | loses beyond the market |
| AMZN | 154 | $-3.49 | $-13.13 | $-24.39 to $-2.48 | loses beyond the market |
| CAT | 154 | $-7.17 | $-30.73 | $-41.08 to $-20.23 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-35.71 to $-5.79 | loses beyond the market |
| JPM | 150 | $+6.84 | $-8.55 | $-16.59 to $+0.11 | no evidence of edge |
| MSTR | 143 | $+3.95 | $-30.67 | $-61.72 to $-0.79 | loses beyond the market |
| UNH | 140 | $+14.31 | $+6.79 | $-13.05 to $+28.82 | no evidence of edge |
| LLY | 137 | $-5.09 | $-5.14 | $-16.31 to $+6.11 | no evidence of edge |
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
| ORB, paper | 562 | $-19.07 | $-32.53 to $-5.70 | loses beyond the market |
| ORB, backtest | 502 | $-20.38 | $-30.68 to $-9.55 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
