# Lab review — is anything beating the market?

Generated 2026-12-14 · 2060 settled paper trades over 76 sessions (2026-08-24 → 2026-12-11) · 2060 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 7 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 503 | $-2.04 | $-18.84 | $-33.48 to $-4.47 | loses beyond the market |
| vwap_pullback | 371 | $-0.28 | $-16.08 | $-24.52 to $-7.99 | loses beyond the market |
| high_break_trail | 367 | $-4.25 | $-23.04 | $-36.53 to $-10.01 | loses beyond the market |
| ar_forecast | 349 | $-3.60 | $-20.23 | $-30.41 to $-9.22 | loses beyond the market |
| rsi2_reversion | 241 | $-3.32 | $-14.92 | $-24.77 to $-4.52 | loses beyond the market |
| ema_crossover | 103 | $-2.19 | $-14.55 | $-28.70 to $-0.28 | loses beyond the market |
| squeeze_breakout | 74 | $-5.61 | $-7.01 | $-22.34 to $+7.86 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1049 | $+16.43 | $-9.21 | $-15.52 to $-2.78 | loses beyond the market |
| long | 1011 | $-23.02 | $-29.32 | $-37.67 to $-20.95 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 280 | $-13.35 | $-45.77 | $-66.47 to $-24.61 | loses beyond the market |
| NVDA | 265 | $+8.91 | $-17.37 | $-37.76 to $-0.75 | loses beyond the market |
| TSLA | 248 | $-7.50 | $-22.44 | $-32.89 to $-11.96 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-41.50 to $-6.03 | loses beyond the market |
| CAT | 129 | $-8.16 | $-37.04 | $-48.23 to $-25.73 | loses beyond the market |
| AMZN | 127 | $-1.38 | $-12.91 | $-25.47 to $+0.43 | no evidence of edge |
| JPM | 124 | $+5.52 | $-7.54 | $-16.72 to $+2.49 | no evidence of edge |
| UNH | 118 | $+15.91 | $+9.98 | $-12.39 to $+35.78 | no evidence of edge |
| LLY | 117 | $-1.33 | $-1.36 | $-13.35 to $+11.69 | no evidence of edge |
| WMT | 114 | $-7.45 | $-7.33 | $-20.66 to $+6.15 | no evidence of edge |
| XOM | 112 | $+13.65 | $+14.32 | $+1.97 to $+26.39 | **beats the market** |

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
| ORB, paper | 503 | $-18.84 | $-33.35 to $-4.49 | loses beyond the market |
| ORB, backtest | 503 | $-22.02 | $-32.44 to $-11.73 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
