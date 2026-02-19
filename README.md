# Trader Performance vs Market Sentiment Analysis

## Overview
Analysis of 211K+ trades on Hyperliquid to understand how Bitcoin sentiment (Fear/Greed) impacts trader behavior and profitability.

## Key Findings
1. **Extreme sentiment periods yield 40%+ higher PnL** than neutral periods
2. Traders are 10% more active during Greed vs Fear
3. Win rates and trade sizes vary significantly by sentiment

## Files
- `Untitled.ipynb` - Full analysis notebook
- `pnl_sentiment.png` - PnL distribution chart
- `trades_sentiment.png` - Trade frequency chart  
- `winrate_sentiment.png` - Win rate comparison
- `insights.txt` - Detailed findings
- `strategies.txt` - Actionable recommendations

## Tech Stack
- Python, Pandas, Matplotlib, Seaborn
- Data: 2,644 sentiment records + 211K trades

## How to Run
```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook Untitled.ipynb
```

## Author
Aryan Raj | IIT Madras
github.com/er-aryn | planck-1.streamlit.app
