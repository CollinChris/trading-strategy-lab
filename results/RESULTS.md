# Backtest results

Generated 2026-12-19 · window **2026-09-25 → 2026-12-18** ·
symbols **NVDA, TSLA, COIN, AMZN, JPM, XOM, UNH, WMT, CAT, LLY** · bars **5m** ·
**$10,000** per trade · slippage **5 bps/side** ·
**2221 long / 2366 short**, everything flat by 15:55 ET.

## Ranking (by win rate)

| strategy | trades | win_rate_pct | avg_win | avg_loss | profit_factor | expectancy | total_pnl | max_drawdown | median_hold_min |
|---|---|---|---|---|---|---|---|---|---|
| Gap & Go | 6 | 83.3 | 142.62 | -58.27 | 12.24 | 109.14 | 654.82 | -58.27 | 345.0 |
| News Momentum | 37 | 48.6 | 83.81 | -47.96 | 1.66 | 16.14 | 597.29 | -281.6 | 75.0 |
| Opening Range Breakout | 502 | 43.0 | 123.09 | -107.05 | 0.87 | -8.03 | -4029.54 | -5797.14 | 340.0 |
| AR Forecast | 809 | 42.6 | 33.8 | -39.14 | 0.64 | -8.03 | -6497.73 | -6599.72 | 25.0 |
| RSI(2) Reversion | 1112 | 41.2 | 14.29 | -22.43 | 0.45 | -7.31 | -8126.8 | -8175.51 | 15.0 |
| VWAP Pullback | 692 | 38.9 | 85.47 | -61.36 | 0.89 | -4.28 | -2964.13 | -4825.84 | 120.0 |
| High-Break ATR Trail | 462 | 37.7 | 87.66 | -65.06 | 0.81 | -7.54 | -3484.02 | -5190.11 | 180.0 |
| Squeeze Breakout | 394 | 34.8 | 53.34 | -41.64 | 0.68 | -8.61 | -3393.16 | -3769.24 | 55.0 |
| EMA 9/20 Crossover | 573 | 26.5 | 70.49 | -37.26 | 0.68 | -8.67 | -4969.72 | -5342.55 | 60.0 |

Win rate alone doesn't pay — a high-win-rate strategy with avg losses larger than
avg wins can still lose money. Read it together with **profit_factor** (gross
wins / gross losses, >1 is profitable) and **expectancy** (avg $ per trade).

![Cumulative P&L by strategy](equity_curves.png)

## How each strategy's trades ended (% of trades)

| strategy | eod | signal | stop | target |
|---|---|---|---|---|
| AR Forecast | 0.2 | 91.7 | 8.0 | 0.0 |
| EMA 9/20 Crossover | 26.0 | 56.5 | 17.5 | 0.0 |
| Gap & Go | 100.0 | 0.0 | 0.0 | 0.0 |
| High-Break ATR Trail | 36.6 | 0.0 | 63.4 | 0.0 |
| News Momentum | 45.9 | 0.0 | 35.1 | 18.9 |
| Opening Range Breakout | 73.3 | 0.0 | 22.3 | 4.4 |
| RSI(2) Reversion | 0.7 | 94.9 | 4.4 | 0.0 |
| Squeeze Breakout | 29.2 | 0.0 | 55.1 | 15.7 |
| VWAP Pullback | 35.3 | 0.0 | 47.5 | 17.2 |

`stop` = protective stop hit · `target` = fixed take-profit hit ·
`signal` = strategy's own exit rule · `eod` = flattened at the session cutoff.

## Long vs short, per strategy

| strategy | long trades | long exp./trade | short trades | short exp./trade |
|---|---|---|---|---|
| Gap & Go | 3 | $+106.28 | 3 | $+111.99 |
| Opening Range Breakout | 257 | $-29.31 | 245 | $+14.29 |
| VWAP Pullback | 334 | $-12.35 | 358 | $+3.24 |
| EMA 9/20 Crossover | 294 | $-12.34 | 279 | $-4.81 |
| RSI(2) Reversion | 556 | $-8.23 | 556 | $-6.39 |
| News Momentum | 20 | $-1.11 | 17 | $+36.44 |
| Squeeze Breakout | 182 | $-17.50 | 212 | $-0.98 |
| High-Break ATR Trail | 219 | $-15.08 | 243 | $-0.74 |
| AR Forecast | 356 | $-5.97 | 453 | $-9.65 |

Each side read as its own book. The walk-forward version of this question — with
the live long-gate policy scored against random selection — is in REGIME.md.

Full trade-by-trade log: [trades.csv](trades.csv).

*Small sample (yfinance caps 5-minute history at 60 days), one market regime,
liquid large caps rather than true low-float gappers — see the README's
limitations section before reading anything into these numbers.*
