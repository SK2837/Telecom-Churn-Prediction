# Telecom Customer Churn Prediction

A complete end-to-end machine learning project that predicts whether a telecom customer is likely to churn (leave the service) based on their account and usage information. The project includes data exploration, model building, and an interactive web application built with Streamlit.

---

## Problem Statement

Customer churn is a major challenge in the telecom industry. Losing a customer costs more than retaining one. This project builds a predictive model that identifies customers at high risk of churning, enabling businesses to take proactive retention measures.

---

## Project Structure

```
Telecom Churn Prediction/
├── Customer-Churn (1).csv          # Raw telecom customer dataset
├── Churn Analysis - EDA (1).ipynb  # Exploratory Data Analysis notebook
├── ML_Model_Building.ipynb         # Model training and evaluation notebook
├── ada_boost_churn_model.pkl       # Final trained AdaBoost model
├── streamlit_app.py                # Interactive Streamlit web application
├── requirements (1).txt            # Python dependencies
└── Deployment (2).txt              # Deployment instructions
```

---

## Dataset

- **File:** `Customer-Churn (1).csv`
- **Records:** ~7,000 telecom customers
- **Features include:**
  - `tenure` — Number of months the customer has been with the company
  - `Contract` — Contract type (Month-to-month, One year, Two year)
  - `PaymentMethod` — Payment method used
  - `MonthlyCharges` — Monthly billing amount
  - `TotalCharges` — Total amount charged
  - `InternetService`, `PhoneService`, `StreamingTV`, etc.
- **Target:** `Churn` — Whether the customer churned (Yes/No)

---

## Workflow

### 1. Exploratory Data Analysis (`Churn Analysis - EDA (1).ipynb`)
- Distribution of churn vs non-churn customers
- Correlation analysis between features and churn
- Visualizations using Matplotlib
- Handling missing values in `TotalCharges`

### 2. Model Building (`ML_Model_Building.ipynb`)
- Data preprocessing: tenure binning, one-hot encoding, StandardScaler
- Models trained and evaluated:
  - AdaBoost Classifier (final model)
  - XGBoost
  - LightGBM
  - CatBoost
- Handled class imbalance using `imbalanced-learn`
- Hyperparameter tuning with **Optuna**
- Final model saved as `ada_boost_churn_model.pkl`

### 3. Web App (`streamlit_app.py`)
- Built with **Streamlit**
- Users input customer details via interactive form
- App preprocesses input to match training pipeline
- Displays churn prediction and probability
- Includes debug mode for transparency

---

## How to Run

### Prerequisites
- Python 3.8+
- pip

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/SK2837/Telecom-Churn-Prediction.git
cd Telecom-Churn-Prediction
```

**2. Install dependencies**
```bash
pip install -r "requirements (1).txt"
```

**3. Run the Streamlit app**
```bash
streamlit run streamlit_app.py
```

**4. Open in browser**
```
http://localhost:8501
```

---

## Tech Stack

| Category | Libraries |
|---|---|
| Web App | Streamlit |
| Data Processing | pandas, NumPy |
| Machine Learning | scikit-learn, AdaBoost, XGBoost, LightGBM, CatBoost |
| Imbalanced Data | imbalanced-learn |
| Hyperparameter Tuning | Optuna |
| Visualization | Matplotlib |
| Model Persistence | joblib |

---

## Results

- The **AdaBoost Classifier** was selected as the final model based on performance metrics
- Preprocessing pipeline replicates exact steps from the training notebook to avoid data leakage
- Model predicts churn probability along with a binary Yes/No classification

---

## Author

**Adarsh Kasula**  
[GitHub](https://github.com/SK2837)
