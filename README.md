# 🧠 E-Commerce Product Analytics – End-to-End Data Science

This project demonstrates a **complete Data Science workflow** for analyzing and modeling e-commerce product data.  
It showcases the integration of **web scraping, data cleaning, SQL storage, exploratory analysis, clustering, hypothesis testing, classification, and hyperparameter tuning** — all within a single pipeline.

---

## 📚 Table of Contents
- [Overview](#overview)
- [Objectives](#objectives)
- [Project Workflow](#project-workflow)
- [Tech Stack & Libraries](#tech-stack--libraries)
- [Dataset](#dataset)
- [Steps Implemented](#steps-implemented)
  - [1️⃣ Web Scraping](#1️⃣-web-scraping)
  - [2️⃣ Data Cleaning & Preprocessing](#2️⃣-data-cleaning--preprocessing)
  - [3️⃣ SQL Data Storage](#3️⃣-sql-data-storage)
  - [4️⃣ Exploratory Data Analysis (EDA)](#4️⃣-exploratory-data-analysis-eda)
  - [5️⃣ Hypothesis Testing](#5️⃣-hypothesis-testing)
  - [6️⃣ Unsupervised Learning (K-Means Clustering)](#6️⃣-unsupervised-learning-k-means-clustering)
  - [7️⃣ Supervised Learning (Classification)](#7️⃣-supervised-learning-classification)
  - [8️⃣ Hyperparameter Tuning](#8️⃣-hyperparameter-tuning)
- [Results & Insights](#results--insights)
- [Visualizations](#visualizations)
- [How to Run](#how-to-run)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## 🧾 Overview
This **Capstone Project** focuses on analyzing e-commerce product data (Flipkart Laptops) to:
- Understand how **price, rating, and reviews** influence customer perception.
- Cluster products into **market segments**.
- Predict whether a product belongs to a **Budget** or **Premium** category.
- Validate relationships statistically using **T-Test** and **Chi-Square Test**.

---

## 🎯 Objectives
- Scrape real-world e-commerce product data.
- Clean and preprocess data for modeling.
- Store structured data in an SQL database.
- Perform **EDA** to uncover trends and patterns.
- Apply **K-Means Clustering** for unsupervised grouping.
- Conduct **Hypothesis Testing** for statistical validation.
- Train and tune **classification models** for product prediction.
- Generate meaningful **visual insights** for decision-making.

---

## 🧩 Project Workflow
```

📦 Web Scraping → 🧹 Data Cleaning → 💾 SQL Storage → 🔍 EDA → 📊 Hypothesis Testing
→ 🤖 Clustering → 🎯 Classification → ⚙️ Hyperparameter Tuning → 📈 Insights

````

---

## ⚙️ Tech Stack & Libraries
**Language:** Python  
**Environment:** VS Code / Jupyter Notebook (.ipynb)  
**Database:** SQLite (via SQLAlchemy)

**Libraries Used:**
- `pandas`, `numpy` – Data manipulation
- `requests`, `BeautifulSoup` – Web scraping
- `matplotlib`, `seaborn` – Data visualization
- `sqlalchemy` – SQL storage
- `scikit-learn` – ML models (KMeans, RandomForest, etc.)
- `xgboost` – Gradient boosting model
- `scipy` – Statistical tests (T-Test, Chi-Square)

---

## 💾 Dataset
**Source:** Flipkart “Laptops” search results (scraped via BeautifulSoup).  
**Attributes:**
- `Product_Name` – Laptop title  
- `Price` – Product price (₹)  
- `Rating` – Average rating  
- `Reviews` – Number of reviews  

Total Records: ~1,000+  

Stored in:  
`raw_products.csv` (local CSV) and `ecommerce_products.db` (SQLite)

---

## 🧱 Steps Implemented

### 1️⃣ Web Scraping
- Used `requests` + `BeautifulSoup` to extract product details (name, price, rating, reviews).
- Looped through 50 pages for comprehensive data coverage.
- Saved output as `raw_products.csv`.

---

### 2️⃣ Data Cleaning & Preprocessing
- Removed duplicates and missing values.  
- Cleaned currency (`₹`, `,`) and text noise.  
- Converted `Price`, `Rating`, `Reviews` → numeric format.  
- Handled nulls and standardized datatypes.  

**Key Code Snippet:**
```python
df['Price'] = df['Price'].replace('[₹,]', '', regex=True).astype(float)
df['Rating'] = df['Rating'].replace('[^0-9.]', '', regex=True).astype(float)
````

---

### 3️⃣ SQL Data Storage

* Stored cleaned data using **SQLAlchemy**:

```python
engine = create_engine('sqlite:///ecommerce_products.db', echo=False)
df.to_sql('products', con=engine, if_exists='replace', index=False)
```

* Verified with:

```sql
SELECT * FROM products LIMIT 10;
```

---

### 4️⃣ Exploratory Data Analysis (EDA)

* Visualized product **price distribution** and **rating relationship**.
* Identified top expensive products and overall market trends.

**Key Charts:**

* Histogram – Price Distribution
* Scatter Plot – Price vs Rating

---

### 5️⃣ Hypothesis Testing

#### 🔹 Independent T-Test

**Goal:** Check if mean ratings differ for high-priced vs low-priced products.

* **T-Statistic:** 4.644
* **P-Value:** 0.000
  ✅ **Result:** Reject H₀ → High-priced products have significantly higher ratings.

#### 🔹 Chi-Square Test

**Goal:** Test association between **Price Category** and **Cluster Group**.

* **Chi-Square:** 77.624
* **P-Value:** 0.000
  ✅ **Result:** Reject H₀ → Category and Cluster are significantly associated.

**Visualization:**
Bar chart comparing mean ratings of *High vs Low Price* products.

---

### 6️⃣ Unsupervised Learning (K-Means Clustering)

* Scaled features using `StandardScaler`.
* Determined optimal clusters using **Elbow Method (k=3)**.
* Visualized clusters using **PCA scatter plot**.

**Insights:**
Products were segmented into **Budget, Mid-range, Premium** categories.

---

### 7️⃣ Supervised Learning (Classification)

* Created labels (`Budget` vs `Premium`) based on median price.
* Models Trained:

  * Logistic Regression
  * SVM
  * k-NN
  * Random Forest
  * XGBoost

**Evaluation Metrics:** Accuracy, F1-Score

**Top Models:** ✅ XGBoost and Random Forest

**Visualization:** Accuracy & F1 comparison bar charts.

---

### 8️⃣ Hyperparameter Tuning

* Tuned **Random Forest** using GridSearchCV.
* Parameters: `n_estimators`, `max_depth`.
* Observed accuracy improvement after tuning.

**Visualization:**
Bar chart comparing *Before vs After Tuning* accuracy.

---

## 📊 Results & Insights

| Aspect                       | Insight                                       |
| ---------------------------- | --------------------------------------------- |
| 📈 Price–Rating Relationship | Higher-priced products get better ratings     |
| 🧩 Clustering                | Revealed 3 distinct market segments           |
| 🧪 Statistical Validation    | Both tests confirmed price-driven differences |
| 🤖 Model Accuracy            | XGBoost > Random Forest > SVM                 |
| ⚙️ Tuning Impact             | Increased model accuracy and stability        |

---

## 📈 Visualizations

* Price Distribution Histogram
* Price vs Rating Scatter Plot
* K-Means Elbow Method
* Cluster Visualization (PCA)
* Hypothesis Test Bar Charts
* Model Accuracy Comparison
* Tuning Improvement Chart

---

## 🧠 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/mohdrahman32/E-Commerce-Product-Analytics-End-to-End-Data-Science.git
   cd Ecommerce-Product-Analytics
   ```

2. Run the Jupyter Notebook:

   ```bash
   jupyter notebook Capstone.ipynb
   ```


---

## 🚀 Future Enhancements

* Add **sentiment analysis** on customer reviews.
* Implement **automated web scraping scheduler**.
* Deploy prediction dashboard using **Streamlit / Power BI**.
* Extend to multiple product categories for richer analysis.

---

## 👨‍💻 Author

**Abdul Rahman**
---

```
```
