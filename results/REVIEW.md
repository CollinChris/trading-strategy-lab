# Lab review — is anything beating the market?

Generated 2026-12-25 · 2353 settled paper trades over 85 sessions (2026-08-24 → 2026-12-24) · 2353 SPY-adjusted.

**SPY-adjusted** = the trade's P&L plus an opposite, beta-weighted SPY position held for the same minutes, minus that hedge's slippage. It removes the market's intraday drift, which raw P&L can't tell apart from skill (in Sep–Oct 2026 SPY fell intraday on 27 of 43 days, so shorts looked profitable and longs looked broken).

## Decision gate

**Decision date reached with no strategy beating the market.** Conclude the day-trading study: these rules don't beat costs on these names once the market's own move is removed.

Rule, set 2026-10-21: by **2026-12-21**, a strategy that has at least 100 SPY-adjusted paper trades and a 95% range entirely above zero keeps running. If none does, the study concludes.

## Paper trading, by strategy (variants pooled)

| strategy_base | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| orb | 577 | $-2.61 | $-18.89 | $-32.13 to $-6.28 | loses beyond the market |
| vwap_pullback | 436 | $+2.32 | $-13.11 | $-20.94 to $-5.87 | loses beyond the market |
| high_break_trail | 420 | $-5.07 | $-22.57 | $-34.56 to $-11.63 | loses beyond the market |
| ar_forecast | 382 | $-3.17 | $-20.28 | $-29.88 to $-10.26 | loses beyond the market |
| rsi2_reversion | 284 | $-1.03 | $-11.39 | $-20.93 to $-1.75 | loses beyond the market |
| ema_crossover | 117 | $-2.68 | $-14.63 | $-27.93 to $-1.59 | loses beyond the market |
| squeeze_breakout | 83 | $-4.20 | $-5.64 | $-19.90 to $+8.14 | no evidence of edge |
| news_momentum | 37 | $-45.07 | $-56.20 | $-144.02 to $+10.10 | no evidence of edge |
| gap_and_go | 17 | $+55.59 | $-44.13 | $-95.41 to $+11.79 | too few trades |

## Paper trading, by side

| side | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| short | 1178 | $+13.65 | $-9.35 | $-15.28 to $-3.31 | loses beyond the market |
| long | 1175 | $-18.38 | $-26.44 | $-33.85 to $-18.96 | loses beyond the market |

## Paper trading, by symbol

| symbol | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| COIN | 310 | $-13.35 | $-45.91 | $-65.75 to $-25.40 | loses beyond the market |
| NVDA | 299 | $+12.04 | $-12.80 | $-31.23 to $+2.87 | no evidence of edge |
| TSLA | 279 | $-7.84 | $-22.99 | $-32.91 to $-13.17 | loses beyond the market |
| CAT | 160 | $-5.12 | $-28.46 | $-38.87 to $-18.14 | loses beyond the market |
| AMZN | 158 | $-3.94 | $-12.42 | $-23.13 to $-1.69 | loses beyond the market |
| JPM | 155 | $+6.97 | $-8.12 | $-15.86 to $+0.41 | no evidence of edge |
| AMD | 150 | $-16.20 | $-20.93 | $-35.75 to $-5.56 | loses beyond the market |
| UNH | 144 | $+13.55 | $+6.09 | $-13.33 to $+27.50 | no evidence of edge |
| MSTR | 143 | $+3.95 | $-30.67 | $-59.49 to $+0.81 | no evidence of edge |
| WMT | 142 | $-5.99 | $-6.89 | $-18.76 to $+4.64 | no evidence of edge |
| LLY | 141 | $-5.12 | $-5.33 | $-16.15 to $+6.39 | no evidence of edge |
| XOM | 139 | $+13.39 | $+12.70 | $+2.27 to $+23.20 | **beats the market** |
| PLTR | 133 | $-21.04 | $-24.23 | $-40.86 to $-6.61 | loses beyond the market |

## Backtest (60-day window), by strategy

| strategy | trades | raw $/trade | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|---|
| rsi2_reversion | 1112 | $-7.31 | $-12.04 | $-13.62 to $-10.53 | loses beyond the market |
| ar_forecast | 809 | $-8.03 | $-12.59 | $-15.41 to $-9.73 | loses beyond the market |
| vwap_pullback | 692 | $-4.28 | $-12.52 | $-17.66 to $-7.12 | loses beyond the market |
| ema_crossover | 573 | $-8.67 | $-14.61 | $-18.45 to $-10.77 | loses beyond the market |
| orb | 502 | $-8.03 | $-20.38 | $-30.85 to $-9.86 | loses beyond the market |
| high_break_trail | 462 | $-7.54 | $-23.45 | $-31.69 to $-15.72 | loses beyond the market |
| squeeze_breakout | 394 | $-8.61 | $-12.33 | $-17.11 to $-7.50 | loses beyond the market |
| news_momentum | 37 | $+16.14 | $+14.12 | $-10.71 to $+42.18 | no evidence of edge |
| gap_and_go | 6 | $+109.14 | $-52.80 | $-144.43 to $+38.12 | too few trades |

## Market-neutral ORB

ORB was the lab's best raw performer. Hedged against SPY, does anything remain?

| book | trades | SPY-adjusted $/trade | 95% range | verdict |
|---|---|---|---|---|
| ORB, paper | 577 | $-18.89 | $-31.63 to $-5.60 | loses beyond the market |
| ORB, backtest | 502 | $-20.38 | $-30.68 to $-9.55 | loses beyond the market |

## How to read this

- The 95% range is a bootstrap interval of the SPY-adjusted mean. A range that crosses zero means the data can't distinguish the strategy from luck.
- Variants (`_tuned`, `_regime`) are pooled into their base strategy; both were switched off on 2026-10-21 after losing more than the defaults.
- The traded universe widened from 6 high-beta tech/crypto names to 10 across sectors on 2026-10-21; the by-symbol table shows whether that helps.
