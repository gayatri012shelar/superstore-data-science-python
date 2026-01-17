# 🛒 Superstore Data Science Project

## 📌 Overview
This project performs end-to-end analytics on the Superstore retail dataset using a structured data science workflow implemented across **10 Jupyter notebooks**.  
The goal is to extract business insights, segment customers, analyze product associations, and prepare data for predictive modeling.

The dataset contains **9,994 transactions with 21 attributes and no missing or duplicate values**.
---
## 📂 Project Structure
```
superstore-data-science/
│
├── data/
│   ├── raw/
|   |   └── superstore.csv
│   └── processed/
|       ├── superstore_raw_backup.csv
|       ├── superstore_cleaned.csv
|       ├── superstore_feature_engineered.csv
|       ├── superstore_rfm.csv
|       ├── superstore_basket.csv
|       ├── superstore_profit_predictions.csv
|       └── superstore_discount_optimization.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_customer_rfm_analysis.ipynb
│   ├── 06_market_basket_analysis.ipynb
│   ├── 07_business_insights.ipynb
│   ├── 08_model_preparation.ipynb
│   ├── 09_predictive_modeling.ipynb
│   └── 10_evaluation_and_conclusion.ipynb
│
├── reports/
│   └── figures/
|       ├── category_summary.csv
|       ├── subcategory_profit.csv
|       └── feature_importance.csv
|
└── README.md
```
---
## 🧾 Dataset Description
- 9,994 order records  
- 21 original columns covering:
  - Orders & shipping  
  - Customers & geography  
  - Products & categories  
  - Sales, discount, profit  
- Clean dataset: **0 missing values, 0 duplicates**
---
## 🔄 Notebook Pipeline
### 01 – Data Understanding
- Dataset profiling and structure analysis  
- Data types and descriptive statistics  
- Validation of completeness and integrity

### 02 – Data Cleaning
- Datetime conversion for order/ship dates  
- Column standardization  
- Creation of `shipping_days` feature

### 03 – Exploratory Data Analysis
- Distribution of sales and profit  
- Category, sub-category and regional performance  
- Analysis of discount vs profit relationship  
- Yearly sales trends

### 04 – Feature Engineering
- Temporal features: year, month, weekday  
- Profit margin calculation  
- Discount indicator flags  
- Log-transformed sales  
- Customer-level aggregates

### 05 – Customer RFM Analysis
- Recency, Frequency, Monetary metrics  
- Quantile scoring  
- Customer segments:
  - Champions  
  - Loyal Customers  
  - Potential Loyalists  
  - At Risk  
  - Lost Customers

### 06 – Market Basket Analysis
- Apriori algorithm on sub-categories  
- Association rule mining  
- Cross-selling opportunities

### 07 – Business Insights
- Interpretation of analytics results  
- Pricing and discount recommendations  
- Customer retention strategies

### 08 – Model Preparation
- Encoding & scaling  
- Train/test design  
- Feature selection

### 09 – Predictive Modeling
- Baseline models  
- Profit/sales prediction

### 10 – Evaluation & Conclusion
- Model comparison  
- Final business recommendations
---
## 📊 Key Findings
- Discounts above **30% consistently lead to losses**
- **Technology** is the most profitable category  
- **Tables & Bookcases** are major loss drivers  
- West region generates highest profit  
- Strong association rule:  
  **Paper + Phones → Binders** (confidence ≈ 31%)
---
## 💼 Business Recommendations
1. Limit deep discounts above 30%  
2. Focus promotions on Technology products  
3. Reprice Furniture sub-categories  
4. Bundle Binders with Paper/Phones  
5. Target “At-Risk” RFM segment with reactivation campaigns
---
## ⚙️ Requirements
```
python 3.9+
pandas
numpy
matplotlib
seaborn
mlxtend
scikit-learn
```
---
## ▶️ How to Run
1. Place dataset in `data/raw/`  
2. Execute notebooks sequentially **01 → 10**  
3. Outputs will be stored in `data/processed/` and `reports/figures/`
---
## 👤 Author
**Gayatri Shelar**  
B.Sc. IT (2022–2026), N. M. College, Mumbai
