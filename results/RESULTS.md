# Backtest results

Generated 2026-12-26 · window **2026-10-01 → 2026-12-24** ·
symbols **NVDA, TSLA, COIN, AMZN, JPM, XOM, UNH, WMT, CAT, LLY** · bars **5m** ·
**$10,000** per trade · slippage **5 bps/side** ·
**2228 long / 2300 short**, everything flat by 15:55 ET.

## Ranking (by win rate)

| strategy | trades | win_rate_pct | avg_win | avg_loss | profit_factor | expectancy | total_pnl | max_drawdown | median_hold_min |
|---|---|---|---|---|---|---|---|---|---|
| Gap & Go | 7 | 85.7 | 119.64 | -58.27 | 12.32 | 94.22 | 659.56 | -58.27 | 345.0 |
| News Momentum | 34 | 47.1 | 88.06 | -45.07 | 1.74 | 17.58 | 597.72 | -281.6 | 75.0 |
| Opening Range Breakout | 501 | 43.5 | 120.57 | -108.68 | 0.85 | -8.93 | -4472.66 | -5059.92 | 340.0 |
| AR Forecast | 779 | 41.5 | 34.52 | -38.55 | 0.63 | -8.25 | -6428.17 | -6534.55 | 25.0 |
| RSI(2) Reversion | 1099 | 40.3 | 14.43 | -21.92 | 0.44 | -7.26 | -7982.7 | -8040.85 | 15.0 |
| VWAP Pullback | 690 | 39.4 | 85.81 | -61.2 | 0.91 | -3.25 | -2241.02 | -4760.16 | 120.0 |
| High-Break ATR Trail | 457 | 38.3 | 86.55 | -63.59 | 0.84 | -6.1 | -2786.75 | -4769.51 | 180.0 |
| Squeeze Breakout | 392 | 35.2 | 53.92 | -40.65 | 0.72 | -7.35 | -2883.16 | -3254.69 | 50.0 |
| EMA 9/20 Crossover | 569 | 26.7 | 68.9 | -36.33 | 0.69 | -8.22 | -4679.34 | -4671.0 | 55.0 |

Win rate alone doesn't pay — a high-win-rate strategy with avg losses larger than
avg wins can still lose money. Read it together with **profit_factor** (gross
wins / gross losses, >1 is profitable) and **expectancy** (avg $ per trade).

![Cumulative P&L by strategy](equity_curves.png)

## How each strategy's trades ended (% of trades)

| strategy | eod | signal | stop | target |
|---|---|---|---|---|
| AR Forecast | 0.0 | 91.9 | 8.1 | 0.0 |
| EMA 9/20 Crossover | 26.9 | 55.4 | 17.8 | 0.0 |
| Gap & Go | 100.0 | 0.0 | 0.0 | 0.0 |
| High-Break ATR Trail | 37.2 | 0.0 | 62.8 | 0.0 |
| News Momentum | 47.1 | 0.0 | 35.3 | 17.6 |
| Opening Range Breakout | 73.3 | 0.0 | 22.6 | 4.2 |
| RSI(2) Reversion | 0.7 | 95.0 | 4.3 | 0.0 |
| Squeeze Breakout | 30.9 | 0.0 | 53.8 | 15.3 |
| VWAP Pullback | 35.2 | 0.0 | 47.4 | 17.4 |

`stop` = protective stop hit · `target` = fixed take-profit hit ·
`signal` = strategy's own exit rule · `eod` = flattened at the session cutoff.

## Long vs short, per strategy

| strategy | long trades | long exp./trade | short trades | short exp./trade |
|---|---|---|---|---|
| Gap & Go | 4 | $+80.90 | 3 | $+111.99 |
| Opening Range Breakout | 263 | $-27.08 | 238 | $+11.13 |
| VWAP Pullback | 339 | $-9.97 | 351 | $+3.25 |
| EMA 9/20 Crossover | 284 | $-10.95 | 285 | $-5.51 |
| RSI(2) Reversion | 559 | $-8.09 | 540 | $-6.40 |
| News Momentum | 19 | $+4.09 | 15 | $+34.67 |
| Squeeze Breakout | 189 | $-14.48 | 203 | $-0.72 |
| High-Break ATR Trail | 227 | $-12.62 | 230 | $+0.34 |
| AR Forecast | 344 | $-6.20 | 435 | $-9.88 |

Each side read as its own book. The walk-forward version of this question — with
the live long-gate policy scored against random selection — is in REGIME.md.

Full trade-by-trade log: [trades.csv](trades.csv).

*Small sample (yfinance caps 5-minute history at 60 days), one market regime,
liquid large caps rather than true low-float gappers — see the README's
limitations section before reading anything into these numbers.*
