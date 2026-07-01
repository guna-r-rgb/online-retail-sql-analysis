# Online Retail SQL Analysis

Intermediate SQL analysis on 800,000+ retail transactions using window functions,
subqueries, and SQLite — covering revenue trends, customer segmentation, and
seasonal patterns across 41 countries.

## Tech Stack
Python, Pandas, SQLite, Matplotlib

## Key Findings

**Business overview:** Cleaned dataset spans 800,000+ transactions generating
£17.7 million in total revenue over 2 years (2009-2011).

**Geographic concentration:** The United Kingdom dominates, accounting for 83% of
total revenue across all 41 countries in the dataset.

**Seasonality:** Revenue consistently peaks in October-November each year, a
strong and repeatable seasonal trend visible in the month-over-month growth analysis.

**Customer concentration:** Only ~5,878 unique customers drove the full £17.7M in
revenue. The single top customer (ID: 18102) alone generated £608K.

**SQL techniques applied:**
- Window functions: `RANK()` for country revenue ranking, `PARTITION BY` for
  top product per country, `LAG()` for month-over-month growth %, running totals
  via `SUM() OVER (ORDER BY ...)`
- Subqueries: identifying high-value customers spending above the average customer
  total via a nested aggregate subquery
- 10+ intermediate SQL queries covering aggregation, ranking, and trend analysis

## Project Structure
```
notebooks/online_retail_sql_analysis.ipynb   # Full analysis: cleaning, SQLite load, 10 SQL queries
data/                                        # Source Excel file (not tracked, see data/README.md)
requirements.txt
```

## Setup
```bash
pip install -r requirements.txt
```
Place `online_retail_II.xlsx` in `data/` (see `data/README.md` for source), then run
the notebook end-to-end.

## Dataset
Online Retail II dataset (UCI / Kaggle) — UK-based online retailer transactions,
Dec 2009-Dec 2011.
