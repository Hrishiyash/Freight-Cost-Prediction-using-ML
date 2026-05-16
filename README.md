# Predicting Freight Cost using Machine Learning

## Overview

This project focuses on predicting freight costs for vendor invoices using machine learning techniques and exploratory data analysis.

Freight cost is a critical component of supply chain and inventory management. Incorrect freight estimation can affect:

* Profit margins
* Budget planning
* Inventory costing
* Vendor negotiations
* Operational forecasting

The project analyzes vendor invoice data stored in a SQLite database and builds a predictive model to estimate freight expenses based on transactional features such as quantity and dollar amount.

---

## Objectives

* Analyze relationships between freight cost and purchasing metrics.
* Identify factors affecting transportation expenses.
* Build a machine learning model for freight cost prediction.
* Perform exploratory data analysis and feature engineering.
* Generate insights useful for supply chain optimization.

---

## Tech Stack

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **SQLite**
* **Scikit-learn**
* **Jupyter Notebook**

---

## Project Structure

```bash
├── Predicting Freight Cost.ipynb
├── inventory.db
├── README.md
```

---

## Dataset Information

The project uses vendor invoice and inventory transaction data stored in a SQLite database.

Key attributes analyzed include:

* Quantity
* Freight Cost
* Dollars
* Vendor-related transaction details

The dataset is loaded directly from the database using SQL queries.

---

## Project Workflow

### Step 1: Import Libraries

Python libraries for data manipulation, visualization, database handling, and machine learning are imported.

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
import sqlite3
```

---

### Step 2: Connect to SQLite Database

The notebook connects to the inventory database and extracts tables using SQL queries.

```python
sqlite3.connect()
```

This enables direct analysis of vendor invoice records.

---

### Step 3: Exploratory Data Analysis (EDA)

The project investigates relationships between:

* Quantity
* Freight
* Dollars

Correlation analysis and scatter plots are used to identify trends and dependencies.

---

### Step 4: Correlation Analysis

A heatmap is created to visualize correlations among numerical variables.

Key observation:

* Freight cost shows strong dependency on purchase quantity and invoice amount.

---

### Step 5: Freight Cost Efficiency Analysis

The notebook calculates:

```python
freight_per_unit = Freight / Quantity
```

This helps analyze:

* Bulk order transportation efficiency
* Cost behavior for low-volume vs high-volume purchases

### Insight

Bulk quantity orders generally result in lower freight cost per unit compared to smaller orders.

---

### Step 6: Feature Selection

Features are prepared for machine learning.

Example:

```python
X = vendor_df[['Dollars']]
y = vendor_df['Freight']
```

---

### Step 7: Model Preparation

The dataset is prepared for training and testing.

Tasks include:

* Feature-target separation
* Data splitting
* Model training
* Prediction generation

---

## Key Concepts Covered

* Exploratory Data Analysis (EDA)
* Freight Cost Prediction
* Correlation Analysis
* Feature Engineering
* Cost Optimization
* Supply Chain Analytics
* Regression Modeling
* SQLite Database Handling

---

## Visualizations Included

* Correlation Heatmap
* Scatter Plots
* Freight Cost Distribution Analysis
* Quantity vs Freight Trend Analysis

---

## Results and Insights

The project demonstrates how machine learning and data analysis can help:

* Predict freight expenses more accurately
* Understand transportation cost behavior
* Optimize bulk purchasing decisions
* Support budgeting and supply chain planning

Key findings include:

* Freight cost increases with quantity and transaction value.
* Bulk purchases reduce average freight cost per unit.
* Invoice amount is a strong predictor of freight expenses.

---

## Learning Outcomes

Through this project, the following skills were practiced:

* SQL database querying
* Data preprocessing
* Exploratory data analysis
* Business cost analysis
* Machine learning workflow
* Data visualization
* Predictive analytics

---

## Future Enhancements

* Use multiple regression models for comparison
* Add model evaluation metrics such as RMSE and R²
* Build an automated freight forecasting dashboard
* Include advanced feature engineering
* Deploy the model using Flask or Streamlit

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
```

Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Run the notebook:

```bash
jupyter notebook
```

---

## Author

Rishikant Tiwary

B.Tech in Computer Science and Engineering

Focused on:

* Data Science
* Machine Learning
* SQL
* Python
* Supply Chain Analytics
* Predictive Modeling

---

## Acknowledgment

This project was implemented as part of hands-on practice in predictive analytics, supply chain analysis, and machine learning using Python and SQL-based inventory datasets.
