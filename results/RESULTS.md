# Backtest results

Generated 2026-12-05 · window **2026-09-11 → 2026-12-04** ·
symbols **NVDA, TSLA, COIN, AMZN, JPM, XOM, UNH, WMT, CAT, LLY** · bars **5m** ·
**$10,000** per trade · slippage **5 bps/side** ·
**2271 long / 2296 short**, everything flat by 15:55 ET.

## Ranking (by win rate)

| strategy | trades | win_rate_pct | avg_win | avg_loss | profit_factor | expectancy | total_pnl | max_drawdown | median_hold_min |
|---|---|---|---|---|---|---|---|---|---|
| News Momentum | 43 | 46.5 | 85.92 | -53.12 | 1.41 | 11.55 | 496.56 | -463.39 | 75.0 |
| Opening Range Breakout | 500 | 41.6 | 117.21 | -104.05 | 0.8 | -12.0 | -6001.27 | -6878.22 | 340.0 |
| AR Forecast | 775 | 40.9 | 35.55 | -41.11 | 0.6 | -9.75 | -7556.82 | -7727.51 | 25.0 |
| Gap & Go | 5 | 40.0 | 119.16 | -180.93 | 0.44 | -60.9 | -304.48 | -542.79 | 320.0 |
| RSI(2) Reversion | 1096 | 39.7 | 13.63 | -21.59 | 0.42 | -7.61 | -8340.26 | -8379.33 | 15.0 |
| VWAP Pullback | 691 | 37.9 | 81.18 | -60.52 | 0.82 | -6.8 | -4696.29 | -4767.49 | 125.0 |
| High-Break ATR Trail | 451 | 37.0 | 82.7 | -65.31 | 0.74 | -10.5 | -4736.49 | -6885.26 | 165.0 |
| Squeeze Breakout | 395 | 32.4 | 52.02 | -40.65 | 0.61 | -10.62 | -4195.57 | -4217.99 | 55.0 |
| EMA 9/20 Crossover | 611 | 25.2 | 69.29 | -36.07 | 0.65 | -9.51 | -5811.76 | -7120.16 | 60.0 |

Win rate alone doesn't pay — a high-win-rate strategy with avg losses larger than
avg wins can still lose money. Read it together with **profit_factor** (gross
wins / gross losses, >1 is profitable) and **expectancy** (avg $ per trade).

![Cumulative P&L by strategy](equity_curves.png)

## How each strategy's trades ended (% of trades)

| strategy | eod | signal | stop | target |
|---|---|---|---|---|
| AR Forecast | 0.1 | 90.6 | 9.3 | 0.0 |
| EMA 9/20 Crossover | 23.4 | 56.8 | 19.8 | 0.0 |
| Gap & Go | 80.0 | 0.0 | 20.0 | 0.0 |
| High-Break ATR Trail | 34.4 | 0.0 | 65.6 | 0.0 |
| News Momentum | 46.5 | 0.0 | 32.6 | 20.9 |
| Opening Range Breakout | 73.2 | 0.0 | 23.0 | 3.8 |
| RSI(2) Reversion | 0.9 | 94.7 | 4.4 | 0.0 |
| Squeeze Breakout | 28.9 | 0.0 | 57.2 | 13.9 |
| VWAP Pullback | 36.8 | 0.0 | 47.0 | 16.2 |

`stop` = protective stop hit · `target` = fixed take-profit hit ·
`signal` = strategy's own exit rule · `eod` = flattened at the session cutoff.

## Long vs short, per strategy

| strategy | long trades | long exp./trade | short trades | short exp./trade |
|---|---|---|---|---|
| Gap & Go | 3 | $+25.07 | 2 | $-189.84 |
| Opening Range Breakout | 257 | $-31.86 | 243 | $+9.00 |
| VWAP Pullback | 345 | $-15.21 | 346 | $+1.59 |
| EMA 9/20 Crossover | 314 | $-12.32 | 297 | $-6.54 |
| RSI(2) Reversion | 556 | $-9.15 | 540 | $-6.02 |
| News Momentum | 26 | $-11.05 | 17 | $+46.11 |
| Squeeze Breakout | 194 | $-15.75 | 201 | $-5.67 |
| High-Break ATR Trail | 219 | $-16.37 | 232 | $-4.96 |
| AR Forecast | 357 | $-8.78 | 418 | $-10.58 |

Each side read as its own book. The walk-forward version of this question — with
the live long-gate policy scored against random selection — is in REGIME.md.

Full trade-by-trade log: [trades.csv](trades.csv).

*Small sample (yfinance caps 5-minute history at 60 days), one market regime,
liquid large caps rather than true low-float gappers — see the README's
limitations section before reading anything into these numbers.*
