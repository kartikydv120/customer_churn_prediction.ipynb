# 📉 Customer Churn Prediction

Predicts whether a telecom customer will churn using Machine Learning — Logistic Regression, Random Forest, and Gradient Boosting.

---

## 📌 Problem Statement

Customer churn is one of the biggest challenges in the telecom industry. This project builds a predictive model to identify customers likely to leave, enabling businesses to take proactive retention actions.

---

## 📂 Dataset

- **Source:** [Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Records:** 7,043 customers
- **Features:** 21 columns including contract type, monthly charges, tenure, internet service

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| ML Models | Logistic Regression, Random Forest, Gradient Boosting |
| Data Handling | Pandas, NumPy |
| Evaluation | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Environment | Google Colab |

---

## ⚙️ How It Works

1. Dataset downloaded directly via `kagglehub`
2. Categorical columns encoded, missing values handled
3. Features scaled using StandardScaler
4. Three models trained and compared using AUC-ROC
5. Feature importance extracted from Random Forest

---

## 📊 Results

| Model | AUC-ROC |
|---|---|
| Logistic Regression | ~0.84 |
| Random Forest | ~0.83 |
| Gradient Boosting | ~0.85 |

---

## 📈 Visualizations

- Churn distribution bar chart
- Monthly charges vs churn boxplot
- ROC curve comparison across all 3 models
- Top 12 feature importance chart
- Confusion matrix of best model

---

## 🚀 How to Run

1. Open `customer_churn_prediction.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Run all cells — dataset downloads automatically via `kagglehub`
3. All plots render inline

---

## 📁 Project Structure

```
customer-churn-prediction/
│
├── customer_churn_prediction.ipynb   # Main notebook
└── README.md                         # Project documentation
```

---

## 🔗 References

- [Kaggle Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- [Scikit-learn Documentation](https://scikit-learn.org/)
