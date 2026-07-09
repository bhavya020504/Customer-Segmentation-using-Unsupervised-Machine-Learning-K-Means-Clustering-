# Customer-Segmentation-using-Unsupervised-Machine-Learning-K-Means-Clustering-


## 📌 Project Overview

Customer segmentation is a technique used to group customers based on similar purchasing behavior. Businesses can use these segments to improve marketing strategies, personalize offers, retain customers, and increase sales.

In this project, an end-to-end Machine Learning pipeline was developed using the **Online Retail II Dataset**. The raw transaction-level data was cleaned, transformed into customer-level features, and clustered using the **K-Means Clustering** algorithm.

---

## 🎯 Project Objective

The objective of this project is to identify different customer segments based on purchasing behavior using **Unsupervised Machine Learning**.

The project answers questions such as:

- Which customers spend the most?
- Which customers purchase frequently?
- Which customers have become inactive?
- Which customers are likely to be loyal customers?

---

## 📂 Dataset

- **Dataset:** Online Retail II
- **Source:** Kaggle
- **Type:** Transactional Retail Data
- **Learning Type:** Unsupervised Machine Learning

### Original Features

- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- Price
- Customer ID
- Country

---

# 🏗️ Project Workflow

```
Business Understanding
        ↓
Data Collection
        ↓
Exploratory Data Analysis (EDA)
        ↓
Data Preprocessing
        ↓
Feature Engineering
        ↓
Feature Scaling
        ↓
K-Means Clustering
        ↓
Model Evaluation
        ↓
Cluster Analysis
        ↓
Business Insights
```

---

# 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset exploration
- Data type inspection
- Missing value analysis
- Duplicate detection
- Statistical summary
- Distribution analysis
- Boxplot visualization
- Outlier detection using IQR

---

# 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records
- Handled missing values
- Converted InvoiceDate to datetime format
- Removed cancelled transactions
- Removed zero-price transactions
- Detected outliers using the IQR method
- Inspected outliers before deciding whether to retain or remove them

---

# ⚙️ Feature Engineering

Transaction-level data was converted into customer-level features.

### Engineered Features

- **TotalAmount** = Quantity × Price
- **Recency**
- **Frequency**
- **Monetary**
- **Average Order Value**
- **Unique Products**

These features summarize customer purchasing behavior and serve as inputs to the clustering model.

---

# 📏 Feature Scaling

The engineered features were standardized using **StandardScaler**.

Feature scaling ensures that all features contribute equally to the K-Means distance calculations.

---

# 🤖 Machine Learning Model

**Algorithm Used**

- K-Means Clustering

Since no target variable exists, K-Means was chosen to group customers with similar purchasing behavior.

---

# 📈 Model Evaluation

The optimal number of clusters was determined using:

- Elbow Method
- Silhouette Score

These methods helped identify the most appropriate number of customer segments.

---

# 📊 Customer Segments

The clustering model identified customer groups based on purchasing behavior, including:

- High-value customers
- Regular customers
- Frequent shoppers
- Low-value customers
- Inactive customers

These segments can support personalized marketing campaigns and customer retention strategies.

---

# 💼 Business Applications

The results of this project can be used for:

- Customer segmentation
- Personalized marketing
- Loyalty programs
- Customer retention
- Product recommendations
- Targeted promotions
- Business decision-making

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

# 📚 Machine Learning Concepts Covered

- Unsupervised Learning
- Customer Segmentation
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Missing Value Handling
- Duplicate Handling
- Outlier Detection
- Feature Engineering
- Feature Scaling
- StandardScaler
- K-Means Clustering
- Elbow Method
- Silhouette Score
- Cluster Interpretation

---

# 📁 Project Structure

```
Customer-Segmentation/
│
├── dataset/
│   └── online_retail_II.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Data_Preprocessing.ipynb
│   ├── 03_Feature_Engineering.ipynb
│   ├── 04_Model_Building.ipynb
│
├── cleaned_dataset.csv
├── customer_features.csv
├── README.md
```

---

# 🎯 Conclusion

This project demonstrates an end-to-end Machine Learning workflow, from raw retail transaction data to meaningful customer segments using K-Means clustering.

The engineered customer features enabled effective segmentation, providing valuable insights into purchasing behavior that can support business growth through targeted marketing and improved customer relationship management.

---

## 👨‍💻 Author

**Bhavya P**

Aspiring Data Analyst | Machine Learning Enthusiast

Skills:
Python • SQL • Power BI • Machine Learning • Data Analysis • Pandas • Scikit-learn
