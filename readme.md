# Trader Performance vs Market Sentiment

## Objective

The goal of this project is to understand how market sentiment (Fear and Greed) affects how traders behave and perform. I tried to find patterns that could help in making better trading decisions.

---

## Datasets Used

* Fear & Greed Index dataset (market sentiment)
* Historical trader data from Hyperliquid

---

## What I Did

### 1. Data Cleaning

* Checked for missing values and duplicates
* Converted timestamps into proper date format
* Matched both datasets using date

### 2. Data Analysis

I looked at:

* Profit/Loss (PnL)
* Win rate (how many trades were profitable)
* Number of trades (activity level)
* Trade size (used as a measure of risk)

---

## Key Findings

* Traders make **more trades during Greed periods**, which shows increased activity.
* **Trade sizes are bigger in Greed**, meaning traders take more risk.
* Even though people trade more in Greed, **profits are not always higher**.
* Win rate changes depending on market sentiment.

---

## What This Means (Insights)

* People tend to become **overconfident during Greed** and trade more.
* Bigger trades don’t always mean better returns.
* Market sentiment clearly affects decision-making.

---

## Simple Strategies

* During **Fear**, trade carefully and use smaller amounts.
* During **Greed**, avoid overtrading and stick to a plan.

---

## Visualizations

PnL Distribution
![PnL](outputs/pnl_distribution.png)

Trade Size
![Trade Size](outputs/trade_size.png)

Trade Frequency
![Trades](outputs/trade_frequency.png)

Trade Size vs PnL
![Scatter](outputs/size_vs_pnl.png)

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebook/trader_analysis.ipynb
```

---

## Tools Used

* Python
* Pandas
* Matplotlib
* Seaborn

---

## Final Note

This project shows that market sentiment has a clear impact on how traders behave. Understanding this can help in making smarter trading decisions.

---

## Author

Shivansh Vishwakarma
