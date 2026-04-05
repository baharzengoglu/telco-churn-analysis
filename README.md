# Telco Customer Churn Analysis

## Project Overview
This project analyzes customer churn behavior to identify key drivers of customer attrition and generate actionable insights to improve retention.

## Business Problem 
Customer churn leads to significant revenue loss in telecom companies.
This project aims to identify high-risk customer segments and understand the factors driving churn in order to reduce customer loss.

## Dataset
- 7,032 customers
- 21 original features
- Target variable: Churn (Yes/No)

## Key Insights, Impact & Actions

1. High Churn in Month-to-Month Contracts
Customers with month-to-month contracts show significantly higher churn rates.
👉 Impact: High risk of losing low-commitment customers, leading to unstable revenue
👉 Action: Encourage long-term contracts through discounts or bundled offers

2. Long-Term Contracts Reduce Churn
Customers with long-term contracts have significantly lower churn rates.
👉 Impact: More stable and predictable revenue stream
👉 Action: Promote yearly or multi-year subscription plans

3. Higher Churn in Fiber Internet Users
Fiber internet users tend to churn more compared to other service types.
👉 Impact: Possible dissatisfaction or pricing sensitivity
👉 Action: Improve service quality or review pricing strategy

4. Low Tenure Customers Are More Likely to Churn
New customers are more likely to leave early.
👉 Impact: Inefficient customer acquisition cost
👉 Action: Improve onboarding experience and early-stage engagement

## Model
Logistic Regression  
ROC-AUC: 0.83  
Recall (optimized threshold): 76%

## Business Recommendations
- Focus retention strategies on high-risk segments
- Improve onboarding processes
- Develop long-term engagement strategies

## Tools & Skills (Araçlar ve Yetkinlikler)
Python (Pandas, Scikit-learn)
Data Analysis
Machine Learning
Feature Engineering

## Key Visualizations

### Contract vs Churn
![Contract vs Churn](images/contract_vs_churn.png)

### Tenure by Churn
![Tenure by Churn](images/tenure_by_churn.png)

### Monthly Charges by Churn
![Monthly Charges by Churn](images/monthly_charges_by_churn.png)
