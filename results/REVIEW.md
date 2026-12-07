# Lab review — is anything beating the market?

Generated 2026-12-07 · 1927 settled paper trades over 72 sessions (2026-08-24 → 2026-12-07) · 1927 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 14 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 468 | $-0.16 | $-17.11 | $-32.53 to $-1.38 | loses beyond the market |
| high_break_trail | 342 | $-4.00 | $-22.21 | $-36.29 to $-9.11 | loses beyond the market |
| vwap_pullback | 338 | $-0.41 | $-15.38 | $-24.38 to $-6.58 | loses beyond the market |
| ar_forecast | 332 | $-1.75 | $-19.67 | $-30.59 to $-8.51 | loses beyond the market |
| rsi2_reversion | 229 | $-4.14 | $-16.61 | $-27.58 to $-5.89 | loses beyond the market |
| ema_crossover | 97 | $-1.22 | $-13.98 | $-28.91 to $+0.83 | no evidence of edge |
| squeeze_breakout | 70 | $-6.07 | $-6.71 | $-22.25 to $+9.26 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 15 | $+49.16 | $-36.55 | $-91.48 to $+23.10 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 964 | $-21.49 | $-29.09 | $-38.12 to $-20.33 | loses beyond the market |
| short | 963 | $+16.82 | $-7.73 | $-14.37 to $-1.15 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 264 | $-10.31 | $-42.01 | $-63.85 to $-19.02 | loses beyond the market |
| NVDA | 251 | $+10.27 | $-17.19 | $-36.96 to $-0.15 | loses beyond the market |
| TSLA | 234 | $-7.07 | $-24.36 | $-35.85 to $-13.67 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 115 | $-8.37 | $-38.35 | $-51.13 to $-25.56 | loses beyond the market |
| AMZN | 113 | $-7.25 | $-11.03 | $-24.57 to $+3.52 | no evidence of edge |
| LLY | 108 | $-1.40 | $-0.33 | $-13.06 to $+13.25 | no evidence of edge |
| JPM | 107 | $+7.92 | $-4.62 | $-13.85 to $+4.85 | no evidence of edge |
| UNH | 105 | $+16.34 | $+9.45 | $-16.53 to $+37.93 | no evidence of edge |
| WMT | 105 | $-4.01 | $-2.80 | $-16.45 to $+11.25 | no evidence of edge |
| XOM | 99 | $+17.53 | $+18.75 | $+5.62 to $+32.16 | promising (needs more trades) |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1096 | $-7.61 | $-11.91 | $-13.42 to $-10.40 | loses beyond the market |
| ar_forecast | 775 | $-9.75 | $-13.70 | $-16.81 to $-10.68 | loses beyond the market |
| vwap_pullback | 691 | $-6.80 | $-13.74 | $-19.05 to $-8.23 | loses beyond the market |
| ema_crossover | 611 | $-9.51 | $-14.27 | $-17.90 to $-10.68 | loses beyond the market |
| orb | 500 | $-12.00 | $-21.35 | $-31.54 to $-10.61 | loses beyond the market |
| high_break_trail | 451 | $-10.50 | $-24.43 | $-32.36 to $-16.72 | loses beyond the market |
| squeeze_breakout | 395 | $-10.62 | $-13.85 | $-18.20 to $-9.03 | loses beyond the market |
| news_momentum | 43 | $+11.55 | $+15.56 | $-7.41 to $+41.86 | no evidence of edge |
| gap_and_go | 5 | $-60.90 | $-14.28 | $-84.11 to $+70.28 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 468 | $-17.11 | $-32.63 to $-1.67 | loses beyond the market |
| ORB, backtest | 500 | $-21.35 | $-31.86 to $-10.90 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
