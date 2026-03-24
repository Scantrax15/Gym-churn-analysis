# 🏋️‍♂️ Customer Churn Analysis — Model Fitness

## 📌 Project Description

This project analyzes customer behavior at Model Fitness, a gym chain, to understand and reduce customer churn.

Using data analysis, machine learning, and customer segmentation techniques, we identify key factors influencing churn and propose actionable business strategies.

---

## 🎯 Objective

* Predict customer churn for the next month
* Identify key factors driving churn
* Segment customers into meaningful groups
* Provide actionable recommendations to improve retention

---

## 📊 Dataset

The dataset contains customer information, including:

* Demographics (age, gender)
* Membership details (contract duration, remaining time)
* Behavior (visit frequency, group classes)
* Spending on additional services
* Churn indicator (target variable)

---

## 🔍 Project Workflow

### 1. Exploratory Data Analysis (EDA)

* Analyzed distributions and feature behavior
* Compared churned vs retained customers
* Identified key patterns in engagement and contract features
* Built correlation matrix to detect relationships

### 2. Predictive Modeling

* Models used:

  * Logistic Regression
  * Random Forest
* Evaluation metrics:

  * Accuracy
  * Precision
  * Recall

### 3. Customer Segmentation

* Standardized data
* Applied hierarchical clustering (dendrogram)
* Used K-Means (k=5) to segment customers
* Analyzed cluster characteristics and churn rates

---

## 🤖 Model Results

**Logistic Regression performed best:**

* Accuracy: 0.9225
* Precision: 0.854
* Recall: 0.828

The model effectively identifies customers at risk of churn.

---

## 🧠 Key Insights

* Customer engagement is the strongest predictor of retention
* Long-term contracts significantly reduce churn
* Customers with low lifetime and low visit frequency are at highest risk
* Behavioral features are more important than demographic ones

---

## 💡 Business Recommendations

* Increase customer engagement through incentives and programs
* Promote long-term memberships
* Target high-risk customers with retention campaigns
* Improve accessibility for customers living farther away

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn
* Scikit-learn
* SciPy

---

## 🚀 How to Run the Project

1. Clone the repository
2. Create a virtual environment
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the Jupyter Notebook

---

## 📌 Author

Jorge Moncisvais
