# Lab review — is anything beating the market?

Generated 2026-12-30 · 2451 settled paper trades over 88 sessions (2026-08-24 → 2026-12-30) · 2451 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 597 | $-1.26 | $-18.19 | $-31.02 to $-5.67 | loses beyond the market |
| vwap_pullback | 459 | $+2.95 | $-12.45 | $-19.93 to $-5.23 | loses beyond the market |
| high_break_trail | 437 | $-4.09 | $-22.12 | $-33.48 to $-11.07 | loses beyond the market |
| ar_forecast | 391 | $-3.32 | $-20.32 | $-29.82 to $-10.57 | loses beyond the market |
| rsi2_reversion | 297 | $-1.61 | $-11.21 | $-20.55 to $-2.55 | loses beyond the market |
| ema_crossover | 125 | $-2.10 | $-13.39 | $-25.22 to $-0.94 | loses beyond the market |
| squeeze_breakout | 91 | $-4.33 | $-6.21 | $-19.67 to $+6.33 | no evidence of edge |
| news_momentum | 37 | $-45.07 | $-56.20 | $-144.02 to $+10.10 | no evidence of edge |
| gap_and_go | 17 | $+55.59 | $-44.13 | $-95.41 to $+11.79 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1232 | $+13.84 | $-9.24 | $-14.82 to $-3.67 | loses beyond the market |
| long | 1219 | $-17.55 | $-25.59 | $-32.76 to $-18.61 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 320 | $-12.76 | $-44.93 | $-63.86 to $-25.27 | loses beyond the market |
| NVDA | 310 | $+13.79 | $-11.48 | $-28.77 to $+3.61 | no evidence of edge |
| TSLA | 288 | $-8.38 | $-23.98 | $-33.60 to $-14.50 | loses beyond the market |
| AMZN | 169 | $-3.46 | $-12.11 | $-22.11 to $-1.72 | loses beyond the market |
| CAT | 168 | $-4.94 | $-28.51 | $-38.88 to $-18.79 | loses beyond the market |
| JPM | 164 | $+7.32 | $-8.09 | $-15.55 to $-0.19 | loses beyond the market |
| UNH | 153 | $+14.87 | $+6.86 | $-11.28 to $+27.13 | no evidence of edge |
| WMT | 152 | $-4.96 | $-5.87 | $-16.44 to $+5.16 | no evidence of edge |
| LLY | 151 | $-3.80 | $-4.61 | $-14.86 to $+5.91 | no evidence of edge |
| AMD | 150 | $-16.20 | $-20.93 | $-35.20 to $-6.07 | loses beyond the market |
| XOM | 150 | $+12.04 | $+11.37 | $+1.79 to $+20.86 | **beats the market** |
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
| ORB, paper | 597 | $-18.19 | $-30.52 to $-6.01 | loses beyond the market |
| ORB, backtest | 501 | $-21.14 | $-31.77 to $-10.40 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
