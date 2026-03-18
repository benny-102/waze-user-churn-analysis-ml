# Waze User Engagement & Churn Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-lightgrey)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-teal)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green)
![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

## 📊 Project Overview

This project explores user behavior patterns in a navigation application to understand the key drivers of user churn and engagement.

The goal is to move beyond simple reporting and uncover **actionable insights** that can help improve user retention and product usage.

The project combines:

* Exploratory Data Analysis (EDA) using Python
* Interactive dashboard development using Power BI
* Machine learning (exploratory) to understand predictive patterns in churn

---

## 🎯 Objectives

* Analyze user engagement patterns
* Identify behavioral differences between churned and retained users
* Explore predictive signals of churn using machine learning
* Provide business recommendations to improve user retention

---

## 🗂️ Dataset Description

The dataset contains user-level behavioral metrics such as:

* Sessions
* Drives
* Total navigation activities
* Driving duration and distance
* Activity days
* Device type (Android / iPhone)
* Driver status (professional vs non-professional)
* Churn label (retained vs churned)

---

## 🔍 Exploratory Data Analysis (EDA)

Key steps performed:

* Data cleaning and preprocessing
* Encoding categorical variables
* Distribution analysis (skewness and histograms)
* Outlier detection
* Correlation analysis between features

### Key Observations

* Many features are **right-skewed**, indicating a small group of highly active users
* Strong positive relationships exist between:

  * Sessions and drives
  * Driving duration and distance
* Churned users generally show **lower engagement levels**

---

## 📈 Power BI Dashboard

An interactive dashboard was created to communicate insights clearly and effectively.

### Dashboard Highlights

* Total users and churn rate overview
* User distribution by device type
* Activity distribution across days
* Churn rate comparison by device
* Average sessions and drives by churn status
* Relationship between sessions and drives

### Key Insights

* Users with higher engagement (sessions, drives) are **less likely to churn**
* Engagement is a stronger indicator of retention than device type
* Low-activity users represent the highest churn risk segment

---

## 🤖 Machine Learning (Exploratory)

Machine learning techniques were explored to better understand patterns related to churn.

### What was done

* Feature selection and preparation
* Train-test split
* Model training using:

  * Logistic Regression
  * Random Forest
  * XGBoost (with GridSearchCV tuning)
* Model evaluation using:

  * Accuracy
  * Precision
  * Recall
  * F1-score

### Key Takeaways

* Tree-based models performed better than linear models
* Engagement-related features were the most important predictors
* The model confirmed that churn is **strongly linked to user activity levels**

> **Note:** The machine learning component was used for exploratory analysis and understanding patterns, not for production deployment.

---

## 📌 Feature Importance Insights

* Sessions and drives are the strongest predictors of churn
* Users with fewer activity days are more likely to churn
* Behavioral engagement outweighs device or user type

---

## 💡 Business Recommendations

Based on the analysis, the following actions are recommended:

### 1. Improve User Engagement

* Introduce incentives for frequent app usage
* Encourage daily interaction through reminders and notifications

### 2. Early Churn Detection

* Identify low-activity users early
* Trigger targeted re-engagement strategies

### 3. Personalized Experience

* Recommend features based on user behavior
* Tailor onboarding for new users

### 4. Retention Campaigns

* Focus on users with low sessions and activity days
* Use in-app messages or promotions to re-engage them

### 5. Product Optimization

* Improve features that encourage consistent usage
* Reduce friction in navigation and user experience

---

## 🛠️ Tools & Technologies

* Python (Pandas, NumPy, Matplotlib, Seaborn)
* Scikit-learn, XGBoost
* Power BI
* Jupyter Notebook

---

## 📁 Project Structure

```
waze-user-churn-analysis-ml/
│
├── data/
│   └── waze_dataset.csv
│
├── notebook/
│   └── waze_analysis.ipynb
│
├── dashboard/
│   └── waze_dashboard.pbix
│
├── images/
│   └── dashboard_screenshot.png
│
├── README.md
└── requirements.txt
```

---

## 📸 Dashboard Preview

![Dashboard Preview](images/dashboard_screenshot.png)

---

## 🚀 Key Skills Demonstrated

* Data cleaning and preprocessing
* Exploratory data analysis
* Data visualization (Power BI)
* Basic machine learning modeling
* Feature importance interpretation
* Translating data into business insights

---

## 📌 Conclusion

This project demonstrates how user behavior data can be used to understand churn and guide decision-making.

By combining data analysis, visualization, and exploratory machine learning, the project provides a clear path from raw data to **actionable business insights** that can improve user retention and engagement.

---

## 👤 Author

**Benny Adenugba-Omonubi**
AI/ML Developer | Data Analyst
