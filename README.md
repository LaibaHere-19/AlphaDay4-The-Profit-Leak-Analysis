# 📊 Sales vs Profit Correlation Analysis (Day 4 Challenge)

## 📌 Project Overview

This project focuses on uncovering **hidden profit patterns** within sales data.
While high sales volume often looks impressive, it does not always guarantee profitability.

Using data visualization techniques, this analysis explores the relationship between **Sales** and **Profit** to identify:

* Profit trends
* Loss-making transactions
* High-risk outliers

---

## 🎯 Objective

The main goal of this project is to answer a critical business question:

> **"Do higher sales always lead to higher profit?"**

---

## 🧠 Key Analysis Performed

* Scatter plot visualization of **Sales vs Profit**
* Regression trendline to observe correlation
* Zero-profit baseline to highlight losses
* Identification of outliers and anomalies

---

## 🛠️ Tools & Technologies

* Python 🐍
* Pandas (Data Handling)
* Matplotlib (Visualization)
* Seaborn (Statistical Plotting)
* Google Colab (Development Environment)

---

## 📂 Dataset

* **File Used:** `cleaned_sales_data_v2.csv`
* The dataset was preprocessed and cleaned in earlier steps.
* Key columns used:

  * `Sales` → Total transaction value
  * `Profit` → Net gain/loss per transaction

---

## 📈 Visualization Output

The final output is a high-quality scatter plot:

📌 **File:** `Sales_Profit_Correlation.png`

### What the Chart Shows:

* 🔵 Each dot represents a transaction
* 🔴 Red line shows the overall trend (correlation)
* ⚫ Dashed black line represents **zero profit baseline**

---

## 🔍 Insights & Findings

### 1. Trend Analysis

* The regression line indicates whether profit increases with sales.
* A positive slope suggests a healthy business model.

### 2. Loss-Making Transactions 🚨

* Data points below the zero line represent **negative profit**
* These transactions are critical and require investigation

### 3. Outliers Detection

* Points far on the right indicate **high sales volume**
* These must be checked:

  * Are they profitable?
  * Or causing major losses?

---

## 📊 Business Value

This analysis helps businesses:

* Identify products that generate losses
* Avoid misleading "high sales" assumptions
* Make data-driven pricing and discount decisions
* Improve overall profitability

---

## 🚀 How to Run the Project

1. Upload dataset in Google Colab:

```python
from google.colab import files
files.upload()
```

2. Install and import libraries:

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

3. Load dataset:

```python
df = pd.read_csv('cleaned_sales_data_v2.csv')
```

4. Run visualization code (see notebook/script)

---

## 🏆 Portfolio Highlight

> Conducted data-driven correlation analysis to evaluate the relationship between sales and profitability,
 identifying loss-making transactions and hidden risks using Seaborn visualizations with a zero-profit benchmark.

---

## 📌 Future Improvements

* Add category-wise profit analysis
* Build interactive dashboards (Plotly / Power BI)
* Perform predictive modeling on profit trends

---

## 👩‍💻 Author

**Laiba Amjad**
Aspiring Data Scientist | Python & Data Analysis Enthusiast

---

## ⭐ Final Note

This project demonstrates how **data visualization is not just about charts**, but about extracting **real business intelligence** that drives smarter decisions.
