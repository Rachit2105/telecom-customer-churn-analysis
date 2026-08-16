# 📊 Telecom Customer Churn Analysis

## 📌 Project Overview

This project analyzes customer churn in a telecommunications company using **Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn**.

The main objective is to identify the key factors that influence customer churn and build a machine learning model that can predict whether a customer is likely to leave the company.

The project combines **Exploratory Data Analysis (EDA), data preprocessing, feature engineering, statistical analysis, and machine learning** to generate actionable business insights.

---

## 🎯 Objectives

* Understand the factors contributing to customer churn.
* Perform data cleaning and preprocessing.
* Explore relationships between customer attributes and churn.
* Identify important features associated with churn.
* Build and compare multiple machine learning models.
* Evaluate model performance using classification metrics.
* Generate business insights that can help improve customer retention.

---

## 🗂️ Dataset

The dataset contains customer-level information including:

* Customer demographics
* Contract details
* Internet and phone services
* Tenure
* Monthly charges
* Total charges
* Additional services
* Churn status

The target variable is:

**`Churn`** — whether the customer has left the company.

---

## 🔍 Exploratory Data Analysis

Several analyses were performed to understand customer behavior and churn patterns.

### Key areas explored:

* Contract type vs Churn
* Internet service vs Churn
* Tenure vs Churn
* Monthly charges vs Churn
* Total charges vs Churn
* Customer services vs Churn
* Distribution of numerical variables
* Correlation between features

Visualizations were created using **Matplotlib and Seaborn**.

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

* Removed unnecessary `customerID` column.
* Converted `TotalCharges` from object/string to numeric.
* Handled missing values.
* Converted categorical variables into numerical representations.
* Encoded binary categorical features.
* Checked for outliers using the **IQR method**.
* Standardized numerical features where required for machine learning.

---

## 🤖 Machine Learning

Multiple classification algorithms were trained and compared.

### Models Used

| Model               | Accuracy |
| ------------------- | -------: |
| Logistic Regression |     ~81% |
| Random Forest       |     ~78% |
| Decision Tree       |     ~71% |

### Best Performing Model

**Logistic Regression** performed the best among the tested models, achieving approximately **81% accuracy**.

A classification report and confusion matrix were also used to evaluate model performance beyond accuracy.

---

## 📈 Feature Analysis

Feature coefficients from Logistic Regression were analyzed to understand which factors were associated with higher or lower churn.

This helped identify the most influential customer characteristics and translate the machine learning results into meaningful business insights.

---

## 💡 Key Business Insights

The analysis indicates that:

* Customers on **short-term/month-to-month contracts** are more likely to churn.
* Customers with **higher monthly charges** show greater churn tendency.
* Customers with **shorter tenure** are more likely to leave.
* Long-term contracts are generally associated with better customer retention.
* Certain service combinations show different churn patterns.
* Customer characteristics can be used to identify groups that may require targeted retention strategies.

These insights can help telecom companies focus their retention efforts on customers who are more likely to churn.

---

## 💼 Business Recommendations

Based on the analysis, a telecom company could:

1. **Encourage long-term contracts** through discounts and additional benefits.
2. **Target new customers** with onboarding and engagement programs.
3. Provide personalized offers to customers with **high monthly charges**.
4. Identify high-risk customers using the churn prediction model.
5. Use targeted retention campaigns instead of offering incentives to every customer.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook
* Git & GitHub

---

## 📁 Project Structure

```text
Telecom-Customer-Churn-Analysis/
│
├── Telecom_Churn_Analysis.ipynb
├── README.md
└── dataset/
    └── telecom_churn.csv
```

---

## 🚀 Project Workflow

```text
Raw Dataset
     ↓
Data Cleaning
     ↓
Exploratory Data Analysis
     ↓
Feature Engineering
     ↓
Encoding & Scaling
     ↓
Train-Test Split
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Feature Analysis
     ↓
Business Insights
```

---

## 📌 Conclusion

This project demonstrates how customer data can be used to understand churn behavior and support data-driven business decisions.

By combining **EDA, machine learning, and feature analysis**, the project identifies important churn drivers and provides actionable recommendations for improving customer retention.

---

## 👨‍💻 Author

**Rachit Gupta**

B.Tech Computer Science Engineering

**Skills:** Python, Pandas, NumPy, SQL, Machine Learning, Data Analysis, Matplotlib, Seaborn, Scikit-learn
