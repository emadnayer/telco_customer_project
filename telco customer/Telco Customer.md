# 📊 Telco Customer Churn Prediction

A complete end-to-end Machine Learning project for predicting customer churn in a telecommunications company. The project covers the entire data science workflow, from data preprocessing and exploratory data analysis (EDA) to feature engineering, model training, evaluation, and interpretation.

---

## 🚀 Project Overview

Customer churn is one of the biggest challenges for subscription-based businesses. This project aims to predict whether a customer is likely to leave the company based on demographic information, account details, and subscribed services.

By identifying customers at risk of churn, businesses can implement targeted retention strategies and reduce customer loss.

---

## 📂 Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer information such as:

* Customer demographics
* Contract type
* Internet service
* Payment method
* Monthly and total charges
* Tenure
* Customer churn status

---

## 🛠️ Project Workflow

### 1. Data Preprocessing

* Data cleaning
* Handling missing values
* Feature encoding
* Feature scaling
* Class imbalance handling using **SMOTE**

### 2. Exploratory Data Analysis (EDA)

Performed extensive visual analysis to understand customer behavior and churn patterns.

Key findings include:

* Month-to-month contracts have the highest churn rate.
* Fiber Optic customers are more likely to churn.
* Customers with shorter tenure are at higher risk.
* Electronic Check payment method is associated with increased churn.

### 3. Feature Engineering

Created additional features to improve model performance:

* **NumServices** – Number of subscribed services.
* **high_risk** – High-risk customer indicator.

### 4. Machine Learning Models

The following models were trained and compared:

* Logistic Regression
* Random Forest
* Gradient Boosting
* XGBoost

Hyperparameter tuning was performed to improve model performance.

---

## 📈 Model Performance

### Best Model Results

| Metric    | Score     |
| --------- | --------- |
| Accuracy  | **73%**   |
| Precision | **0.50**  |
| Recall    | **0.81**  |
| F1-Score  | **0.62**  |
| ROC-AUC   | **0.836** |

The model achieved a strong ability to identify customers likely to churn while maintaining good overall discrimination performance.

---

## 📊 Evaluation

The project includes:

* Confusion Matrix
* Classification Report
* ROC Curve
* ROC-AUC Score
* Permutation Feature Importance

---

## 🔑 Key Business Insights

* Customers with month-to-month contracts are significantly more likely to churn.
* Longer customer tenure strongly reduces churn probability.
* Fiber Optic internet users exhibit higher churn rates.
* Payment method plays an important role in customer retention.
* These insights can help businesses design targeted retention campaigns and reduce customer attrition.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* imbalanced-learn (SMOTE)

---

## 📁 Repository Structure

```text
├── Telco_Customer_Churn.ipynb
├── README.md
├── dataset.csv
└── images/
```

---

## 🎯 Future Improvements

* Deploy the model using Streamlit or Flask.
* Perform threshold optimization.
* Apply SHAP for model explainability.
* Experiment with ensemble and stacking techniques.

---

## 👤 Author

**Emad Nayer**

Aspiring Data Scientist | Machine Learning | Data Analysis | Python | SQL | Power BI

---

⭐ If you found this project useful, consider giving it a star!
