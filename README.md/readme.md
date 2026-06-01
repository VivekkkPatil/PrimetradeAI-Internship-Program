# Crypto Market Sentiment vs Trader Performance Analysis

## Overview
This project analyzes the relationship between cryptocurrency market sentiment (Fear & Greed Index) and trader performance using historical trading data.

The objective is to determine how different market sentiment regimes influence profitability, win rates, trading volume, and trader behavior.

## Objectives
- Analyze trader profitability across sentiment categories.
- Compare win rates during Fear and Greed periods.
- Identify top-performing traders and coins.
- Examine trading volume and profitability relationships.
- Discover optimal trading hours.
- Generate actionable insights from sentiment data.

## Dataset
### Fear & Greed Index Dataset
Contains:
- Date
- Sentiment Value
- Classification (Fear, Greed, Neutral, etc.)

### Historical Trading Dataset
Contains:
- Account
- Coin
- Side (BUY/SELL)
- Volume
- Closed PnL
- Execution Timestamp

## Project Structure

bitcoin_sentiment_analysis/
├── data/
│ ├── fear_greed_index.csv
│ └── historical_data.csv
├── notebooks/
│ └── analysis.ipynb
├── images/
├── README.md
└── requirements.txt

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Findings
- Certain sentiment regimes produced higher average profitability.
- Win rates varied across Fear and Greed periods.
- Trading performance showed strong time-based patterns.
- A small number of coins contributed disproportionately to total profits.

## Future Improvements
- Machine Learning prediction models
- Real-time sentiment integration
- Interactive dashboard using Streamlit or Power BI

## Author
Vivek