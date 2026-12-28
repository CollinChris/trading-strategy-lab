# Lab review — is anything beating the market?

Generated 2026-12-28 · 2354 settled paper trades over 86 sessions (2026-08-24 → 2026-12-28) · 2354 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 577 | $-2.61 | $-18.89 | $-32.13 to $-6.28 | loses beyond the market |
| vwap_pullback | 436 | $+2.32 | $-13.11 | $-20.94 to $-5.87 | loses beyond the market |
| high_break_trail | 420 | $-5.07 | $-22.57 | $-34.56 to $-11.63 | loses beyond the market |
| ar_forecast | 382 | $-3.17 | $-20.28 | $-29.88 to $-10.26 | loses beyond the market |
| rsi2_reversion | 284 | $-1.03 | $-11.39 | $-20.93 to $-1.75 | loses beyond the market |
| ema_crossover | 117 | $-2.68 | $-14.63 | $-27.93 to $-1.59 | loses beyond the market |
| squeeze_breakout | 84 | $-4.69 | $-5.96 | $-20.01 to $+7.97 | no evidence of edge |
| news_momentum | 37 | $-45.07 | $-56.20 | $-144.02 to $+10.10 | no evidence of edge |
| gap_and_go | 17 | $+55.59 | $-44.13 | $-95.41 to $+11.79 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1178 | $+13.65 | $-9.35 | $-15.28 to $-3.31 | loses beyond the market |
| long | 1176 | $-18.40 | $-26.45 | $-33.78 to $-19.07 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 310 | $-13.35 | $-45.91 | $-65.75 to $-25.40 | loses beyond the market |
| NVDA | 299 | $+12.04 | $-12.80 | $-31.23 to $+2.87 | no evidence of edge |
| TSLA | 279 | $-7.84 | $-22.99 | $-32.91 to $-13.17 | loses beyond the market |
| CAT | 160 | $-5.12 | $-28.46 | $-38.87 to $-18.14 | loses beyond the market |
| AMZN | 158 | $-3.94 | $-12.42 | $-23.13 to $-1.69 | loses beyond the market |
| JPM | 155 | $+6.97 | $-8.12 | $-15.86 to $+0.41 | no evidence of edge |
| AMD | 150 | $-16.20 | $-20.93 | $-35.75 to $-5.56 | loses beyond the market |
| UNH | 144 | $+13.55 | $+6.09 | $-13.33 to $+27.50 | no evidence of edge |
| MSTR | 143 | $+3.95 | $-30.67 | $-59.49 to $+0.81 | no evidence of edge |
| LLY | 142 | $-5.40 | $-5.52 | $-15.99 to $+5.72 | no evidence of edge |
| WMT | 142 | $-5.99 | $-6.89 | $-18.02 to $+4.89 | no evidence of edge |
| XOM | 139 | $+13.39 | $+12.70 | $+2.27 to $+23.20 | **beats the market** |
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
| ORB, paper | 577 | $-18.89 | $-31.63 to $-5.60 | loses beyond the market |
| ORB, backtest | 501 | $-21.14 | $-31.77 to $-10.40 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
