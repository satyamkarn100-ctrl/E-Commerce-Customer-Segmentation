# 🛍️ E-Commerce Customer Segmentation

### Understanding Customer Behavior Through RFM Analysis & K-Means Clustering

An end-to-end unsupervised machine learning project that analyzes online retail transactions and groups customers into meaningful behavioral segments using **RFM Analysis and K-Means Clustering**.

The objective is to help e-commerce businesses understand customer purchasing behavior, identify high-value customers, recognize customers who may be at risk of churning, and develop more targeted marketing strategies.

---

## 📌 Project Overview

Customer segmentation helps businesses move beyond treating every customer equally.

In this project, transaction-level retail data is transformed into customer-level behavioral features using the RFM framework:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How frequently a customer purchases.
- **Monetary:** How much a customer spends.

These features are then processed and passed into a K-Means clustering model to discover distinct customer groups without using predefined labels.

The final segmentation identifies four customer categories:

| Customer Segment | Description |
|---|---|
| 🏆 Champions | High-value customers with strong purchasing activity. |
| 💙 Loyal | Customers showing consistent purchasing behavior. |
| 🟠 Needs Attention | Customers who may require targeted engagement. |
| 🔴 At Risk | Customers with declining or inactive purchasing behavior. |

---

## 📊 Dataset

**Dataset:** Online Retail II

**Source:** UCI Machine Learning Repository (accessed through Kaggle).

The analysis uses the first year of transaction data.

| Attribute | Value |
|---|---:|
| Total Transactions | 525,461 |
| Unique Customers | 4,383 |
| Unique Products | 4,681 |
| Countries | 40 |
| Invoices | 28,816 |
| Features | 8 |

**Date Range:** December 2009 – December 2010

### Dataset Features

- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- Price
- Customer ID
- Country

---

## ⚙️ Project Workflow

The project follows a structured machine learning pipeline:

**1. Data Loading & Exploration**

- Loaded transaction data using Pandas.
- Examined dataset structure, data types and statistical summaries.
- Identified missing values and potential data quality issues.
- Analyzed customer and transaction distributions.

**2. Data Cleaning & Preprocessing**

- Handled missing customer and product information.
- Examined return and cancellation transactions.
- Prepared transaction records for customer-level analysis.
- Calculated transaction-level revenue.

**3. Exploratory Data Analysis (EDA)**

- Analyzed purchasing behavior.
- Explored customer spending patterns.
- Examined transaction distributions.
- Visualized important business trends.

**4. RFM Feature Engineering**

Aggregated transaction data into three customer-level features:

- Recency
- Frequency
- Monetary

**5. Feature Transformation & Scaling**

- Applied `log1p` transformation to reduce skewness.
- Standardized RFM features using `StandardScaler`.
- Prepared the feature matrix for distance-based clustering.

**6. K-Means Clustering**

- Evaluated different cluster counts using the Elbow Method.
- Used Silhouette Score to evaluate cluster separation.
- Applied K-Means++ initialization.
- Selected four clusters for business interpretability.

**7. Customer Profiling & Visualization**

- Analyzed average RFM values for each cluster.
- Assigned meaningful business labels to clusters.
- Used PCA to reduce feature dimensions to two components for visualization.
- Compared customer segments through visual analysis.

---

## 🤖 Machine Learning Model

**Algorithm:** K-Means Clustering

K-Means is an unsupervised learning algorithm that groups customers based on similarities in their purchasing behavior.

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | K-Means++ |
| Number of Clusters | 4 |
| Random State | 42 |
| Initialization | K-Means++ |
| N_Init | 10 |
| Input Features | Recency, Frequency, Monetary |

### Model Evaluation

| Metric | Result |
|---|---:|
| Silhouette Score | 0.332 |
| Inertia | 3976.7 |
| PCA Component 1 Variance | 74.3% |
| PCA Component 2 Variance | 19.8% |
| Total PCA Variance | 94.1% |

The Silhouette Score indicates moderate-to-weak cluster separation, suggesting that customer groups have some overlap.

The model is therefore evaluated as a segmentation and business-analysis tool rather than a highly separated classification system.

---

## 📈 Customer Segmentation Results

The final model segments 4,312 customers into four behavioral groups.

| Segment | Customers |
|---|---:|
| Champions | 776 |
| Loyal | 949 |
| Needs Attention | 1,190 |
| At Risk | 1,397 |

### Business Applications

**Champions**
- Reward high-value customers.
- Introduce exclusive loyalty programs.
- Encourage repeat purchases.

**Loyal**
- Strengthen customer relationships.
- Offer personalized product recommendations.
- Improve customer retention.

**Needs Attention**
- Launch targeted promotional campaigns.
- Encourage repeat purchases through incentives.
- Monitor changes in purchasing activity.

**At Risk**
- Develop customer re-engagement campaigns.
- Offer personalized discounts.
- Identify customers who may be becoming inactive.

---

## 🛠️ Technologies & Libraries

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Clustering | K-Means |
| Feature Scaling | StandardScaler |
| Dimensionality Reduction | PCA |
| Development Environment | Google Colab / Jupyter Notebook |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/satyamkarn100-ctrl/E-Commerce-Customer-Segmentation.git

cd E-Commerce-Customer-Segmentation
```

### 2. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn openpyxl kaggle
```

### 3. Run the Notebook

Open the notebook in Google Colab or Jupyter Notebook.

[Open in Google Colab](https://colab.research.google.com/github/satyamkarn100-ctrl/E-Commerce-Customer-Segmentation/blob/main/Online_Retail_Customer_Segmentation.ipynb)

The notebook downloads the dataset through Kaggle. Configure Kaggle API credentials before running the download cell.

---

## 📂 Repository Structure

```text
E-Commerce-Customer-Segmentation/
│
├── dataset/
│
├── Online_Retail_Customer_Segmentation.ipynb
│
└── README.md
```

---

## 🎯 Key Learnings

Through this project, I explored:

- Performing exploratory data analysis on large transaction datasets.
- Cleaning and preparing real-world retail data.
- Applying RFM analysis for customer behavior modeling.
- Engineering meaningful customer-level features.
- Understanding the impact of feature scaling on distance-based algorithms.
- Applying unsupervised learning using K-Means.
- Evaluating clustering performance using Silhouette Score.
- Using PCA for dimensionality reduction and visualization.
- Translating machine learning outputs into actionable business insights.

---

## 👨‍💻 Author

**Satyam Karn**

Aspiring AI/ML Engineer | Python | Machine Learning | Deep Learning | Data Analytics

- GitHub: [@satyamkarn100-ctrl](https://github.com/satyamkarn100-ctrl)

---

⭐ If you find this project interesting, consider giving the repository a star.
