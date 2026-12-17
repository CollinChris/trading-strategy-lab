# Lab review — is anything beating the market?

Generated 2026-12-17 · 2171 settled paper trades over 80 sessions (2026-08-24 → 2026-12-17) · 2171 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 4 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 528 | $-2.67 | $-17.88 | $-31.44 to $-3.57 | loses beyond the market |
| vwap_pullback | 394 | $+0.91 | $-14.91 | $-22.93 to $-6.98 | loses beyond the market |
| high_break_trail | 387 | $-5.62 | $-23.55 | $-36.16 to $-11.22 | loses beyond the market |
| ar_forecast | 367 | $-4.14 | $-20.77 | $-31.00 to $-10.51 | loses beyond the market |
| rsi2_reversion | 254 | $-4.49 | $-15.27 | $-25.40 to $-5.29 | loses beyond the market |
| ema_crossover | 108 | $-3.15 | $-16.03 | $-29.87 to $-2.10 | loses beyond the market |
| squeeze_breakout | 81 | $-4.09 | $-5.28 | $-19.81 to $+8.80 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1125 | $+15.65 | $-8.97 | $-14.85 to $-3.05 | loses beyond the market |
| long | 1046 | $-23.73 | $-29.37 | $-37.59 to $-21.23 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 289 | $-13.30 | $-45.56 | $-65.52 to $-23.37 | loses beyond the market |
| NVDA | 278 | $+8.44 | $-16.15 | $-34.82 to $-0.40 | loses beyond the market |
| TSLA | 260 | $-8.08 | $-22.75 | $-32.62 to $-12.24 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| AMZN | 140 | $-4.29 | $-12.75 | $-24.69 to $-0.99 | loses beyond the market |
| CAT | 140 | $-9.20 | $-31.61 | $-42.76 to $-19.84 | loses beyond the market |
| JPM | 134 | $+7.54 | $-8.48 | $-17.38 to $+0.92 | no evidence of edge |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.27 to $-5.99 | loses beyond the market |
| LLY | 128 | $-4.69 | $-4.99 | $-17.02 to $+6.77 | no evidence of edge |
| UNH | 128 | $+12.30 | $+4.62 | $-16.23 to $+29.67 | no evidence of edge |
| WMT | 125 | $-5.63 | $-6.31 | $-18.62 to $+6.37 | no evidence of edge |
| XOM | 123 | $+13.45 | $+13.71 | $+2.12 to $+25.40 | **beats the market** |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1095 | $-6.64 | $-11.34 | $-12.83 to $-9.90 | loses beyond the market |
| ar_forecast | 802 | $-8.79 | $-13.70 | $-16.61 to $-10.80 | loses beyond the market |
| vwap_pullback | 697 | $-8.35 | $-15.50 | $-20.90 to $-10.37 | loses beyond the market |
| ema_crossover | 593 | $-9.88 | $-15.00 | $-18.48 to $-11.31 | loses beyond the market |
| orb | 503 | $-11.38 | $-22.02 | $-33.02 to $-11.46 | loses beyond the market |
| high_break_trail | 455 | $-8.57 | $-23.98 | $-31.85 to $-15.92 | loses beyond the market |
| squeeze_breakout | 395 | $-9.04 | $-13.17 | $-18.02 to $-8.40 | loses beyond the market |
| news_momentum | 36 | $+20.67 | $+20.15 | $-4.97 to $+48.59 | no evidence of edge |
| gap_and_go | 5 | $+114.86 | $-53.81 | $-163.49 to $+56.05 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 528 | $-17.88 | $-32.03 to $-3.70 | loses beyond the market |
| ORB, backtest | 503 | $-22.02 | $-32.44 to $-11.73 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
