# Trader Behavior vs Market Sentiment Analysis

## Objective
Analyze how market sentiment (Fear/Greed), proxied by the Bitcoin Fear & Greed Index,
relates to trader behavior and performance on Hyperliquid, with the goal of extracting
actionable trading insights.

## Data
- **Market Sentiment:** Bitcoin Fear & Greed Index (daily classification)
- **Trader Data:** 211,224 execution-level trades from Hyperliquid across multiple accounts

## Methodology
- Cleaned and validated both datasets (no missing values)
- Converted timestamps and aligned sentiment and trades at the daily level
- Aggregated execution-level trades to daily account-level metrics
- Engineered key behavioral features:
  - Daily PnL
  - Win rate
  - Number of trades per day
  - Average trade size
  - Long/short ratio
- Segmented traders by activity level and risk exposure
- Compared performance and behavior across sentiment regimes
- Built a simple predictive model as an optional exploratory analysis

## Key Insights
- Extreme sentiment regimes (Fear or Greed) exhibit higher PnL volatility and stronger
  directional behavior.
- High-risk traders experience deeper drawdowns during Fear periods, indicating amplified
  downside under negative sentiment.
- Greed regimes show a stronger long bias and higher trade activity, suggesting increased
  directional conviction.
- Average win rates remain below 50%, reinforcing that position sizing and behavior matter
  more than hit rate alone.

## Strategy Recommendations
1. During **Fear regimes**, reduce position sizes for high-risk traders to limit drawdowns.
2. During **Greed regimes**, scale trade frequency while keeping risk exposure capped.
3. During **Neutral sentiment**, reduce overall activity due to lack of clear directional signals.

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook notebook.ipynb
