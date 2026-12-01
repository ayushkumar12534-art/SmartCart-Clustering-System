# 🛒 SmartCart Customer Clustering System

## 📌 Project Overview

SmartCart Customer Clustering System is a Machine Learning project that uses unsupervised learning techniques to identify different customer segments based on their purchasing behaviour, spending patterns, demographics, and engagement levels.

The project aims to help e-commerce businesses understand their customers better and develop personalized marketing strategies.

## 🎯 Problem Statement

SmartCart is an e-commerce platform with 2,240 customer records and 22 attributes. The company uses generic marketing strategies for all customers.

This project applies clustering algorithms to discover meaningful customer groups, helping businesses improve customer engagement, identify valuable customers, and support customer retention strategies.

## 🎯 Project Objectives

- Analyze customer purchasing behaviour.
- Perform data cleaning and preprocessing.
- Identify customer spending patterns.
- Apply dimensionality reduction using PCA.
- Determine the optimal number of clusters.
- Segment customers using clustering algorithms.
- Visualize and interpret customer segments.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- PCA (Principal Component Analysis)
- K-Means Clustering
- Agglomerative Clustering
- KneeLocator

## 📂 Project Structure

```text
SmartCart-Clustering-System/
│
├── smartcart_clustering.ipynb
├── smartcart_customers.csv
├── project_problem_statement.pdf
├── requirements.txt
└── README.md
```

## 📊 Dataset Description

The dataset contains 2,240 customer records and 22 attributes.

The dataset includes:

**1. Customer Demographics**
- Age
- Education
- Marital Status
- Income
- Children

**2. Purchase Behaviour**
- Wine spending
- Fruit spending
- Meat spending
- Fish spending
- Sweet product spending
- Gold product spending

**3. Purchase Frequency**
- Website purchases
- Catalog purchases
- Store purchases
- Discount purchases
- Monthly website visits

**4. Customer Engagement**
- Recency
- Customer response
- Customer complaints

## ⚙️ Project Workflow

1. Data Collection
2. Data Exploration
3. Handling Missing Values
4. Feature Engineering
5. Data Cleaning
6. Outlier Removal
7. Exploratory Data Analysis (EDA)
8. Categorical Encoding
9. Feature Scaling
10. Dimensionality Reduction using PCA
11. Optimal Cluster Selection using Elbow Method
12. Silhouette Score Evaluation
13. K-Means Clustering
14. Agglomerative Clustering
15. Cluster Visualization and Analysis

## 🤖 Machine Learning Algorithms

**1. K-Means Clustering**

Used to group customers into clusters based on similarities in their purchasing behaviour.

**2. Agglomerative Clustering**

A hierarchical clustering algorithm used to identify customer groups based on similarities between data points.

**3. Principal Component Analysis (PCA)**

Used to reduce the dimensionality of the scaled dataset and represent customer data using three principal components.

## 📈 Evaluation Techniques

- Elbow Method
- Within-Cluster Sum of Squares (WCSS)
- Silhouette Score
- 3D Cluster Visualization

## 💡 Business Applications

- Customer segmentation
- Personalized marketing campaigns
- Customer engagement analysis
- Identification of high-spending customers
- Data-driven marketing decisions
- Customer retention strategies

## 🚀 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/SmartCart-Clustering-System.git
```

**Step 2: Navigate to the project folder**

```bash
cd SmartCart-Clustering-System
```

**Step 3: Install required libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open `smartcart_clustering.ipynb` and run the notebook cells in order.

## 👨‍💻 Author

**Ayush Kumar**

B.Tech – Computer Science and Engineering

## ⭐ Conclusion

This project demonstrates how unsupervised Machine Learning algorithms can be used to analyze customer behaviour and discover meaningful customer segments. The results can support more effective marketing strategies and data-driven business decisions.
