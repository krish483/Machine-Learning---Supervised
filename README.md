# 🤖 Supervised Learning Projects (End-to-End ML Pipeline)

This repository contains **two supervised machine learning projects** that demonstrate the complete workflow from:

* Data Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Model Building
* Model Evaluation

---

# 📁 Project Structure

```bash
├── Insurance 2 supervised.ipynb        # Project 1: Insurance Cost Prediction (ML)
├── notebook for supervised learning.ipynb   # Project 2: Car Price Prediction
├── README.md
```

---

# 🚀 Project 1: Insurance Cost Prediction (Supervised Learning)

## 📌 Objective

To build a **machine learning model** that predicts **insurance charges** based on:

* Age
* BMI
* Smoking habits
* Number of children
* Region & gender

---

## 📥 Step 1: Import Libraries

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')
```

---

## 📊 Step 2: Load Dataset

```python
df = pd.read_csv("insurance.csv")
```

---

## 🔍 Step 3: Exploratory Data Analysis (EDA)

* Dataset overview (`shape`, `info`, `describe`)
* Distribution analysis of features
* Correlation analysis
* Identifying key drivers of insurance charges

---

## 🧹 Step 4: Data Preprocessing

* Handling categorical variables (Encoding)
* Checking missing values
* Feature selection
* Data transformation for model readiness

---

## ⚙️ Step 5: Model Building

Applied multiple supervised learning algorithms such as:

* Linear Regression
* Possibly other regression models (depending on notebook implementation)

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
```

---

## 📏 Step 6: Model Evaluation

* Train-test split applied
* Model performance evaluated using:

  * R² Score
  * Mean Squared Error (MSE)

---

## 💡 Key Insights

* Smoking is the most significant factor affecting insurance cost
* BMI and age contribute strongly to predictions
* Model successfully captures cost patterns

---

# 🚗 Project 2: Car Price Prediction (Supervised Learning)

## 📌 Objective

To predict **car prices** using machine learning based on:

* Year
* Engine size
* Mileage
* Fuel type
* Transmission

---

## 📥 Step 1: Load Dataset

```python
df = pd.read_csv("ford.csv")
```

---

## 🔍 Step 2: Data Understanding

* Dataset structure and summary
* Feature types identification
* Initial observations

---

## 📊 Step 3: Exploratory Data Analysis

* Distribution of price and numerical features
* Relationship between features and price
* Correlation heatmap

---

## 🧹 Step 4: Data Cleaning & Preprocessing

* Handling missing values (if any)
* Encoding categorical variables
* Feature scaling (if applied)

---

## ⚙️ Step 5: Model Training

* Train-test split
* Applying regression models such as:

  * Linear Regression
  * Other ML algorithms (if included)

---

## 📏 Step 6: Model Evaluation

* Performance metrics used:

  * R² Score
  * Error metrics (MSE / RMSE)

---

## 💡 Key Insights

* Newer cars tend to have higher prices
* Mileage negatively impacts price
* Engine size and fuel type influence pricing

---

# 🛠️ Tools & Technologies Used

* Python 🐍
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

# 📌 How to Run This Project

1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo.git
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open Jupyter Notebook

```bash
jupyter notebook
```

4. Run notebooks:

* `Insurance 2 supervised.ipynb`
* `notebook for supervised learning.ipynb`

---

# 📊 Learning Outcomes

Through these projects, you will learn:

* End-to-end ML pipeline implementation
* Regression model building
* Feature importance understanding
* Data preprocessing techniques
* Real-world problem solving using ML

---

# 🙌 Conclusion

These projects demonstrate how raw data can be transformed into **predictive models** using supervised learning. They highlight:

* Importance of preprocessing
* Role of EDA in feature understanding
* Practical application of ML algorithms

---

⭐ If you found this helpful, consider giving this repo a star!
