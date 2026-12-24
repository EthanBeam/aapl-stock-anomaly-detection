# Data

Snapshot of the data used in the analysis in [`aapl_anomaly_detection.ipynb`](../aapl_anomaly_detection.ipynb). The notebook (section 1) shows how each file was collected.

## Files

| File | Source | Coverage | Contents |
|------|--------|----------|----------|
| `AAPL_yfinance.csv` | Yahoo Finance via the [`yfinance`](https://pypi.org/project/yfinance/) library | 2025-12-03 to 2026-12-01 (250 trading days) | Daily Open, High, Low, Close, Adj Close, Volume, Dividends and Stock Splits |
| `AAPL_alpha_vantage.csv` | [Alpha Vantage](https://www.alphavantage.co/) API (`TIME_SERIES_DAILY`) | 2026-07-14 to 2026-12-02 (latest 100 trading days when downloaded) | Daily Open, High, Low, Close and Volume (unadjusted) |

## Notes

- **The yfinance file is the data used for the anomaly analysis.** The Alpha Vantage file is used only for the November 2026 cross-check in section 2 of the notebook.
- **The yfinance window ends on 2026-12-01** because the final days pulled (Dec 2 and 3) were incomplete when downloaded.
- **Dates in the yfinance file include a timezone offset** (US Eastern). The notebook converts them to plain dates when loading.
- **To reproduce the results exactly, use these files** and run the notebook from section 1.4. Running the collection cells downloads new data and overwrites them. A fresh download can differ slightly, because Yahoo revises `Adj Close` after dividends and splits and Alpha Vantage's free tier only returns the latest 100 days.

## Data attribution and terms

The data belongs to its providers and is included here for educational purposes only. It is not investment advice. Please see the terms of use of [Yahoo](https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html) and [Alpha Vantage](https://www.alphavantage.co/terms_of_service/) before reusing it. If a provider asks for removal, the files will be taken down.
