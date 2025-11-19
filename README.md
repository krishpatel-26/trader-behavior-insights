# Trader Behavior Insights – Sentiment Analysis (Assignment)

## 🎯 Objective
Analyze how Bitcoin market sentiment (Fear vs Greed Index) affects trader performance on Hyperliquid and derive strategies for improving returns and risk management.

---

## 📊 Data Sources
| Dataset | Description |
|--------|-------------|
| `historical_data.csv` | Trade-level execution history from Hyperliquid |
| `fear_greed_index.csv` | Bitcoin sentiment classification by day |

---

## 🔧 Methodology
✔ Parsed trade timestamps and aligned them to sentiment by date  
✔ Engineered trading features: ROI, PnL, direction, profit flags  
✔ Grouped performance by sentiment and direction (Long/Short)  
✔ Visualized ROI, Win-Rate, PnL distributions across sentiments  
✔ Interpreted behavioral patterns to build trading insights

---

## 📌 Key Findings

### 1) 📈 Best performance occurs in **Extreme Greed**
- Win Rate: **46.49%**
- Avg ROI: **4.00%**
- Avg PnL: **67.89 USDT**

> Greedy markets produce stronger trends → easier to capture momentum.

### 2) 🔻 **Extreme Fear results in the weakest trading outcomes**
- Win Rate: **37.06%**
- Avg ROI: **0.43%**

> Price movements become unpredictable → trend signals fail more often.

### 3) 🟥 **Short trades consistently outperform Long trades**
| Sentiment | Long Win % | Short Win % |
|----------|------------|-------------|
| Extreme Fear | 20.16% | **54.71%** |
| Extreme Greed | 31.14% | **58.98%** |
| Fear | 26.30% | **57.20%** |

> Traders over-prefer long trades, leading to biased losses.

### 4) 💥 **Most profitable setup: Shorting during Extreme Greed**
- Avg ROI (Short): **6.35%**
- Avg PnL (Short): **114.58 USDT**

> Shows strong profit-taking and reversal opportunities.

---

## 💡 Trading Strategy Recommendations

### ✔ Sentiment-Aware Short Selling  
Short positions yield the highest returns in Fear and Extreme Greed regimes.

### ✔ Reduce Exposure During Extreme Fear  
Suppress leverage, trade selectively, avoid momentum longs.

### ✔ Selective Long Positions  
Go long only during mid-range sentiment (Fear or Greed, not extremes).

### ✔ Contrarian Reversal System in Extreme Greed  
Use sentiment + momentum indicators to time reversal shorts.

---

## 📁 Repository Contents





---

## 🚀 How to Run
1. Upload CSVs to same folder as notebook
2. Open the notebook in Colab or Jupyter
3. Run all cells

---

## 📬 Contact
**Krish Patel**  
📎 LinkedIn: https://www.linkedin.com/in/krish-patel-5a884231a  
🎯 Role: Junior Data Scientist – Trader Behavior Insights




