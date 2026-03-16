# ExxonMobil vs Chevron: A Multi-Dimensional Comparative Analysis

A comprehensive quantitative analysis of the relationship between ExxonMobil (XOM) and Chevron (CVX) using multiple analytical frameworks.

## Analytical Methods

- **Pairs Regression** — OLS regression on monthly data from 1968 to present
- **Cointegration Testing** — Engle-Granger method with ADF stationarity tests
- **Principal Component Analysis** — Multi-factor PCA combining equity fundamentals, crack spreads, and interest rates
- **Technical Indicators** — SMA/EMA crossover analysis
- **Sentiment Analysis** — News sentiment scoring via TextBlob
- **Merger Arbitrage** — CVX/HES deal spread tracking as a case study

## Key Finding

XOM and CVX are highly correlated (ρ ≈ 0.85) but do not cointegrate. A structural divergence emerged in 2024, driven primarily by fundamental (EPS/EBITDA) differences rather than macro factors.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook XOM_vs_CVX_Analysis.ipynb
```

## Project Structure

```
FinalCVXvsXOM/
├── XOM_vs_CVX_Analysis.ipynb   # Main analysis notebook
├── requirements.txt             # Python dependencies
├── .gitignore
├── README.md
└── data/
    ├── XOM_AllTime_1m.csv       # XOM monthly prices (1968–present)
    ├── CVX_AllTime_1m.csv       # CVX monthly prices (1968–present)
    ├── XOM_Full_1W_5yr.csv      # XOM weekly with fundamentals (5yr)
    ├── CVX_Full_1W_5yr.csv      # CVX weekly with fundamentals (5yr)
    └── USINTR_1w.csv            # US interest rate data (weekly)
```

Live market data (recent prices, crack spreads, news) is fetched via `yfinance` and `gnews` at runtime.
