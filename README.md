# 💳 Holistic Data Preparer: Customer Credit Risk

Data preprocessing and feature engineering on customer records, to prepare them for predicting **loan default**.

![Python](https://img.shields.io/badge/Python-3.x-blue) ![pandas](https://img.shields.io/badge/pandas-data-150458) ![scikit-learn](https://img.shields.io/badge/scikit--learn-preprocessing-F7931E)

## 🎯 Goal
Combine four data sources, clean them, engineer features and save an ML-ready dataset.
The target is `default_flag` (1 = default, 0 = no default), a binary classification problem.

---

# 🎥 Video Explanation

[![Watch the video](https://img.youtube.com/vi/eyZlsng3d60/hqdefault.jpg)](https://youtu.be/eyZlsng3d60)

**[▶️ Or click here to watch directly](https://youtu.be/eyZlsng3d60)**

---

## 📁 Project Structure
```
├── README.md
├── holistic_data_preparer.ipynb
├── data/
│   ├── transactions.csv
│   ├── customer_metadata.json
│   ├── loan_history.db
│   ├── economic_indicators_api.json
│   ├── data_quality_report.csv
│   └── processed_credit_risk.csv
├── docs/
│   ├── theory_concepts.pdf
│   └── project_report.html
└── images/
```

## 🗂️ Dataset
A **synthetic** dataset with 5,000 customers. No real personal data is used. There are no duplicate rows.

| Group | Columns |
|---|---|
| Customer details | customer_id, age, gender, region, education_level, employment_type, join_date |
| Financial | annual_income, loan_amount, loan_purpose, credit_score, repayment_history |
| Behaviour | transaction_count, spending_ratio |
| Economy | inflation_rate, unemployment_rate, interest_rate |
| Target | default_flag |

## 🧩 Part A: Missing Values
![Missing values](images/chart_01.png)

| Column | Missing | Final fix |
|---|---|---|
| annual_income | 478 (9.56%) | MICE + missing flag |
| age | 392 (7.84%) | Median |
| employment_type | 312 (6.24%) | Mode |
| credit_score | 305 (6.10%) | MICE |
| gender | 197 (3.94%) | Mode |

**Techniques tried:** Mean, median, most frequent, missing indicator, random sample, KNN, MICE and complete case analysis.

![Imputation comparison](images/chart_05.png)

MICE gives the lowest error for income and credit score.

## 🚨 Part B: Outliers
| Column | Z-score | IQR | Percentile (1-99) |
|---|---|---|---|
| annual_income | 71 | 252 | 100 |
| loan_amount | 70 | 283 | 100 |
| credit_score | 75 | 169 | 100 |

![Outlier treatment](images/chart_06.png)

Winsorization at the 1st and 99th percentiles limits extreme values and keeps all rows.

## ⚙️ Part C: Feature Engineering
| Step | Applied |
|---|---|
| New features | debt_to_income, avg_monthly_transactions, spending_to_income |
| Date parts | Year, month, day, weekday |
| Encoding | Ordinal, label, one-hot |
| Binning | Income quartiles, missed payment groups, quantile, K-Means |
| Scaling | Standard, robust, MinMax |
| Transforms | Yeo-Johnson, log |

![Transformation](images/chart_10.png)

## ✅ Part D: Final Clean Data
![Default by missed payments](images/chart_03.png)

About **21.3%** of customers default, so the classes are imbalanced.

![Correlation heatmap](images/chart_04.png)

`credit_score` (about -0.40) and `repayment_history` (about 0.38) have the strongest correlation with `default_flag`.

## 📝 Summary
- Four sources merged: CSV, JSON, SQL and a dummy API response.
- Missing values filled and outliers capped.
- 5,000 rows and 33 columns, saved as `processed_credit_risk.csv`.

## 🛠️ Tools Used
Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · SQLite · Jupyter

## Author
**Pratik Patil** · GitHub: [@Pratik-Patil-AI](https://github.com/Pratik-Patil-AI)
