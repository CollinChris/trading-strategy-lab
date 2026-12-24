# Lab review — is anything beating the market?

Generated 2026-12-24 · 2324 settled paper trades over 84 sessions (2026-08-24 → 2026-12-23) · 2324 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 567 | $-2.47 | $-18.93 | $-32.10 to $-5.67 | loses beyond the market |
| vwap_pullback | 427 | $+2.33 | $-13.42 | $-21.09 to $-5.91 | loses beyond the market |
| high_break_trail | 415 | $-4.98 | $-22.67 | $-34.51 to $-10.90 | loses beyond the market |
| ar_forecast | 380 | $-3.03 | $-20.29 | $-29.82 to $-9.82 | loses beyond the market |
| rsi2_reversion | 283 | $-1.06 | $-11.45 | $-20.68 to $-1.73 | loses beyond the market |
| ema_crossover | 117 | $-2.68 | $-14.63 | $-27.93 to $-1.59 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1173 | $+13.69 | $-9.39 | $-15.39 to $-3.07 | loses beyond the market |
| long | 1151 | $-18.51 | $-26.69 | $-34.39 to $-19.26 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 307 | $-13.14 | $-45.99 | $-66.31 to $-26.01 | loses beyond the market |
| NVDA | 295 | $+13.02 | $-12.02 | $-30.15 to $+2.99 | no evidence of edge |
| TSLA | 276 | $-7.83 | $-23.05 | $-33.05 to $-13.04 | loses beyond the market |
| CAT | 157 | $-5.29 | $-29.11 | $-39.77 to $-18.23 | loses beyond the market |
| AMZN | 156 | $-4.30 | $-12.92 | $-23.28 to $-2.14 | loses beyond the market |
| JPM | 152 | $+6.86 | $-8.48 | $-16.50 to $-0.09 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-35.75 to $-5.56 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-61.72 to $-0.79 | loses beyond the market |
| UNH | 141 | $+13.74 | $+6.17 | $-14.21 to $+28.09 | no evidence of edge |
| WMT | 139 | $-6.47 | $-7.39 | $-19.13 to $+4.50 | no evidence of edge |
| LLY | 138 | $-5.10 | $-5.31 | $-16.28 to $+5.94 | no evidence of edge |
| XOM | 137 | $+13.88 | $+13.19 | $+2.84 to $+24.09 | **beats the market** |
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
| ORB, paper | 567 | $-18.93 | $-31.85 to $-5.45 | loses beyond the market |
| ORB, backtest | 502 | $-20.38 | $-30.68 to $-9.55 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
