# Customer Churn Prediction using PySpark

## Project Overview
An end-to-end data analysis project focused on predicting customer churn for an e-commerce bank. The goal was to identify at-risk customers and provide actionable insights to improve retention. This project was completed using **PySpark** in Google Colab.

## The 4-Stage Analytics Lifecycle

### 1. Descriptive Analysis (What happened?)
- Loaded a dataset of **10,000 customers**.
- Found that the overall churn rate is **20.37%** (2,037 customers churned vs. 7,963 stayed).

### 2. Diagnostic Analysis (Why did it happen?)
- Cleaned the data using PySpark (handled missing values).
- Used `StringIndexer` to convert categorical variables (Geography, Gender) into numerical formats for machine learning.
- Selected key features for analysis: Credit Score, Age, Tenure, Balance, Number of Products, Active Member Status, and Estimated Salary.

### 3. Predictive Analysis (Who will churn?)
- Split the data into Training (80%) and Testing (20%) sets.
- Built a **Logistic Regression** model using PySpark ML.
- **Model Evaluation:** 
  - **Accuracy:** 80.74%
  - **AUC Score:** 0.7562

### 4. Prescriptive Analysis (What should we do?)
- Visualized actual vs. predicted churn using Matplotlib.
- Generated individual customer risk probabilities (e.g., flagging customers with >50% churn probability).
- **Recommendation:** The business can use this model to automatically flag high-risk customers and trigger retention campaigns (e.g., special offers or check-in calls) before they leave.

## Tools Used
- **Python** (PySpark, Pandas, Matplotlib)
- **Google Colab**

## View the Code
👉 [Click here to view the full PySpark notebook in Google Colab](https://share.google/ngDbg7NUXRRGlS7Wt)
