# Anomaly Detection in Apple (AAPL) Stock Data

Which trading days were unusual for Apple stock over one year, and do different anomaly detection methods agree? This project engineers two features from daily trading data, applies five detection methods, and compares the days they flag with news coverage.

Final project for Data Mining.

**See the full analysis:** [aapl_anomaly_detection.ipynb](aapl_anomaly_detection.ipynb)

## Contents

- [Key finding](#key-finding)
- [Approach](#approach)
- [Results](#results)
- [Data](#data)
- [How to run](#how-to-run)
- [Repository contents](#repository-contents)
- [Limitations and next steps](#limitations-and-next-steps)
- [Authors and acknowledgements](#authors-and-acknowledgements)

## Key finding

All five methods agree on five days: February 12, June 25, June 26, July 31 and November 4, 2026. They differ mainly in how strict they are, from 5 flagged days (Z-score, Mahalanobis distance) to 24 (Tukey's fences). Because the data has no labeled anomalies, the methods can only be compared by their agreement, and the days they all flag are the most trustworthy.

## Approach

- **Data:** 250 trading days of AAPL data (2025-12-03 to 2026-12-01) from Yahoo Finance via `yfinance`, cross-checked against Alpha Vantage for November 2026.
- **Features:** daily return (%, from adjusted close) and relative volume (volume divided by the previous 20-day average). The first 20 days are dropped, leaving 230 days for analysis.
- **Methods** (thresholds are set in the notebook's config cell):

| Method | Flags a day when... |
|--------|---------------------|
| Z-score | either feature is more than 3 standard deviations from its mean |
| Tukey's fences (IQR) | either feature is outside 1.5 × IQR of the quartiles |
| Mahalanobis distance | the squared distance exceeds the 99% chi-square threshold |
| DBSCAN | the day is classed as noise (`eps = 0.8`, `min_samples = 5`) |
| Isolation Forest | the day is among the most easily isolated 5% |

- **Investigation:** the days flagged by all five methods were compared with news coverage.

## Results

| Method | Days flagged | Share of 230 days |
|--------|-------------:|------------------:|
| Z-score | 5 | 2.2% |
| Tukey's fences (IQR) | 24 | 10.4% |
| Mahalanobis distance | 5 | 2.2% |
| DBSCAN | 11 | 4.8% |
| Isolation Forest | 12 | 5.2% |

The counts reflect each method's definition and settings (for example, Isolation Forest flags about 5% by construction), so they are not accuracy scores. Isolation Forest and DBSCAN share 10 flagged days.

**Days flagged by all five methods**

| Date | Daily return | Relative volume | Reported context |
|------|-------------:|----------------:|------------------|
| $\small 2026-02-12$ | −5.00% | 1.43 | Reports of a Siri delay and a regulatory review of Apple News |
| 2026-06-25 | −6.12% | 2.00 | Price increases on Macs and iPads, tied to rising memory costs |
| 2026-06-26 | +3.14% | 4.65 | Rebound after the previous day's selloff, on unusually heavy volume |
| 2026-07-31 | −7.35% | 2.61 | Earnings day: supply constraints and a soft outlook |
| 2026-11-04 | +5.31% | 2.06 | Record close after quarterly results and market-wide gains |

Matching a day to a news event shows an association and does not establish what caused the move. News sources are listed in the notebook.

## Data

Daily AAPL trading data from Yahoo Finance via the [`yfinance`](https://pypi.org/project/yfinance/) library, and from the [Alpha Vantage](https://www.alphavantage.co/) API (used only for the cross-check). A snapshot of both is included in `data/` so the results can be reproduced exactly. The data belongs to its providers and is included here for educational purposes only; see their terms of use before reusing it.

A fresh download can differ slightly: Yahoo revises adjusted prices after dividends and splits, and Alpha Vantage's free tier only returns the latest 100 days.

## How to run

1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `aapl_anomaly_detection.ipynb`. To reproduce the results exactly, run the setup cells and then start from section 1.4, which loads the included snapshot.
4. To download fresh data instead, also run section 1. This overwrites the files in `data/` and needs a free [Alpha Vantage API key](https://www.alphavantage.co/support/#api-key), set as the `ALPHAVANTAGE_API_KEY` environment variable or entered when prompted.

## Repository contents

- `aapl_anomaly_detection.ipynb`: the full analysis
- `data/`: data snapshot (`AAPL_yfinance.csv`, `AAPL_alpha_vantage.csv`)
- `results/AAPL_Anomaly_Investigation.csv`: the flagged days with vote counts
- `requirements.txt`: Python dependencies

## Limitations and next steps

- There is no independent list of truly anomalous days, so the methods can't be scored for accuracy.
- The counts depend on settings (`eps`, `contamination`, thresholds).
- The analysis covers one stock over one year and uses only two features.
- Next steps: add intraday-range and volatility features, compare Apple with a market index, try time-aware methods, and run a sensitivity analysis on the parameters.

This is an educational project and not investment advice.

## Authors and acknowledgements

Ethan Beam and Rong Wei, DSCI 401 (Data Mining).
