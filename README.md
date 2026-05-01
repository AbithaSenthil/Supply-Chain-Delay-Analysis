# Supply-Chain-Delay-Analysis
Ranked supplier performance across 5,000 orders; identified Epsilon Freight (55% late rate) as the highest-risk supplier using Random Forest feature importance analysis.

# 🚚 Supply Chain Delay Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Random%20Forest-F7931E?logo=scikit-learn)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow)

---

## 📌 Project Overview

This project identifies patterns in shipment delays, ranks supplier performance, and detects inventory gaps using a 5,000-order supply chain dataset. A Random Forest classifier determines which operational factors most strongly predict late delivery risk.

**Business Question:** Which suppliers, shipping modes, and product categories are driving late deliveries — and what is the most controllable factor?

---

## 📂 Project Structure

```
supply chain(int)/
│
├── supply_chain_dataco_style (1).csv       # Dataset — 5,000 rows, 19 columns
├── Supply_Chain_Delay_Analysis (1).ipynb   # 12-cell analysis notebook
└── README.md
```

---

## 📊 Dataset

| Attribute | Details |
|---|---|
| **Source** | Based on [DataCo Smart Supply Chain — Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) |
| **Records** | 5,000 orders |
| **Suppliers** | 5 (Epsilon Freight, Alpha Logistics, Delta Supply, BetaShip Co, GammaTrade) |
| **Period** | January 2022 – December 2023 |
| **File** | `supply_chain_dataco_style (1).csv` |

**19 Columns:** `Order_ID`, `Order_Date`, `Ship_Date`, `Supplier`, `Shipping_Mode`, `Customer_Region`, `Product_Category`, `Days_Scheduled`, `Days_Real`, `Delay_Days`, `Delivery_Status`, `Late_Delivery_Risk`, `Order_Quantity`, `Unit_Price`, `Discount_Rate`, `Sales_Amount`, `Profit`, `Inventory_Gap_Pct`, `Payment_Type`

**Shipping Modes:** Same Day, Second Class, First Class, Standard Class (roughly equal split ~1,200–1,300 each)

---

## 🎯 Project Objectives

1. Calculate late delivery rates per supplier and rank them
2. Compare average delay days by shipping mode
3. Identify product categories with highest inventory gaps
4. Train a Random Forest classifier to identify top predictors of late delivery
5. Provide prioritized supplier review recommendations

---

## 🔧 Tools & Technologies

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| pandas | Groupby aggregations, supplier ranking |
| NumPy | Delay rate calculations |
| Matplotlib | Delay charts, bar charts, boxplots |
| Seaborn | Boxplot with jitter overlay, heatmaps |
| scikit-learn | RandomForestClassifier, LabelEncoder, train_test_split |
| Jupyter Notebook | 12-cell analysis |

---

## 📈 Analysis Workflow (12 Cells)

| Cell | Description |
|---|---|
| 1 | Imports and configuration |
| 2 | Data loading and inspection |
| 3 | Data cleaning and feature engineering |
| 4 | Overall late delivery rate summary |
| 5 | Supplier performance ranking — late rate % per supplier |
| 6 | Shipping mode delay comparison |
| 7 | Customer region delay analysis |
| 8 | Product category inventory gap analysis |
| 9 | Delay days by supplier — Boxplot + jitter overlay |
| 10 | Top 10 months by late shipment count |
| 11 | Random Forest — feature importance for late delivery prediction |
| 12 | Key findings summary table (markdown) |

---

## 📊 Visualizations

| # | Chart | Insight |
|---|---|---|
| 1 | Bar chart | Delivery status distribution — on-time vs late overall |
| 2 | Horizontal bar | Supplier late rate ranking — best to worst |
| 3 | Multi-panel bar | Shipping mode delay comparison — avg delay days + late rate % (dual Y-axis) |
| 4 | Dual-axis line | Monthly delay trend — avg delay days (left) + late rate % (right) |
| 5 | Heatmap | Region × Supplier late delivery rate matrix |
| 6 | Dual-axis bar | Inventory gap % vs late delivery rate by product category |
| 7 | Boxplot + jitter | Delay day distribution per supplier (jitter = order volume) |
| 8 | Bar chart | Top 10 months by late shipment count |
| 9 | Horizontal bar | Feature importance — Random Forest predicting late delivery risk |

---

## 🔍 Key Findings (Verified from Dataset)

**Supplier Late Delivery Rates (exact from data):**

| Supplier | Late Rate |
|---|---|
| Epsilon Freight | **55.2%** |
| BetaShip Co | **45.2%** |
| GammaTrade | 30.4% |
| Alpha Logistics | 17.4% |
| Delta Supply | 13.1% |

**Average Delay Days by Shipping Mode (exact from data):**

| Shipping Mode | Avg Delay Days |
|---|---|
| Standard Class | **1.74 days** |
| Second Class | 1.26 days |
| First Class | 0.84 days |
| Same Day | **0.65 days** |

**Inventory Gap by Category (avg %):**
- Electronics: 0.2 (highest gap)
- Furniture, Sports, Clothing, Office Supplies: 0.1 each

**Key findings (as printed in Cell 12 markdown table):**

| # | Finding | Detail |
|---|---|---|
| 1 | **Epsilon Freight** is the worst supplier | ~55% late rate — immediate review needed |
| 2 | **BetaShip Co** is second worst | ~45% late rate — flag for renegotiation |
| 3 | **Standard Class** has highest avg delay | 1.74 days avg vs 0.65 for Same Day |
| 4 | **Electronics** has largest inventory gap | Highest avg gap — restock priority |
| 5 | **Supplier** is top ML predictor | Choosing the right supplier matters most |

---

## 💡 Operational Recommendations

1. **Immediately audit Epsilon Freight** — 55.2% late rate is operationally unacceptable
2. **BetaShip Co** needs a performance improvement plan or replacement evaluation
3. **Shift Standard Class Electronics orders** to First Class in Q4 to reduce delay risk
4. **Build a monthly supplier scorecard** — late rate, delay days, inventory fulfillment tracked together
5. **Negotiate SLA penalties** for any supplier with late rate above 15%

---

## 🚀 How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn

jupyter notebook "Supply_Chain_Delay_Analysis (1).ipynb"
# Cell 11 trains a Random Forest — allow ~20-30 seconds
```

---

## 👤 Author

**[ABITHA ]** | [LinkedIn](https://www.linkedin.com/in/abitha-s-105663399?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app) | [GitHub](https://github.com/AbithaSenthil)
