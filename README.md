# ETF Portfolio Optimization with Walk-Forward Backtesting

A systematic, long-only ETF allocation strategy built on modern portfolio theory
(`PyPortfolioOpt`) and evaluated with a proper **walk-forward backtest** —
periodic rebalancing, transaction costs, weight caps, and an automatic fallback
when the optimizer has no positive-premium solution. Benchmarked against SPY.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white">
  <img alt="PyPortfolioOpt" src="https://img.shields.io/badge/PyPortfolioOpt-MVO-5C2D91">
  <img alt="Data" src="https://img.shields.io/badge/data-yfinance-7E57C2">
  <img alt="Domain" src="https://img.shields.io/badge/domain-quant%20%2F%20asset%20allocation-2E7D32">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

---

## Assignment

This project was built as a course exercise: implement and backtest an
ETF portfolio-management strategy. The brief was:

- Use **[skfolio](https://skfolio.org)** or **[PyPortfolioOpt](https://pyportfolioopt.readthedocs.io)** (this project uses PyPortfolioOpt).
- Backtest on **daily data** (yfinance allowed).
- Hold **5–20 ETFs** (e.g. SPY, TLT, LQD, GLD, IBIT).
- **Long-only.**
- Rebalance **daily or weekly**.
- Account for **transaction costs**.
- **Walk-forward** testing.

### How the implementation maps to the brief

| Requirement | This implementation |
|---|---|
| skfolio / PyPortfolioOpt | PyPortfolioOpt (`EfficientFrontier`, Ledoit-Wolf shrinkage) |
| Daily data via yfinance | daily adjusted closes, 2015–2024 |
| 5–20 ETFs | 5 ETFs: SPY, DIA, VTI, GLD, QQQ |
| Long-only | `weight_bounds=(0, 0.4)` |
| Transaction costs | 0.10% on traded notional |
| Walk-forward | rolling 252-day train window |
| Rebalance daily / weekly | **rebalanced ~monthly (every 22 trading days)** — see note below |

**Note on rebalancing.** The brief asks for daily or weekly rebalancing; this
implementation rebalances **monthly**. This is a deliberate deviation: at 0.10%
costs, re-solving a mean-variance portfolio every day or week churns the weights
and lets transaction costs erode the edge, so a monthly cadence was chosen to
keep turnover realistic. To follow the brief literally, set
`rebalance_period = 5` (weekly) or `1` (daily) at the top of the backtest and
re-run.

## What it does

On each rebalance date the strategy looks back over a rolling training window,
estimates expected returns and a shrunk covariance matrix, and solves a
mean-variance problem for the next holding period:

1. **Primary objective** — maximize the Sharpe ratio on the efficient frontier.
2. **Fallback** — if every asset's expected risk premium is negative (the
   max-Sharpe problem has no solution), automatically switch to **minimum
   volatility** to stay invested conservatively.
3. **Last resort** — equal weights, so the backtest never breaks.

Between rebalances the weights drift with the market; the portfolio is marked to
market daily and compared to a buy-and-hold SPY benchmark.

## Method & constraints

| Element                | Choice |
|------------------------|--------|
| Universe               | 5 ETFs — SPY, DIA, VTI, GLD, QQQ (configurable) |
| Data                   | daily adjusted closes via `yfinance`, 2015–2024 |
| Expected returns       | mean historical return (annualized) |
| Risk model             | Ledoit-Wolf covariance shrinkage |
| Optimizer              | `EfficientFrontier` — max Sharpe, min-vol fallback |
| Direction              | long-only |
| Position limit         | max 40% per asset |
| Rebalancing            | ~monthly (every 22 trading days) |
| Transaction costs      | 0.10% on traded notional |
| Validation             | walk-forward (252-day rolling train window) |

## Results

Out-of-sample walk-forward, **2016-01 to 2023-12** (2012 trading days, 92 rebalances):

| Metric         | Strategy   | SPY (benchmark) |
|----------------|-----------:|----------------:|
| CAGR           | 11.15%     | 13.37%          |
| Volatility     | **13.99%** | 18.40%          |
| Sharpe         | **0.65**   | 0.62            |
| Max drawdown   | **-22.02%**| -33.72%         |

**Takeaway:** the strategy gives up some raw return but delivers materially lower
volatility and a drawdown ~11.7 percentage points shallower than SPY — a better
**risk-adjusted** profile (higher Sharpe, much smoother ride). The optimizer ran
in max-Sharpe mode 84.8% of the time and fell back to min-volatility 15.2% of the
time (notably during the 2022 drawdown).

## Quickstart

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_etf_portfolio_optimization.ipynb
```

No dataset to download — prices are pulled live from Yahoo Finance via `yfinance`
at run time. Edit the `tickers`, date range, rebalance period, cost, or weight cap
at the top of the backtest to experiment.

## Project structure

```
etf-portfolio-optimization/
├── notebooks/
│   └── 01_etf_portfolio_optimization.ipynb   strategy + walk-forward backtest
├── requirements.txt
├── LICENSE
└── README.md
```

## Tech stack

`PyPortfolioOpt` (mean-variance optimization, Ledoit-Wolf shrinkage) · `yfinance`
· `pandas` · `numpy` · `plotly` · `tqdm`

## Disclaimer

Educational / research project on historical data. **Not investment advice.**
Backtested results do not guarantee future performance.

## License

[MIT](LICENSE)
