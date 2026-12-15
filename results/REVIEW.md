# Lab review — is anything beating the market?

Generated 2026-12-15 · 2131 settled paper trades over 78 sessions (2026-08-24 → 2026-12-15) · 2131 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 6 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 519 | $-1.85 | $-19.13 | $-33.49 to $-5.39 | loses beyond the market |
| vwap_pullback | 384 | $+0.65 | $-14.88 | $-23.12 to $-6.74 | loses beyond the market |
| high_break_trail | 378 | $-3.63 | $-23.49 | $-36.66 to $-11.11 | loses beyond the market |
| ar_forecast | 362 | $-3.37 | $-21.28 | $-31.01 to $-10.92 | loses beyond the market |
| rsi2_reversion | 250 | $-3.65 | $-14.78 | $-25.23 to $-4.95 | loses beyond the market |
| ema_crossover | 106 | $-2.62 | $-15.48 | $-29.83 to $-1.23 | loses beyond the market |
| squeeze_breakout | 80 | $-4.56 | $-5.58 | $-20.08 to $+9.06 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1106 | $+17.18 | $-9.83 | $-15.86 to $-3.67 | loses beyond the market |
| long | 1025 | $-23.92 | $-29.14 | $-37.48 to $-20.72 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 286 | $-12.96 | $-48.14 | $-69.01 to $-26.80 | loses beyond the market |
| NVDA | 274 | $+9.78 | $-16.65 | $-35.61 to $-0.07 | loses beyond the market |
| TSLA | 254 | $-6.98 | $-22.96 | $-33.12 to $-12.38 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| CAT | 136 | $-8.90 | $-35.17 | $-46.21 to $-23.49 | loses beyond the market |
| AMZN | 134 | $-2.00 | $-11.86 | $-24.20 to $+1.16 | no evidence of edge |
| PLTR | 133 | $-21.04 | $-24.23 | $-42.42 to $-6.27 | loses beyond the market |
| JPM | 130 | $+6.57 | $-9.15 | $-18.44 to $+0.32 | no evidence of edge |
| UNH | 125 | $+13.72 | $+6.85 | $-14.92 to $+31.54 | no evidence of edge |
| LLY | 124 | $-3.24 | $-2.74 | $-14.29 to $+9.83 | no evidence of edge |
| WMT | 122 | $-4.61 | $-4.97 | $-17.60 to $+7.87 | no evidence of edge |
| XOM | 120 | $+15.15 | $+15.25 | $+3.38 to $+27.04 | **beats the market** |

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
| ORB, paper | 519 | $-19.13 | $-33.20 to $-5.47 | loses beyond the market |
| ORB, backtest | 503 | $-22.02 | $-32.44 to $-11.73 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
