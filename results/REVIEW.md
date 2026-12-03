# Lab review — is anything beating the market?

Generated 2026-12-03 · 1831 settled paper trades over 70 sessions (2026-08-24 → 2026-12-03) · 1831 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 18 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 444 | $-0.51 | $-17.35 | $-33.40 to $-1.16 | loses beyond the market |
| high_break_trail | 323 | $-1.80 | $-21.31 | $-35.40 to $-7.95 | loses beyond the market |
| vwap_pullback | 323 | $+0.82 | $-14.58 | $-24.16 to $-5.59 | loses beyond the market |
| ar_forecast | 318 | $-1.96 | $-19.69 | $-31.00 to $-8.28 | loses beyond the market |
| rsi2_reversion | 215 | $-3.61 | $-16.05 | $-27.60 to $-4.47 | loses beyond the market |
| ema_crossover | 95 | $-1.17 | $-13.27 | $-28.33 to $+2.29 | no evidence of edge |
| squeeze_breakout | 62 | $-6.25 | $-7.01 | $-24.93 to $+11.34 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 15 | $+49.16 | $-36.55 | $-91.48 to $+23.10 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 922 | $-20.53 | $-28.41 | $-37.42 to $-19.50 | loses beyond the market |
| short | 909 | $+17.19 | $-7.74 | $-14.91 to $-0.49 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 255 | $-10.05 | $-42.18 | $-64.00 to $-20.16 | loses beyond the market |
| NVDA | 240 | $+11.61 | $-16.81 | $-38.99 to $+1.80 | no evidence of edge |
| TSLA | 223 | $-7.42 | $-23.65 | $-34.93 to $-12.04 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 105 | $-5.44 | $-38.25 | $-52.21 to $-24.51 | loses beyond the market |
| AMZN | 104 | $-8.14 | $-10.41 | $-25.83 to $+5.14 | no evidence of edge |
| LLY | 98 | $+4.80 | $+5.21 | $-8.40 to $+19.26 | no evidence of edge |
| JPM | 97 | $+7.50 | $-5.45 | $-15.85 to $+5.06 | no evidence of edge |
| UNH | 97 | $+16.07 | $+10.07 | $-17.32 to $+39.38 | no evidence of edge |
| WMT | 94 | $-3.28 | $-1.52 | $-17.11 to $+13.67 | no evidence of edge |
| XOM | 92 | $+19.08 | $+20.25 | $+6.92 to $+34.26 | promising (needs more trades) |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1105 | $-7.35 | $-11.49 | $-13.00 to $-9.98 | loses beyond the market |
| ar_forecast | 745 | $-9.71 | $-12.89 | $-15.92 to $-9.85 | loses beyond the market |
| vwap_pullback | 687 | $-6.12 | $-13.01 | $-18.28 to $-7.89 | loses beyond the market |
| ema_crossover | 620 | $-10.10 | $-14.70 | $-18.09 to $-10.99 | loses beyond the market |
| orb | 499 | $-10.88 | $-20.84 | $-31.05 to $-10.64 | loses beyond the market |
| high_break_trail | 449 | $-9.13 | $-23.57 | $-31.35 to $-15.50 | loses beyond the market |
| squeeze_breakout | 399 | $-12.01 | $-15.45 | $-19.71 to $-10.84 | loses beyond the market |
| news_momentum | 41 | $+11.46 | $+15.27 | $-8.85 to $+42.65 | no evidence of edge |
| gap_and_go | 5 | $-60.90 | $-12.68 | $-81.19 to $+71.55 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 444 | $-17.35 | $-33.78 to $-1.65 | loses beyond the market |
| ORB, backtest | 499 | $-20.84 | $-31.48 to $-10.10 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
