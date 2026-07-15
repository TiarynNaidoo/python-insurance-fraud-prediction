# python-insurance-fraud-prediction

## 📌 Overview
This project builds a machine learning classification model to predict claim fraud likelihood, using the same relational dataset as the 
[SQL + PL/SQL Fraud Detection project](https://github.com/TiarynNaidoo/sql-insurance-claims-fraud-detection) 
and [Tableau Insurance Claims Dashboard project](https://github.com/TiarynNaidoo/tableau-insurance-claims-dashboard). It uses pandas for data merging and feature engineering, 
and scikit-learn for model building and evaluation. The three projects use the same dataset but are independent — this one is not built on top of the other two.

Status: In Progress

## 🔗 Live Dashboard
[View on Tableau Public](https://public.tableau.com/app/profile/tiaryn.naidoo/viz/InsuranceClaimsFraudPatternAnalysis/InsuranceClaimsFraudPatternAnalysis)

## 🗂️ Project Structure
- `data/` → All data files (customers.csv, policies.csv, claims.csv, fraud_flags.csv).
- `docs/` → Data dictionary and schema diagram.
- `notebooks/` → Jupyter notebooks for data exploration, feature engineering, and modeling.
- `src/` → Reusable Python modules (e.g. feature engineering functions) imported into the notebooks.
- `requirements.txt` → Python dependencies.

## 🗃️ Data Source
Same relational dataset as the SQL and Tableau projects — 10,000+ policies and 10,000+ claims. 
See `docs/data_dictionary.md` for column definitions and table relationships, and docs/ for the schema diagram.

## 🧭 Planned Approach
- Load and merge the four datasets with pandas.
- Exploratory data analysis — distributions, flag rates by claim type/state/policy type.
- Feature engineering — days since policy start, days until policy end, claim-to-premium ratio, customer age at claim.
- Train/test split with a baseline accuracy check.
- Train and compare Logistic Regression and Random Forest classifiers.
- Evaluate using precision, recall, and F1 (not just accuracy, given the ~67/33 class split).
- Examine feature importance and write up findings.

## 🚀 How to Run
1. Clone this repo.
2. Create a virtual environment and install dependencies:
   pip install -r requirements.txt
3. Open the notebooks in notebooks/ (in PyCharm, Jupyter Lab, or Jupyter Notebook) and run in order.


## 🔮 Future Work
- Wrap the trained model in a Flask/FastAPI endpoint for live predictions.
- Expand feature set with additional engineered variables.
- Compare against additional model types (e.g. gradient boosting).
