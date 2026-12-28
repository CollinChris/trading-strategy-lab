# Lab review — is anything beating the market?

Generated 2026-12-28 · 2384 settled paper trades over 86 sessions (2026-08-24 → 2026-12-28) · 2384 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 582 | $-2.25 | $-18.62 | $-31.20 to $-5.98 | loses beyond the market |
| vwap_pullback | 443 | $+2.76 | $-12.77 | $-20.33 to $-5.53 | loses beyond the market |
| high_break_trail | 423 | $-5.02 | $-22.53 | $-34.65 to $-11.53 | loses beyond the market |
| ar_forecast | 385 | $-2.93 | $-20.23 | $-30.25 to $-10.23 | loses beyond the market |
| rsi2_reversion | 289 | $-1.35 | $-11.56 | $-20.72 to $-2.39 | loses beyond the market |
| ema_crossover | 122 | $-2.04 | $-13.75 | $-25.68 to $-1.32 | loses beyond the market |
| squeeze_breakout | 86 | $-4.58 | $-5.87 | $-19.37 to $+7.78 | no evidence of edge |
| news_momentum | 37 | $-45.07 | $-56.20 | $-144.02 to $+10.10 | no evidence of edge |
| gap_and_go | 17 | $+55.59 | $-44.13 | $-95.41 to $+11.79 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 1199 | $-17.52 | $-25.88 | $-33.00 to $-18.55 | loses beyond the market |
| short | 1185 | $+13.43 | $-9.40 | $-15.18 to $-3.45 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 312 | $-14.01 | $-46.25 | $-65.95 to $-26.13 | loses beyond the market |
| NVDA | 302 | $+13.37 | $-12.00 | $-29.60 to $+3.09 | no evidence of edge |
| TSLA | 281 | $-7.52 | $-22.83 | $-32.85 to $-12.57 | loses beyond the market |
| CAT | 163 | $-5.48 | $-28.62 | $-38.67 to $-18.34 | loses beyond the market |
| AMZN | 161 | $-3.44 | $-12.33 | $-23.31 to $-1.68 | loses beyond the market |
| JPM | 159 | $+6.81 | $-8.13 | $-15.95 to $-0.14 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-35.75 to $-5.56 | loses beyond the market |
| UNH | 147 | $+14.67 | $+7.10 | $-11.74 to $+27.96 | no evidence of edge |
| WMT | 146 | $-5.58 | $-6.41 | $-17.80 to $+4.50 | no evidence of edge |
| LLY | 145 | $-5.51 | $-5.86 | $-16.24 to $+5.19 | no evidence of edge |
| MSTR | 143 | $+3.95 | $-30.67 | $-61.40 to $+0.17 | no evidence of edge |
| XOM | 142 | $+12.93 | $+12.19 | $+1.94 to $+22.97 | **beats the market** |
| PLTR | 133 | $-21.04 | $-24.23 | $-40.86 to $-6.61 | loses beyond the market |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1099 | $-7.26 | $-11.88 | $-13.42 to $-10.42 | loses beyond the market |
| ar_forecast | 779 | $-8.25 | $-12.79 | $-15.69 to $-9.91 | loses beyond the market |
| vwap_pullback | 690 | $-3.25 | $-12.54 | $-17.79 to $-7.14 | loses beyond the market |
| ema_crossover | 569 | $-8.22 | $-13.92 | $-17.56 to $-10.15 | loses beyond the market |
| orb | 501 | $-8.93 | $-21.14 | $-31.59 to $-10.21 | loses beyond the market |
| high_break_trail | 457 | $-6.10 | $-22.65 | $-30.50 to $-14.66 | loses beyond the market |
| squeeze_breakout | 392 | $-7.35 | $-11.83 | $-16.74 to $-6.90 | loses beyond the market |
| news_momentum | 34 | $+17.58 | $+16.26 | $-10.02 to $+46.47 | no evidence of edge |
| gap_and_go | 7 | $+94.22 | $-44.13 | $-125.59 to $+37.64 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 582 | $-18.62 | $-31.50 to $-5.50 | loses beyond the market |
| ORB, backtest | 501 | $-21.14 | $-31.77 to $-10.40 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
