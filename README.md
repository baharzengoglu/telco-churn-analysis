# Telco Customer Churn Analysis

## 📌 Project Overview
This project analyzes customer churn behavior using the Telco dataset. The goal is to identify key drivers influencing customer attrition and provide business-oriented recommendations.

## 📊 Dataset
- 7,032 customers
- 21 original features
- Target variable: Churn (Yes/No)

## 🔎 Key Insights
- Month-to-month customers show significantly higher churn rates.
- Long-term contracts strongly reduce churn risk.
- Fiber internet and electronic check payment users show higher churn tendency.
- Customers with lower tenure are more likely to churn.

## 🤖 Model
Logistic Regression  
ROC-AUC: 0.83  
Recall (optimized threshold): 76%

## 💡 Business Recommendations
- Promote long-term contracts.
- Target fiber and month-to-month customers with retention campaigns.
- Focus on early-stage customer engagement.

## 📊 Key Visualizations

### Contract vs Churn
![Contract vs Churn](images/contract_vs_churn.png)

### Tenure by Churn
![Tenure by Churn](images/tenure_by_churn.png)

### Monthly Charges by Churn
![Monthly Charges by Churn](images/monthly_charges_by_churn.png)
