# 🚀 Machine Learning Model for Expense Categorization

## 📌 Overview

This project presents a **machine learning-based solution for categorizing organizational expenses** into three meaningful categories: **Low, Medium, and High**.

The system leverages historical transaction data and applies supervised learning techniques to automatically classify expenses, enabling organizations to gain **data-driven insights** and improve financial decision-making.

---

## 🎯 Problem Statement

Modern organizations deal with large volumes of procurement and expense data involving multiple suppliers, items, and fluctuating costs.

Manual or rule-based categorization:

* ❌ Is time-consuming
* ❌ Lacks adaptability
* ❌ Fails to capture complex patterns

This leads to:

* Poor cost control
* Inefficient budgeting
* Missed optimization opportunities

---

## 💡 Proposed Solution

This project develops a **supervised machine learning model** that learns from historical data to automatically categorize expenses into:

* 🟢 Low
* 🟡 Medium
* 🔴 High

The model identifies hidden patterns in:

* Transaction dates
* Items and suppliers
* Cost statistics (mean and standard deviation)

This enables accurate, scalable, and adaptive expense classification.

---

## ⚙️ System Workflow

1. **Data Collection**

   * Monthly transaction datasets merged into a unified dataset

2. **Data Preprocessing**

   * Handling missing values
   * Encoding categorical features (Item, Supplier, Category)
   * Converting Date to numerical format (Unix timestamp)
   * Feature scaling using StandardScaler

3. **Class Imbalance Handling**

   * SMOTE (Synthetic Minority Oversampling Technique)
   * RandomOverSampler (fallback method)

4. **Model Training**

   * Random Forest Classifier (primary model)
   * Naive Bayes Classifier (baseline comparison)

5. **Model Evaluation**

   * Accuracy Score
   * Precision, Recall, F1-score
   * Confusion Matrix
   * ROC Curve (multi-class)

---

## 🧠 Machine Learning Models

### 🌲 Random Forest

* Ensemble learning method using multiple decision trees
* Handles complex feature interactions
* Provides high accuracy and feature importance

### 📊 Naive Bayes

* Probabilistic classifier based on Bayes’ theorem
* Fast and computationally efficient
* Used as a baseline comparison model

---

## 📊 Features Used

* **Date** → converted to timestamp
* **Item** → product/service identifier
* **Supplier/Note** → supplier information
* **Item_Mean** → average historical cost
* **Item_StdDev** → cost variation

### 🎯 Target Variable

* **Amount_Category** → Low / Medium / High

---

## 📈 Results & Evaluation

The model performance is evaluated using:

* ✅ Accuracy Score
* ✅ Classification Report (Precision, Recall, F1-score)
* ✅ Confusion Matrix
* ✅ ROC Curve

### 📊 Key Insights:

* Random Forest outperforms Naive Bayes in accuracy
* Feature importance highlights key cost-driving factors
* Balanced dataset improves prediction fairness

---


## 🛠️ Tech Stack

* **Programming Language:** Python
* **Libraries:**

  * pandas
  * numpy
  * scikit-learn
  * imbalanced-learn (SMOTE)
  * matplotlib
  * seaborn

---

## 🚀 Future Improvements

* 🔹 Deploy as a web application (Streamlit / Flask / FastAPI)
* 🔹 Real-time expense classification API
* 🔹 Integration with enterprise systems (ERP)
* 🔹 Advanced models (XGBoost, Deep Learning)
* 🔹 Explainable AI (SHAP / LIME)

---

## 💼 Business Impact

This system helps organizations:

* 💰 Identify high-cost suppliers and items
* 📊 Improve budgeting and financial planning
* 📈 Detect spending trends and anomalies
* 🤝 Optimize procurement strategies

---

## ⚠️ Limitations

* Works on historical data only (offline model)
* Not deployed for real-time usage
* Performance depends on data quality and feature design

This project demonstrates a **complete machine learning pipeline**, from data preprocessing to model evaluation, applied to a **real-world business problem**. It highlights the practical use of AI in improving financial decision-making and operational efficiency.
