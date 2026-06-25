# Ethereum Price Analysis (2020–2026)

I've been interested in Ethereum for a while now and had some money invested in it, so I figured why not actually analyze the data properly instead of just watching the price go up and down.

This notebook pulls 6 years of ETH-USD data and breaks it down into something readable. Took me about a week to build, mostly reusing some things from my previous project (OLX scraper).

## What's inside

- Price trend from 2020 to 2026
- Daily returns and how they're distributed
- Volume vs price comparison
- Moving averages (MA30, MA90, MA200)
- Volatility over time
- Yearly returns per year
- Monthly returns heatmap

## Numbers worth knowing

- ATH: $4,831 — August 2025
- ATL: $110 — March 2020
- Best year: 2020 (+464%)
- Worst year: 2022 (-68%)
- Average daily return: +0.20%
- Average volatility: 75% annually

## Stack

Python 3.11 · yfinance · Pandas · Matplotlib · Seaborn · Jupyter Notebook

## How to Run

pip install yfinance pandas matplotlib seaborn jupyter
jupyter notebook ethereum_analysis.ipynb

## Data

Yahoo Finance via yfinance — ticker: ETH-USD

## Author

Artur · SGH Warsaw School of Economics
github.com/artur-prep-dev
