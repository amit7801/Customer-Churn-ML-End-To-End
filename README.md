# 📉 Telco Customer Churn Prediction

A machine learning project to predict customer churn for a telecommunications company, complete with exploratory data analysis, model building, and a Flask web application for real-time predictions.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Model Performance](#model-performance)
- [Web Application](#web-application)
- [Installation & Usage](#installation--usage)
- [Key Insights](#key-insights)
- [Tech Stack](#tech-stack)

---

## Overview

Customer churn — when a customer stops using a service — is one of the most critical challenges in the telecom industry. This project builds an end-to-end machine learning pipeline to:

1. Perform exploratory data analysis (EDA) on Telco customer data
2. Train and evaluate classification models to predict churn
3. Serve predictions via a Flask web application

---

## Dataset

**Source:** IBM Sample Dataset — Telco Customer Churn (`WA_Fn-UseC_-Telco-Customer-Churn.csv`)

The dataset contains ~7,000 customer records with 21 features including:

| Feature | Description |
|---|---|
| `tenure` | Number of months the customer has been with the company |
| `MonthlyCharges` | Monthly billing amount (USD) |
| `TotalCharges` | Total amount charged to date |
| `Contract` | Contract type (month-to-month, one year, two year) |
| `InternetService` | Internet service type (DSL, Fiber optic, No) |
| `PaymentMethod` | Payment method used |
| `Churn` | **Target variable** — whether the customer churned (Yes/No) |

> **Class imbalance:** ~73% non-churned vs ~27% churned customers.

---

## Project Structure

```
├── Churn_Analysis_-_EDA.ipynb          # Exploratory Data Analysis
├── Churn_Analysis_-_Model_Building.ipynb  # Model training & evaluation
├── app.py                              # Flask web application
├── model.sav                           # Serialised trained model (pickle)
├── first_telc.csv                      # Reference dataset for inference pipeline
├── tel_churn.csv                       # Processed dataset for model training
├── WA_Fn-UseC_-Telco-Customer-Churn.csv  # Raw dataset
└── templates/
    └── home.html                       # Frontend UI for the web app
```

---

## Methodology

### 1. Exploratory Data Analysis (`Churn_Analysis_-_EDA.ipynb`)

- Handled missing values in `TotalCharges` (0.15% of records, safely dropped)
- Converted `SeniorCitizen` from numeric to categorical
- Binned `tenure` into 12-month groups (e.g., `1-12`, `13-24`, ..., `61-72`)
- Performed univariate and bivariate analysis across all features
- Built correlation heatmaps to identify churn drivers

### 2. Model Building (`Churn_Analysis_-_Model_Building.ipynb`)

- Applied **SMOTEENN** (SMOTE + Edited Nearest Neighbours) to handle class imbalance
- Trained and compared two classifiers:
  - Decision Tree Classifier
  - **Random Forest Classifier** ✅ *(final model)*
- Applied PCA for dimensionality reduction (no improvement observed; discarded)
- Serialised the best model using `pickle`

---

## Model Performance

The final model is a **Random Forest Classifier** (100 estimators, max depth 6) trained on SMOTEENN-resampled data.

| Metric | Score |
|---|---|
| Accuracy | ~92% |
| Precision (Churn) | High |
| Recall (Churn) | High |
| F1-Score (Churn) | High |

> Accuracy alone is not a reliable metric for imbalanced datasets. Recall and F1-score for the minority class (churned customers) are the primary evaluation criteria.

---

## Web Application

The Flask app (`app.py`) provides a user-friendly interface to enter a customer's details and get an instant churn prediction.

**Input features (19 total):**

- Demographics: `gender`, `SeniorCitizen`, `Partner`, `Dependents`
- Services: `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
- Account info: `Contract`, `PaperlessBilling`, `PaymentMethod`, `tenure`
- Billing: `MonthlyCharges`, `TotalCharges`

**Output:**
- Whether the customer is likely to churn or continue
- Confidence percentage of the prediction

---

## Installation & Usage

### Prerequisites

```bash
Python 3.7+
```

### 1. Clone the repository

```bash
git clone https://github.com/your-username/telco-churn-prediction.git
cd telco-churn-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Key dependencies:

```
flask
pandas
scikit-learn
imbalanced-learn
numpy
seaborn
matplotlib
pickle5
```

### 3. Run the Flask app

```bash
python app.py
```

Then open your browser and navigate to `http://127.0.0.1:5000/`

---

## Key Insights

From the EDA, the strongest churn indicators are:

**🔴 High churn associated with:**
- Month-to-month contracts
- No online security or tech support
- First year of subscription (low tenure)
- Fibre optic internet service
- High monthly charges

**🟢 Low churn associated with:**
- Long-term contracts (1 or 2 year)
- No internet service subscription
- Customers engaged for 5+ years

**⚪ Negligible impact on churn:**
- Gender
- Availability of phone service
- Number of multiple lines

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data Analysis | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, imbalanced-learn |
| Web Framework | Flask |
| Model Serialisation | Pickle |

---

## License

This project is open-source and available under the [MIT License](LICENSE).
