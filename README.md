
# Markowitz Portfolio Optimisation and Out-of-Sample Validation

A Python-based implementation and verification of Markowitz Mean-Variance Optimisation applied to the Indian equity market.

## Project Overview

This project extends my undergraduate academic research at Kirori Mal College, University of Delhi, by independently implementing the portfolio optimisation methodology in Python.

## Methodology

- Historical data covering November 2021 to October 2026
- Six NSE-listed equities and the Nifty 50 benchmark
- Equal-weight portfolio
- Global Minimum Variance portfolio
- Maximum Sharpe Ratio portfolio
- Constrained optimisation using SciPy (SLSQP)
- Efficient frontier construction
- Out-of-sample performance testing
- Maximum drawdown analysis
- Daily rebalancing versus buy-and-hold comparison
- Automated Excel-Python implementation verification

## Key Results

| Portfolio | Out-of-Sample Total Return |
|---|---:|
| Equal Weight | -8.61% |
| Minimum Variance | -7.04% |
| Maximum Sharpe | 10.61% |
| Nifty 50 | -4.76% |

All 12 in-sample implementation verification checks passed within predefined numerical tolerances.

## Technologies

Python, Pandas, NumPy, SciPy, Matplotlib, Openpyxl and Jupyter Notebook.

## Data Sources

- Yahoo Finance: Historical adjusted stock prices and Nifty 50 index values.
- FRED: India 3-month interbank rate (INDIR3TIB01STM).

The original Excel workbook is not publicly included. Exact reproduction requires the original cleaned historical prices and Excel reference results.

## Limitations

Transaction costs and slippage are excluded. The analysis uses a single historical training-testing split and a limited investment universe. Historical results do not guarantee future performance.

## Future Extensions

- Rolling-window backtesting
- Covariance shrinkage
- Wavelet-based multiscale analysis

## Author

Harsh Vardhan Joshi

B.Sc. Mathematics (Honours with Research), Minor in Economics

Kirori Mal College, University of Delhi
