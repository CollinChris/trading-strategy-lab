# Option-selling strategies — 40 years of Cboe benchmarks

Generated 2026-12-05 · daily index levels from Cboe (free, `data/cboe/`) ·
benchmark S&P 500 total return (`^SP500TR`), risk-free 13-week T-bill (`^IRX`) · monthly returns,
**gross of trading costs** (real implementations pay spreads these indexes don't).

**Statistically clear alphas (|t| ≥ 2): Weekly ATM put-write (WPUT) last 10 years (-5.3%, t=-3.18).** Everything else is indistinguishable from its market exposure.

The premium these strategies harvest is real: VIX sat above SPX's trailing realised volatility
in 87% of month-ends. The question is whether harvesting it beats simply owning
the equivalent amount of stock market — that is what **alpha** measures here.

## Each strategy against its market exposure

| strategy | period | from | months | CAGR | max drawdown | beta | alpha/yr | alpha t-stat | Sharpe |
|---|---|---|---|---|---|---|---|---|---|
| Monthly ATM put-write (PUT) | full history | 2007-02 | 239 | +6.9% | -33% | 0.60 | -0.1% | -0.07 | 0.54 |
| Monthly ATM put-write (PUT) | since 2007 | 2007-02 | 239 | +6.9% | -33% | 0.60 | -0.1% | -0.07 | 0.54 |
| Monthly ATM put-write (PUT) | last 10 years | 2016-12 | 121 | +7.9% | -21% | 0.56 | -1.2% | -0.76 | 0.58 |
| Weekly ATM put-write (WPUT) | full history | 2006-02 | 251 | +4.6% | -24% | 0.53 | -1.9% | -1.54 | 0.34 |
| Weekly ATM put-write (WPUT) | since 2007 | 2007-01 | 240 | +4.2% | -24% | 0.53 | -2.1% | -1.66 | 0.31 |
| Weekly ATM put-write (WPUT) | last 10 years | 2016-12 | 121 | +3.3% | -19% | 0.53 | -5.3% | -3.18 | 0.13 |
| Covered call (ATM, monthly) (BXM) | full history | 2002-04 | 297 | +5.9% | -36% | 0.63 | -0.9% | -0.85 | 0.44 |
| Covered call (ATM, monthly) (BXM) | since 2007 | 2007-01 | 240 | +5.7% | -36% | 0.63 | -1.5% | -1.22 | 0.42 |
| Covered call (ATM, monthly) (BXM) | last 10 years | 2016-12 | 121 | +7.2% | -22% | 0.59 | -2.2% | -1.32 | 0.48 |
| Covered call (30-delta) (BXMD) | full history | 1988-01 | 467 | +10.8% | -43% | 0.80 | +1.0% | +1.52 | 0.65 |
| Covered call (30-delta) (BXMD) | since 2007 | 2007-01 | 240 | +8.1% | -43% | 0.80 | -0.6% | -0.69 | 0.55 |
| Covered call (30-delta) (BXMD) | last 10 years | 2016-12 | 121 | +10.1% | -22% | 0.76 | -1.4% | -1.16 | 0.64 |
| Iron condor (CNDR) | full history | 1988-01 | 467 | +5.5% | -19% | 0.11 | +1.6% | +1.55 | 0.39 |
| Iron condor (CNDR) | since 2007 | 2007-01 | 240 | +0.8% | -19% | 0.10 | -1.5% | -0.97 | -0.08 |
| Iron condor (CNDR) | last 10 years | 2016-12 | 121 | +0.6% | -19% | 0.05 | -2.3% | -1.12 | -0.26 |
| Protective put (5% OTM) (PPUT) | full history | 1988-01 | 467 | +7.9% | -39% | 0.75 | -1.3% | -1.67 | 0.44 |
| Protective put (5% OTM) (PPUT) | since 2007 | 2007-01 | 240 | +7.9% | -39% | 0.71 | -0.1% | -0.09 | 0.56 |
| Protective put (5% OTM) (PPUT) | last 10 years | 2016-12 | 121 | +11.7% | -21% | 0.74 | +0.3% | +0.18 | 0.76 |

For comparison, the S&P 500 itself:

| period | S&P 500 TR CAGR | max drawdown | Sharpe |
|---|---|---|---|
| full history | +11.3% | -51% | 0.61 |
| since 2007 | +10.6% | -51% | 0.63 |
| last 10 years | +14.5% | -24% | 0.80 |

**alpha/yr** = annual return beyond what the strategy's beta to the S&P 500 explains (CAPM on
monthly excess returns); |t| ≥ 2 is the usual bar for "not luck". A strategy with beta 0.6 and
zero alpha is just a cheaper way to own 60% of the market.

## Worst drawdowns in each crisis (peak to trough inside the window)

| episode | PUT | WPUT | BXM | BXMD | CNDR | PPUT | SPXTR |
|---|---|---|---|---|---|---|---|
| 2008 crisis | -37% | -29% | -40% | -47% | -11% | -42% | -55% |
| Feb 2018 'Volmageddon' | -8% | -13% | -8% | -9% | -6% | -9% | -10% |
| 2020 COVID crash | -29% | -25% | -30% | -32% | -11% | -12% | -34% |
| 2022 bear market | -16% | -20% | -18% | -22% | -10% | -22% | -24% |

## Timing test — sell puts only when the premium is rich?

Each month, the put-write is held only if the previous month-end's volatility risk premium
(VIX minus 21-day realised vol) was at or above the median of all earlier months; otherwise the
money sits in T-bills. The threshold uses past data only (5-year warm-up on PUT's daily
history, which starts in 2007), so this is an out-of-sample test from 2012-02.
Invested 46% of months.

| strategy | months | CAGR | max drawdown | beta | alpha/yr | alpha t-stat | Sharpe |
|---|---|---|---|---|---|---|---|
| Put-write, always (PUT) | 179 | +8.0% | -21% | 0.55 | -0.5% | -0.45 | 0.73 |
| Put-write only when VRP ≥ its past median | 179 | +4.6% | -21% | 0.31 | -0.8% | -0.56 | 0.43 |

## What this means for the lab

- Paper trading can check how a live implementation tracks these indexes and what it pays in
  spreads — it cannot establish an edge: a 1–2%/yr alpha needs decades of data to separate from
  luck, which only these index histories have.
- Ranking for a paper replication, if any: the monthly put-write (cleanest, matches `PUT`), then a
  delta-hedged covered call (Israelov & Nielsen 2015, which removes the unrewarded equity-timing
  piece). Avoid weekly put-writing, same-day (0DTE) premium selling, and selling into earnings.
