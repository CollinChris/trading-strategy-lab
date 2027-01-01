# Lab review — is anything beating the market?

Generated 2027-01-01 · 2480 settled paper trades over 89 sessions (2026-08-24 → 2026-12-31) · 2480 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 605 | $-1.31 | $-17.96 | $-30.16 to $-5.25 | loses beyond the market |
| vwap_pullback | 468 | $+3.26 | $-12.43 | $-19.96 to $-5.37 | loses beyond the market |
| high_break_trail | 445 | $-4.13 | $-21.87 | $-33.45 to $-11.19 | loses beyond the market |
| ar_forecast | 392 | $-3.45 | $-20.18 | $-29.28 to $-10.55 | loses beyond the market |
| rsi2_reversion | 300 | $-1.73 | $-11.17 | $-19.81 to $-2.37 | loses beyond the market |
| ema_crossover | 125 | $-2.10 | $-13.39 | $-25.22 to $-0.94 | loses beyond the market |
| squeeze_breakout | 91 | $-4.33 | $-6.21 | $-19.67 to $+6.33 | no evidence of edge |
| news_momentum | 37 | $-45.07 | $-56.20 | $-144.02 to $+10.10 | no evidence of edge |
| gap_and_go | 17 | $+55.59 | $-44.13 | $-95.41 to $+11.79 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1260 | $+13.55 | $-9.15 | $-14.66 to $-3.44 | loses beyond the market |
| long | 1220 | $-17.57 | $-25.59 | $-32.86 to $-18.48 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 324 | $-11.37 | $-43.40 | $-62.26 to $-24.30 | loses beyond the market |
| NVDA | 313 | $+13.86 | $-11.25 | $-28.40 to $+3.18 | no evidence of edge |
| TSLA | 291 | $-9.54 | $-25.26 | $-35.03 to $-15.55 | loses beyond the market |
| AMZN | 172 | $-4.38 | $-12.70 | $-22.65 to $-2.19 | loses beyond the market |
| CAT | 171 | $-4.29 | $-27.29 | $-37.56 to $-17.52 | loses beyond the market |
| JPM | 167 | $+7.32 | $-7.86 | $-15.21 to $-0.30 | loses beyond the market |
| UNH | 155 | $+14.42 | $+6.70 | $-10.53 to $+26.91 | no evidence of edge |
| WMT | 155 | $-5.39 | $-6.28 | $-16.48 to $+4.51 | no evidence of edge |
| LLY | 154 | $-2.99 | $-4.05 | $-14.24 to $+5.97 | no evidence of edge |
| XOM | 152 | $+11.51 | $+10.88 | $+1.23 to $+20.80 | **beats the market** |
| AMD | 150 | $-16.20 | $-20.93 | $-35.51 to $-5.88 | loses beyond the market |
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
| ORB, paper | 605 | $-17.96 | $-30.10 to $-5.41 | loses beyond the market |
| ORB, backtest | 501 | $-21.14 | $-31.77 to $-10.40 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
