# Telecom Customer Churn Prediction

A machine learning web app that predicts telecom customer churn using AdaBoost classifier with a Streamlit interface.

## Dataset
- Source: Telecom customer data
- Features: 20+ customer attributes (tenure, contract type, payment method, etc.)
- Target: Churn (Yes/No)

## ML Models Explored
- AdaBoost (final model)
- XGBoost, LightGBM, CatBoost
- Hyperparameter tuning with Optuna

## Run
```bash
pip install -r 'requirements (1).txt'
streamlit run streamlit_app.py
```
