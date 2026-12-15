# Lab review — is anything beating the market?

Generated 2026-12-15 · 2098 settled paper trades over 78 sessions (2026-08-24 → 2026-12-15) · 2098 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Undecided — 6 days to the decision date.** No strategy beats the market yet.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 510 | $-2.30 | $-18.84 | $-33.48 to $-4.22 | loses beyond the market |
| vwap_pullback | 378 | $-0.07 | $-15.26 | $-23.52 to $-6.83 | loses beyond the market |
| high_break_trail | 373 | $-3.92 | $-23.43 | $-36.86 to $-10.85 | loses beyond the market |
| ar_forecast | 355 | $-4.12 | $-21.08 | $-30.88 to $-10.14 | loses beyond the market |
| rsi2_reversion | 247 | $-4.01 | $-15.20 | $-25.32 to $-4.61 | loses beyond the market |
| ema_crossover | 105 | $-3.31 | $-15.93 | $-30.04 to $-1.57 | loses beyond the market |
| squeeze_breakout | 78 | $-6.25 | $-7.24 | $-21.45 to $+7.01 | no evidence of edge |
| news_momentum | 36 | $-44.40 | $-54.85 | $-146.61 to $+14.50 | no evidence of edge |
| gap_and_go | 16 | $+58.79 | $-46.96 | $-102.57 to $+13.39 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1074 | $+16.57 | $-9.83 | $-15.77 to $-3.72 | loses beyond the market |
| long | 1024 | $-23.83 | $-29.06 | $-37.35 to $-20.49 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 283 | $-12.67 | $-46.91 | $-66.81 to $-25.35 | loses beyond the market |
| NVDA | 271 | $+9.25 | $-16.65 | $-36.89 to $-0.40 | loses beyond the market |
| TSLA | 251 | $-7.82 | $-23.36 | $-33.16 to $-12.64 | loses beyond the market |
| AMD | 150 | $-16.20 | $-20.93 | $-36.17 to $-6.15 | loses beyond the market |
| MSTR | 143 | $+3.95 | $-30.67 | $-60.59 to $-0.24 | loses beyond the market |
| CAT | 133 | $-10.88 | $-36.05 | $-47.28 to $-24.87 | loses beyond the market |
| PLTR | 133 | $-21.04 | $-24.23 | $-40.65 to $-6.20 | loses beyond the market |
| AMZN | 131 | $-4.38 | $-12.68 | $-25.18 to $+0.59 | no evidence of edge |
| JPM | 127 | $+8.00 | $-7.01 | $-15.82 to $+2.37 | no evidence of edge |
| UNH | 122 | $+14.24 | $+7.74 | $-15.42 to $+32.25 | no evidence of edge |
| LLY | 121 | $-3.70 | $-2.70 | $-14.97 to $+10.12 | no evidence of edge |
| WMT | 117 | $-7.57 | $-7.76 | $-21.29 to $+5.25 | no evidence of edge |
| XOM | 116 | $+14.65 | $+14.78 | $+2.42 to $+26.60 | **beats the market** |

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
| ORB, paper | 510 | $-18.84 | $-33.36 to $-5.30 | loses beyond the market |
| ORB, backtest | 503 | $-22.02 | $-32.44 to $-11.73 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
