# Lab review — is anything beating the market?

Generated 2026-12-02 · 1800 settled paper trades over 68 sessions (2026-08-24 → 2026-12-01) · 1800 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 19 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 434 | $+0.76 | $-16.57 | $-33.69 to $-0.23 | loses beyond the market |
| high_break_trail | 319 | $-2.25 | $-21.81 | $-37.45 to $-8.04 | loses beyond the market |
| vwap_pullback | 316 | $+1.91 | $-13.60 | $-23.23 to $-4.37 | loses beyond the market |
| ar_forecast | 310 | $-0.93 | $-18.59 | $-30.07 to $-6.81 | loses beyond the market |
| rsi2_reversion | 214 | $-3.82 | $-16.40 | $-27.91 to $-4.99 | loses beyond the market |
| ema_crossover | 95 | $-1.17 | $-13.27 | $-28.33 to $+2.29 | no evidence of edge |
| squeeze_breakout | 62 | $-6.25 | $-7.01 | $-24.93 to $+11.34 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 14 | $+65.66 | $-27.47 | $-83.19 to $+31.14 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| long | 902 | $-20.18 | $-27.84 | $-36.97 to $-18.59 | loses beyond the market |
| short | 898 | $+17.97 | $-7.42 | $-14.64 to $-0.13 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 251 | $-8.24 | $-40.48 | $-63.31 to $-16.80 | loses beyond the market |
| NVDA | 236 | $+14.05 | $-15.35 | $-36.78 to $+2.90 | no evidence of edge |
| TSLA | 220 | $-8.60 | $-24.39 | $-35.92 to $-12.89 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 103 | $-3.43 | $-36.62 | $-50.10 to $-23.34 | loses beyond the market |
| AMZN | 101 | $-9.08 | $-11.70 | $-27.36 to $+4.21 | no evidence of edge |
| LLY | 96 | $+5.67 | $+6.08 | $-7.94 to $+20.15 | no evidence of edge |
| JPM | 95 | $+8.87 | $-4.09 | $-13.72 to $+6.74 | no evidence of edge |
| UNH | 92 | $+16.92 | $+11.24 | $-17.30 to $+43.20 | no evidence of edge |
| WMT | 91 | $-0.81 | $+1.05 | $-13.80 to $+16.70 | no evidence of edge |
| XOM | 89 | $+18.45 | $+19.66 | $+5.93 to $+33.98 | promising (needs more trades) |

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
| ORB, paper | 434 | $-16.57 | $-32.65 to $-0.22 | loses beyond the market |
| ORB, backtest | 499 | $-20.84 | $-31.48 to $-10.10 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
