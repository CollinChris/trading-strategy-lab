# Backtest results

Generated 2026-11-28 · window **2026-09-03 → 2026-11-27** ·
symbols **NVDA, TSLA, COIN, AMZN, JPM, XOM, UNH, WMT, CAT, LLY** · bars **5m** ·
**$10,000** per trade · slippage **5 bps/side** ·
**2252 long / 2298 short**, everything flat by 15:55 ET.

## Ranking (by win rate)

| strategy | trades | win_rate_pct | avg_win | avg_loss | profit_factor | expectancy | total_pnl | max_drawdown | median_hold_min |
|---|---|---|---|---|---|---|---|---|---|
| News Momentum | 41 | 46.3 | 87.77 | -54.44 | 1.39 | 11.46 | 469.92 | -463.39 | 75.0 |
| Opening Range Breakout | 499 | 41.1 | 118.01 | -100.75 | 0.82 | -10.88 | -5427.53 | -7141.96 | 340.0 |
| AR Forecast | 745 | 40.3 | 35.16 | -39.96 | 0.59 | -9.71 | -7232.16 | -7550.74 | 25.0 |
| RSI(2) Reversion | 1105 | 40.0 | 13.3 | -21.12 | 0.42 | -7.35 | -8124.65 | -8192.2 | 15.0 |
| Gap & Go | 5 | 40.0 | 119.16 | -180.93 | 0.44 | -60.9 | -304.48 | -542.79 | 320.0 |
| High-Break ATR Trail | 449 | 38.1 | 83.12 | -65.87 | 0.78 | -9.13 | -4098.08 | -7583.49 | 170.0 |
| VWAP Pullback | 687 | 37.7 | 81.84 | -59.35 | 0.83 | -6.12 | -4203.69 | -5811.29 | 125.0 |
| Squeeze Breakout | 399 | 30.8 | 50.16 | -39.72 | 0.56 | -12.01 | -4792.37 | -4853.23 | 55.0 |
| EMA 9/20 Crossover | 620 | 24.7 | 67.66 | -35.57 | 0.62 | -10.1 | -6262.22 | -8391.24 | 60.0 |

Win rate alone doesn't pay — a high-win-rate strategy with avg losses larger than
avg wins can still lose money. Read it together with **profit_factor** (gross
wins / gross losses, >1 is profitable) and **expectancy** (avg $ per trade).

![Cumulative P&L by strategy](equity_curves.png)

## How each strategy's trades ended (% of trades)

| strategy | eod | signal | stop | target |
|---|---|---|---|---|
| AR Forecast | 0.1 | 91.0 | 8.9 | 0.0 |
| EMA 9/20 Crossover | 23.7 | 56.9 | 19.4 | 0.0 |
| Gap & Go | 80.0 | 0.0 | 20.0 | 0.0 |
| High-Break ATR Trail | 35.6 | 0.0 | 64.4 | 0.0 |
| News Momentum | 48.8 | 0.0 | 31.7 | 19.5 |
| Opening Range Breakout | 74.1 | 0.0 | 22.0 | 3.8 |
| RSI(2) Reversion | 0.9 | 94.8 | 4.3 | 0.0 |
| Squeeze Breakout | 28.6 | 0.0 | 58.6 | 12.8 |
| VWAP Pullback | 37.1 | 0.0 | 46.4 | 16.4 |

`stop` = protective stop hit · `target` = fixed take-profit hit ·
`signal` = strategy's own exit rule · `eod` = flattened at the session cutoff.

## Long vs short, per strategy

| strategy | long trades | long exp./trade | short trades | short exp./trade |
|---|---|---|---|---|
| Gap & Go | 3 | $+25.07 | 2 | $-189.84 |
| Opening Range Breakout | 254 | $-29.77 | 245 | $+8.71 |
| VWAP Pullback | 336 | $-12.71 | 351 | $+0.19 |
| EMA 9/20 Crossover | 329 | $-12.63 | 291 | $-7.24 |
| RSI(2) Reversion | 563 | $-8.61 | 542 | $-6.04 |
| News Momentum | 25 | $-10.53 | 16 | $+45.83 |
| Squeeze Breakout | 196 | $-16.11 | 203 | $-8.05 |
| High-Break ATR Trail | 220 | $-15.56 | 229 | $-2.95 |
| AR Forecast | 326 | $-9.07 | 419 | $-10.20 |

Each side read as its own book. The walk-forward version of this question — with
the live long-gate policy scored against random selection — is in REGIME.md.

Full trade-by-trade log: [trades.csv](trades.csv).

*Small sample (yfinance caps 5-minute history at 60 days), one market regime,
liquid large caps rather than true low-float gappers — see the README's
limitations section before reading anything into these numbers.*
