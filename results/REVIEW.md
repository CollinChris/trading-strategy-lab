# Lab review — is anything beating the market?

Generated 2026-12-18 · 2199 settled paper trades over 81 sessions (2026-08-24 → 2026-12-18) · 2199 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 3 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 537 | $-1.31 | $-17.79 | $-31.54 to $-3.92 | loses beyond the market |
| vwap_pullback | 401 | $+1.44 | $-14.66 | $-22.59 to $-6.99 | loses beyond the market |
| high_break_trail | 393 | $-4.98 | $-23.52 | $-36.13 to $-11.41 | loses beyond the market |
| ar_forecast | 368 | $-3.82 | $-20.56 | $-30.42 to $-10.19 | loses beyond the market |
| rsi2_reversion | 256 | $-4.68 | $-15.31 | $-24.75 to $-5.69 | loses beyond the market |
| ema_crossover | 109 | $-2.44 | $-15.26 | $-28.89 to $-1.52 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1128 | $+15.33 | $-9.06 | $-15.16 to $-2.67 | loses beyond the market |
| long | 1071 | $-21.70 | $-28.76 | $-36.58 to $-20.79 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 291 | $-12.40 | $-45.47 | $-66.13 to $-24.27 | loses beyond the market |
| NVDA | 282 | $+9.55 | $-15.43 | $-35.13 to $+0.34 | no evidence of edge |
| TSLA | 262 | $-8.47 | $-23.51 | $-33.68 to $-13.04 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| CAT | 144 | $-8.40 | $-32.95 | $-44.12 to $-21.71 | loses beyond the market |
| AMZN | 143 | $-3.30 | $-12.55 | $-24.09 to $-1.10 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.23 to $-0.24 | loses beyond the market |
| JPM | 137 | $+8.49 | $-8.21 | $-17.18 to $+0.74 | no evidence of edge |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.27 to $-5.99 | loses beyond the market |
| UNH | 131 | $+14.57 | $+6.09 | $-13.86 to $+28.76 | no evidence of edge |
| LLY | 130 | $-5.64 | $-5.63 | $-17.29 to $+6.49 | no evidence of edge |
| WMT | 128 | $-3.77 | $-4.66 | $-17.30 to $+7.75 | no evidence of edge |
| XOM | 125 | $+13.32 | $+13.34 | $+2.14 to $+24.76 | **beats the market** |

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
| ORB, paper | 537 | $-17.79 | $-31.20 to $-4.16 | loses beyond the market |
| ORB, backtest | 503 | $-22.02 | $-32.44 to $-11.73 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
