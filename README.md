# Statistical Arbitrage: Pairs Trading

An independent extension of quantitative trading coursework at the University of Calgary. This project investigates whether temporary deviations between two highly correlated US equities can be traded using a mean-reversion strategy.

## Approach

- Screen a fixed, same-industry stock universe using daily log-return correlations (2020–2022).
- Estimate a hedge ratio with ordinary least squares and examine cointegration and spread half-life (2023).
- Construct z-score entry and exit rules, then backtest on held-out observations (2024–2025).
- Evaluate risk-adjusted returns, drawdowns, trade history, and sensitivity to transaction and borrowing costs.

## Running the notebook

Install the dependencies using `pip install -r requirements.txt`, open `pairs_trading_mean_reversion.ipynb` in Jupyter, and run all cells. Market data are downloaded through yfinance. Alternatively, set CSV_PATH to a locally supplied adjusted-close CSV.

This is a historical research exercise; it does not establish that the strategy will be profitable in live trading. The stock universe, execution costs, and fixed hedge ratio are modelling assumptions.
