# Holistic Data Preparer: Customer Credit Risk

Preprocessing and feature engineering of 5,000 synthetic (AI-generated) customer records to prepare for loan default prediction.

## Structure
- `data/`: source files (CSV, JSON, SQLite, API response), data quality report, processed dataset
- `notebook/holistic_data_preparer.ipynb`: full implementation with interpretations
- `images/`: charts from the notebook
- `docs/`: theory and project report (PDF)

## Run
    pip install -r requirements.txt
    cd notebook
    jupyter notebook holistic_data_preparer.ipynb

## Libraries
numpy, pandas, matplotlib, seaborn, sklearn.preprocessing, and built-in sqlite3 for SQL.
KNN, MICE, column transformation and the quality report are written with numpy/pandas.

## Result
Final data: 5,000 rows, 33 columns, no missing values.

## Video
Add your project explanation video (or its link) here.
