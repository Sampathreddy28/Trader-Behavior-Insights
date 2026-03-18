# 📊 Trader Behavior Insights using Market Sentiment

## 📌 Objective
Analyze the relationship between trader performance and Bitcoin market sentiment (Fear & Greed Index) to uncover behavioral patterns and strategy insights.

---

## 📂 Datasets Used
1. Fear & Greed Index  
   - Columns: date, classification

2. Historical Trader Data (Hyperliquid)  
   - Columns: account, execution_price, size_usd, closed_pnl, timestamp, etc.

---

## ⚙️ Data Processing
- Cleaned column names (lowercase, removed spaces)
- Converted timestamps from milliseconds to datetime
- Aligned datasets using daily dates
- Merged sentiment data with trade data

---

## 📊 Key Analyses

### 1. Trade Activity by Sentiment
- Higher trade volume observed during Greed phases

### 2. Average Profitability
- Traders perform better during strong sentiment phases

### 3. Win Rate Analysis
- Extreme Greed: ~49% (highest)
- Neutral: ~31% (lowest)

### 4. Trade Size Behavior
- Larger trade sizes during Extreme Greed (~5660 USD)
- Smaller trades during Neutral (~3058 USD)

---

## 🔑 Key Insights

- Traders take **larger positions during Greed**, indicating increased confidence
- **Win rate improves in trending markets** (Extreme Greed)
- Neutral markets lead to **lower performance and uncertainty**
- Behavior suggests strong **momentum-driven trading patterns**

---

## 💡 Strategy Recommendations

- Apply **momentum strategies** during Greed phases  
- Reduce exposure during Neutral conditions  
- Monitor sentiment as a signal for **risk adjustment**

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook