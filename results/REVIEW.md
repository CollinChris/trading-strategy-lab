# Lab review — is anything beating the market?

Generated 2026-12-30 · 2417 settled paper trades over 88 sessions (2026-08-24 → 2026-12-30) · 2417 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 589 | $-2.12 | $-18.34 | $-31.38 to $-5.82 | loses beyond the market |
| vwap_pullback | 452 | $+2.42 | $-12.76 | $-20.15 to $-5.46 | loses beyond the market |
| high_break_trail | 428 | $-4.95 | $-22.29 | $-33.89 to $-10.88 | loses beyond the market |
| ar_forecast | 390 | $-3.27 | $-20.09 | $-29.88 to $-10.52 | loses beyond the market |
| rsi2_reversion | 292 | $-1.35 | $-11.49 | $-20.84 to $-2.04 | loses beyond the market |
| ema_crossover | 124 | $-1.96 | $-13.33 | $-24.93 to $-1.19 | loses beyond the market |
| squeeze_breakout | 88 | $-5.62 | $-6.93 | $-20.43 to $+6.44 | no evidence of edge |
| news_momentum | 37 | $-45.07 | $-56.20 | $-144.02 to $+10.10 | no evidence of edge |
| gap_and_go | 17 | $+55.59 | $-44.13 | $-95.41 to $+11.79 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 1217 | $-17.51 | $-25.62 | $-32.94 to $-18.52 | loses beyond the market |
| short | 1200 | $+13.25 | $-9.35 | $-15.42 to $-3.15 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 317 | $-13.95 | $-45.69 | $-65.31 to $-26.44 | loses beyond the market |
| NVDA | 306 | $+13.58 | $-11.50 | $-29.35 to $+2.85 | no evidence of edge |
| TSLA | 285 | $-8.23 | $-23.11 | $-32.86 to $-13.70 | loses beyond the market |
| CAT | 166 | $-5.89 | $-28.26 | $-38.11 to $-17.89 | loses beyond the market |
| AMZN | 164 | $-4.03 | $-12.87 | $-22.98 to $-2.23 | loses beyond the market |
| JPM | 160 | $+6.73 | $-8.07 | $-15.68 to $-0.31 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-35.75 to $-5.56 | loses beyond the market |
| UNH | 150 | $+14.10 | $+6.57 | $-12.18 to $+26.34 | no evidence of edge |
| WMT | 149 | $-5.52 | $-6.28 | $-16.82 to $+4.89 | no evidence of edge |
| LLY | 148 | $-4.54 | $-4.85 | $-15.79 to $+5.85 | no evidence of edge |
| XOM | 146 | $+12.38 | $+11.66 | $+1.47 to $+21.40 | **beats the market** |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.23 to $+0.21 | no evidence of edge |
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
| ORB, paper | 589 | $-18.34 | $-30.72 to $-6.20 | loses beyond the market |
| ORB, backtest | 501 | $-21.14 | $-31.77 to $-10.40 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
