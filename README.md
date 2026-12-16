# Statistical Arbitrage: Pairs Trading

An independent extension of quantitative trading coursework at the University of Calgary. This project investigates whether temporary deviations between two highly correlated US equities can be traded using a mean-reversion strategy.

## Approach

- Screen a fixed, same-industry stock universe using daily log-return correlations (2020–2022).
- Estimate a hedge ratio with ordinary least squares and examine cointegration and spread half-life (2023).
- Construct z-score entry and exit rules, then backtest on held-out observations (2024–2025).
- Evaluate risk-adjusted returns, drawdowns, trade history, and sensitivity to transaction and borrowing costs.

## Results (2020–2025 historical study)

The screening process selected Bank of America (BAC) and JPMorgan (JPM), with a formation-period daily return correlation of 0.9337. The pair did not pass the calibration-period cointegration test (p = 0.5572).

| Out-of-sample metric (2024–2025) | Result |
| --- | ---: |
| Net cumulative return | −11.57% |
| Annualized net Sharpe ratio | −0.575 |
| Maximum net drawdown | −17.06% |
| Completed trades | 3 |

The historical result does not support the fixed-spread trading hypothesis for this pair. It illustrates why strong correlation alone is insufficient evidence for mean reversion. See the [executed notebook](pairs_trading_mean_reversion.ipynb) for charts, calculations, trade history and interpretation.

## Running the notebook

Install the dependencies using `pip install -r requirements.txt`, open `pairs_trading_mean_reversion.ipynb` in Jupyter, and run all cells. Market data are downloaded through yfinance. Alternatively, set CSV_PATH to a locally supplied adjusted-close CSV.

This is a historical research exercise; it does not establish that the strategy will be profitable in live trading. The stock universe, execution costs, and fixed hedge ratio are modelling assumptions.
