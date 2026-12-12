# Backtest results

Generated 2026-12-12 · window **2026-09-18 → 2026-12-11** ·
symbols **NVDA, TSLA, COIN, AMZN, JPM, XOM, UNH, WMT, CAT, LLY** · bars **5m** ·
**$10,000** per trade · slippage **5 bps/side** ·
**2246 long / 2335 short**, everything flat by 15:55 ET.

## Ranking (by win rate)

| strategy | trades | win_rate_pct | avg_win | avg_loss | profit_factor | expectancy | total_pnl | max_drawdown | median_hold_min |
|---|---|---|---|---|---|---|---|---|---|
| Gap & Go | 5 | 80.0 | 158.14 | -58.27 | 10.86 | 114.86 | 574.28 | -58.27 | 345.0 |
| News Momentum | 36 | 50.0 | 87.95 | -46.6 | 1.89 | 20.67 | 744.28 | -197.74 | 75.0 |
| RSI(2) Reversion | 1095 | 41.6 | 14.08 | -21.42 | 0.47 | -6.64 | -7269.9 | -7355.07 | 15.0 |
| Opening Range Breakout | 503 | 41.6 | 121.38 | -105.77 | 0.82 | -11.38 | -5725.74 | -6860.06 | 340.0 |
| AR Forecast | 802 | 41.1 | 34.37 | -38.96 | 0.62 | -8.79 | -7047.64 | -7185.89 | 25.0 |
| High-Break ATR Trail | 455 | 37.1 | 87.47 | -65.32 | 0.79 | -8.57 | -3898.28 | -5822.03 | 175.0 |
| VWAP Pullback | 697 | 37.0 | 81.7 | -61.27 | 0.78 | -8.35 | -5818.79 | -5765.7 | 120.0 |
| Squeeze Breakout | 395 | 34.2 | 52.85 | -41.18 | 0.67 | -9.04 | -3572.34 | -4122.91 | 55.0 |
| EMA 9/20 Crossover | 593 | 25.6 | 68.4 | -36.86 | 0.64 | -9.88 | -5856.82 | -6325.59 | 60.0 |

Win rate alone doesn't pay — a high-win-rate strategy with avg losses larger than
avg wins can still lose money. Read it together with **profit_factor** (gross
wins / gross losses, >1 is profitable) and **expectancy** (avg $ per trade).

![Cumulative P&L by strategy](equity_curves.png)

## How each strategy's trades ended (% of trades)

| strategy | eod | signal | stop | target |
|---|---|---|---|---|
| AR Forecast | 0.0 | 91.9 | 8.1 | 0.0 |
| EMA 9/20 Crossover | 24.6 | 55.8 | 19.6 | 0.0 |
| Gap & Go | 100.0 | 0.0 | 0.0 | 0.0 |
| High-Break ATR Trail | 36.0 | 0.0 | 64.0 | 0.0 |
| News Momentum | 47.2 | 0.0 | 33.3 | 19.4 |
| Opening Range Breakout | 73.4 | 0.0 | 22.9 | 3.8 |
| RSI(2) Reversion | 0.8 | 95.3 | 3.9 | 0.0 |
| Squeeze Breakout | 29.1 | 0.0 | 55.4 | 15.4 |
| VWAP Pullback | 34.9 | 0.0 | 48.6 | 16.5 |

`stop` = protective stop hit · `target` = fixed take-profit hit ·
`signal` = strategy's own exit rule · `eod` = flattened at the session cutoff.

## Long vs short, per strategy

| strategy | long trades | long exp./trade | short trades | short exp./trade |
|---|---|---|---|---|
| Gap & Go | 2 | $+119.16 | 3 | $+111.99 |
| Opening Range Breakout | 257 | $-31.11 | 246 | $+9.22 |
| VWAP Pullback | 341 | $-15.37 | 356 | $-1.62 |
| EMA 9/20 Crossover | 305 | $-13.27 | 288 | $-6.28 |
| RSI(2) Reversion | 544 | $-8.13 | 551 | $-5.17 |
| News Momentum | 19 | $-1.84 | 17 | $+45.83 |
| Squeeze Breakout | 189 | $-16.15 | 206 | $-2.52 |
| High-Break ATR Trail | 216 | $-15.73 | 239 | $-2.09 |
| AR Forecast | 373 | $-7.07 | 429 | $-10.28 |

Each side read as its own book. The walk-forward version of this question — with
the live long-gate policy scored against random selection — is in REGIME.md.

Full trade-by-trade log: [trades.csv](trades.csv).

*Small sample (yfinance caps 5-minute history at 60 days), one market regime,
liquid large caps rather than true low-float gappers — see the README's
limitations section before reading anything into these numbers.*
