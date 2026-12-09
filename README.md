# Project 2: Preparing Stock Data for Machine Learning

**BIA 240 - Data Analytics and Artificial Intelligence Project**
Diploma in Business Intelligence Analyst, Willis College | December 2026
**Author:** Meryulis Zambrano

🇪🇸 [Versión en español](README_ES.md)

---

## Overview

This project is the second part of a three-project series using real daily stock-market data from NASDAQ and NYSE (1970–2018):

| Project | Focus |
|---|---|
| Project 1 | Exploratory Data Analysis (EDA) |
| **Project 2** | **Data preparation for machine learning (this repository)** |
| Project 3 | Building and evaluating machine-learning models |

Starting from the findings of Project 1, this project cleans the data, creates new features that describe recent price movement and volatility, combines the two datasets, encodes categorical variables and saves a final dataset ready for modeling. **No model is built in this project.**

## Dataset

Source: *Daily Historical Stock Prices (1970 - 2018)*, Kaggle.

| File | Content | Rows |
|---|---|---|
| `historical_stocks.csv` | One row per security: ticker, exchange, name, sector, industry | 6,460 |
| `historical_stock_prices.csv` | Daily trading data: open, close, adj_close, low, high, volume, date | 20,973,889 |

The original data is **not included** in this repository because the prices file is about 1.9 GB.

## Workflow

**1. Clean and prepare the data**
- Converted `date` to datetime and sorted the prices by `ticker` and `date`.
- Removed the accidental header row ("Symbol") found inside the stocks file.
- Reviewed the unusual values identified in Project 1:

| Observation | Decision |
|---|---|
| Very high `close` values (SCON, CODA, TVIX, TOPS) | Retained (most likely reverse-split adjustments) |
| Impossible `adj_close` values (AAN, ELJ) | Flagged; `adj_close` excluded from the final dataset |
| Logical inconsistencies (`high` < `low`, `close` outside range) | Retained and flagged (`quality_issue`) |
| Extreme daily returns (> +100% or < -100%) | Retained and flagged (`extreme_return`); some are caused by inconsistent split adjustments |

**2. Create features** (calculated separately for each ticker)

| Feature | Description |
|---|---|
| `price_change` | Change in closing price from the previous trading day |
| `daily_return` | Percentage change in the closing price |
| `close_lag_1` | Previous trading day's closing price |
| `ma_5`, `ma_20` | 5-day and 20-day moving averages of the closing price |
| `volatility_20` | 20-day rolling standard deviation of daily returns |
| `hl_range_pct` | Percentage high-low range: `(high - low) / close` (additional feature) |

**3. Combine and organize the data**
- Merged `exchange`, `sector` and `industry` using `ticker` as the key, with a check that the merge does not duplicate price records.
- Removed the first 20 trading days of each ticker, where lag and rolling features cannot exist (instead of filling them with zero or with future values).
- Replaced missing `sector`/`industry` (mostly ETFs and funds) with the category "Unknown".
- Applied one-hot encoding to `exchange` and `sector`.

**4. Prepare and save the final dataset**
- Checked rows, columns, data types, missing values, duplicate ticker + date records and the date range.
- Saved the result as `stock_prepared.csv`, written in blocks of 1,000,000 rows to save memory, and compressed as `stock_prepared.zip` because of its size.

## Repository Contents

| File | Description |
|---|---|
| `Project2_MeryulisZambrano.ipynb` | Main notebook (English) |
| `Project2_MeryulisZambrano_ES.ipynb` | Same notebook with explanations in Spanish |
| `Project2_MeryulisZambrano.pdf` | Technical report |
| `README.md` / `README_ES.md` | Project description (English / Spanish) |

The prepared dataset is too large for GitHub (3.6 GB), so it is stored in Google Drive as a compressed file that contains `stock_prepared.csv`: **[Download stock_prepared.zip (697 MB)](https://drive.google.com/file/d/1nK5gIz2l5-Mf-forX1iQ4rnhaUnKq5K0/view?usp=sharing)**

## How to Run

1. Download the dataset from Kaggle and save the zip file in Google Drive as `Daily Historical Stock Prices (1970 - 2018).zip`.
2. Open the notebook in **Google Colab** and run all cells (**Runtime → Run all**).
3. The notebook mounts Google Drive, extracts the data, prepares it and saves `stock_prepared.zip` in Drive.

Some steps take several minutes because of the size of the data (about 21 million rows). To fit in the memory of a standard Colab session, text columns are stored as categories, unused columns are removed early and the CSV is written in blocks.

## Tools

Python · pandas · NumPy · Matplotlib · Google Colab · Google Drive

## AI Use

AI tools (Claude) were used to support code development, code review, visualizations and report writing.
