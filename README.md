## 📘 README.md — Trader Performance vs Market Sentiment Analysis
---
### 📌 Project Title

Trader Performance vs Market Sentiment (Fear & Greed) — Behavioral Analysis and Prediction
---
### 📖 Overview

This project analyzes the relationship between market sentiment (Fear/Greed) and trader behavior on the Hyperliquid platform. The objective is to understand how emotional market regimes influence trading activity, profitability, and risk-taking, and to derive actionable strategies supported by data and predictive modeling.

The analysis combines daily Bitcoin sentiment data with detailed historical trade logs to identify behavioral patterns, performance differences, and predictive signals.
---
### 📂 Datasets
#### 1️⃣ Bitcoin Market Sentiment

- Records: 2,644
- Columns: timestamp, value, classification, date
- Granularity: Daily
- Source: Fear & Greed Index

#### 2️⃣ Hyperliquid Trader Data

- Records: 211,224
- Columns: Account, Coin, Size, Side, Timestamp, Closed PnL, etc.
- Granularity: Trade-level
Both datasets contain no missing values or duplicates.

---

### 🧼 Data Preparation
#### Cleaning & Processing
- Normalized column names
- Converted timestamps to datetime format
- Aligned both datasets at daily granularity
- Verified data quality (no missing/duplicate values)

#### Aggregation

Trades were aggregated at the trader-day level:
Each row represents one trader on one trading day.

#### Key Features Created
Feature	Description
```bash
| Feature | Description |
|----------|-------------|
| `daily_pnl` | Total profit/loss per day |
| `trade_count` | Number of trades per day |
| `avg_trade_size` | Mean trade size (USD) |
| `buy_count` / `sell_count` | Directional activity (Buy vs Sell frequency) |
| `long_short_ratio` | Buy/Sell bias ratio |
| `win` | Binary profitability flag (1 = profit, 0 = loss) |
| `freq_group` | Frequent vs Infrequent trader segment |
| `risk_group` | High Risk vs Low Risk segment |
| `perf_group` | Winner vs Loser segment (based on total PnL) |
| `sentiment_encoded` | Encoded sentiment variable for ML |
```
Final Dataset: **2,341 trader-day observations × 16 features**

---

### 📊 Exploratory Analysis
Performance vs Sentiment (Mean PnL)
```bash
| Sentiment | Mean Daily PnL | Interpretation |
|-----------|---------------|----------------|
| Fear | Highest | High volatility enables disciplined traders to capture opportunities |
| Extreme Fear | High | Panic-driven markets reward experienced traders |
| Extreme Greed | Moderate | Frequent small gains with occasional large losses |
| Greed | Lowest | Overconfidence leads to suboptimal entries |
| Neutral | Moderate | Stable but limited profit opportunities |
```

➡️ Fear regimes provide profitable opportunities for disciplined traders, while Greed regimes exhibit weaker performance.

---
#### Trading Activity vs Sentiment

- Highest activity during Extreme Fear

- Reduced activity during Greed
---
#### ➡️ Panic leads to overtrading, while euphoria leads to hesitation.

- Win Rate vs Sentiment
- Highest win rate during Extreme Greed
- Lower win rate during Fear

#### ➡️ Greed produces frequent small wins but occasional large losses.
---
### 🧩 Trader Segmentation

Traders were segmented into:

#### 1️⃣ Frequency-Based

- Frequent

- Infrequent

#### 2️⃣ Risk-Based

- High Risk
- Low Risk

#### 3️⃣ Performance-Based

- Winner
- Loser

#### Key Findings
Segment	Observation
Frequent	High volatility, unstable returns
Infrequent	More consistent performance
Winners	Profitable across all regimes
Losers	Highly sentiment-sensitive

Extreme Fear strongly separates skilled traders from emotional traders.
---
#### 🤖 Predictive Modeling (Bonus)
Target

Predict daily profitability:
```bash
win = 1 if daily_pnl > 0 else 0
```
#### Features
- trade_count
- avg_trade_size
- long_short_ratio
- sentiment_encoded
---
#### Models
Logistic Regression
- Accuracy: ~65%
- Biased toward profitable days

#### Random Forest (Final Model)
- Accuracy: ~78%
- Balanced precision and recall
- Strong predictive signal
---
#### Feature Importance (Random Forest)
Feature	Importance
long_short_ratio	47%
trade_count	34%
avg_trade_size	15%
sentiment	4%

**➡️ Behavioral features dominate market sentiment in predicting outcomes.**
---
### 💡 Key Insights

1️⃣ Profitability is highest during Fear regimes and lowest during Greed regimes.

2️⃣ Overtrading increases volatility without improving median returns.

3️⃣ Consistent winners remain profitable across all sentiment regimes.

4️⃣ Directional bias and excessive activity are stronger predictors than sentiment alone.

5️⃣ Extreme Fear exposes trader skill most clearly.
---
### 🎯 Strategy Recommendations
#### Strategy 1 — Overtrading Control

Limit daily trade frequency during Fear and Greed regimes to reduce emotional losses.

#### Strategy 2 — Panic Risk Filter

Apply stricter leverage and risk controls during Extreme Fear for traders with poor historical performance.
---

### ⚙️ Setup & Execution
**Requirements**
```bash
pip install pandas numpy matplotlib scikit-learn
```
**Run**

Open and execute:
```bash
notebook.ipynb
```

All analysis, charts, and models are contained within the notebook.
---
### 📁 Project Structure
```bash
primetrade-assignment/
│
├── notebook.ipynb
├── README.md
├── outputs/
│   └── charts/
└── report.md (optional)
```
---
### 📌 Limitations

- Features are contemporaneous (same-day), limiting true forward prediction.
- No order-book or macro indicators included.
- Behavioral patterns may evolve over time.
---
### 🔮 Future Work
- Next-day profitability prediction
- Trader clustering into archetypes
- Real-time dashboard (Streamlit)
- Risk scoring system for traders

### 👤 Author

Omkar Tilekar
Data Science & Machine Learning Enthusiast