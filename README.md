# PVC Futures Trend-Following Backtest

An undergraduate quantitative finance project comparing a risk-scaled long benchmark with two trend-following strategies for polyvinyl chloride (PVC) futures on the Dalian Commodity Exchange (DCE). The analysis emphasizes contract rollover, time-series preprocessing, signal construction, position sizing and empirical risk-adjusted performance.

## Data and methodology

The original CSMAR daily trading data contain 48,398 PVC contract observations across 208 contracts. The selected front-month series contains 4,031 trading days and 196 rollovers. The common evaluation period is June 10, 2010–December 23, 2025 (3,774 trading days after the signal warm-up).

- **Rollover:** select the nearest contract using remaining observed trading days, excluding contracts with ten or fewer observations remaining.
- **Price preprocessing:** compute within-contract settlement-price differences and construct a back-adjusted series to avoid artificial jumps at rollover when generating signals.
- **Risk scaling:** use fixed CNY 10 million capital, a 30% annualized volatility target, a contract multiplier of five tons per lot and 256 trading days per year.
- **Trend signal:** difference between 64-day and 256-day moving averages of the back-adjusted series.
- **Position rules:** compare the always-long benchmark with a sign-only long/short rule and a volatility-normalized, strength-adjusted rule capped at twice benchmark exposure. Both trend rules use one-day-lagged signals.
- **Evaluation:** use within-contract daily P&L divided by fixed capital and compare strategies over the same valid sample. Returns are non-compounded.

## Selected results

The table reports the original notebook's historical results, not a new backtest. Annual return means arithmetic annualized return; the Sharpe measure uses zero risk-free adjustment. Drawdown is the average drawdown of additive cumulative returns, not maximum drawdown.

| Metric | Risk-scaled long | Trend sign | Capped trend strength |
| --- | ---: | ---: | ---: |
| Mean annual return | -0.59% | 18.42% | 19.59% |
| Annualized volatility | 30.14% | 30.12% | 35.82% |
| Sharpe ratio | -0.02 | 0.61 | 0.55 |
| Average drawdown | 81.72% | 33.15% | 50.19% |
| Annual turnover proxy | 1.72 | 3.21 | 4.76 |

![Original cumulative non-compounded returns](figures/cumulative_returns.png)

![Original trading position comparison](figures/trading_positions.png)

The sign-only rule produces the highest reported return-to-volatility ratio and lower turnover than the strength-based rule. The strength-based rule has a higher mean annual return but exceeds the volatility target. Transaction costs may affect the relative performance; they were not modeled.

## Limitations

- **Look-ahead bias:** full-sample volatility and forecast normalization use future observations. The one-day signal lag does not eliminate this bias. A prospective implementation should estimate both quantities from historical information available at each decision date.
- **Contract selection:** the number of remaining records is used as an expiry proxy, which can be distorted near the end of the dataset. Use a known contract expiry calendar in a production implementation.
- **Trading assumptions:** settlement-price execution is assumed; explicit roll execution costs, fees, slippage, margin and liquidity constraints are not modeled. The turnover proxy is based on changes in signed position size and can miss turnover when switching contracts.
- **Validation:** this is an exploratory retrospective, single-instrument comparison, without an independent out-of-sample test. These results do not establish future profitability.

## Repository structure

```text
pvc_futures_backtest.ipynb   # Methods, Python implementation, original outputs
requirements.txt           # Python dependencies
data/README.md             # Authorized data access and input schema
figures/                   # Original derived charts
README.md                  # Project overview
.gitignore                 # Local data and environment files
```

## Running the notebook

Install dependencies in a compatible Python environment:

```bash
python -m pip install -r requirements.txt
jupyter notebook pvc_futures_backtest.ipynb
```

Place authorized copies of the three original CSMAR workbooks in `data/` (see `data/README.md`) before running the notebook from the repository root.

The source dataset is not redistributed. Saved outputs and figures are from the original analysis; raw-data previews have been removed. The portfolio version has been checked for notebook format and Python syntax, but has not been rerun on the original workbooks because they were not provided for this adaptation. Exact reproduction requires the original authorized data, ordering and a compatible environment.

## Project context

Developed as a collaborative undergraduate quantitative finance project. The original work disclosed AI assistance for coding and writing. This portfolio adaptation also uses AI assistance for documentation, privacy redaction and portable data paths. Original model specifications and reported results are retained; no new historical results are claimed.
