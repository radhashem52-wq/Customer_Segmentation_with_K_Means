# 🛍️ Customer Segmentation Using K-Means Clustering

## 📌 Project Overview

This project focuses on customer segmentation using **Unsupervised Machine Learning**.

The goal is to group mall customers based on their annual income and spending behavior using the K-Means clustering algorithm.

Customer segmentation helps businesses better understand their customers and identify different customer groups for more effective marketing strategies.

## 🎯 Objectives

- Explore and analyze customer data.
- Identify patterns in customer income and spending behavior.
- Apply the K-Means clustering algorithm.
- Determine the optimal number of clusters.
- Evaluate clustering performance.
- Interpret and visualize customer segments.

## 📂 Dataset

**Dataset:** Mall Customer Segmentation Data

**Source:** [Kaggle - Customer Segmentation Tutorial](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

The dataset contains 200 customers and 5 features:

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Spending score assigned by the mall |

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## ⚙️ Project Workflow

### 1. Data Loading & Inspection
- Loaded the dataset using Pandas.
- Checked dataset dimensions and data types.
- Checked for missing values.
- Generated descriptive statistics.

### 2. Exploratory Data Analysis (EDA)
- Visualized feature distributions using histograms.
- Explored the relationship between annual income and spending score.
- Analyzed customer patterns using scatter plots.

### 3. Feature Selection
Selected two features for clustering:

- Annual Income (k$)
- Spending Score (1-100)

The CustomerID column was excluded because it is only an identifier.

### 4. Feature Scaling

Applied StandardScaler to standardize the selected features before training the K-Means model.

### 5. Optimal Number of Clusters

Used two evaluation methods:

- **Elbow Method:** Examined the Inertia values to identify the elbow point.
- **Silhouette Score:** Compared clustering quality for different values of K.

The highest Silhouette Score was obtained with 5 clusters:

**Silhouette Score = 0.5547**

Therefore, K = 5 was selected.

### 6. Model Training

Trained the K-Means model using the following parameters:

- Number of clusters: 5
- Random state: 42
- Number of initializations: 10

### 7. Cluster Visualization & Analysis

Visualized the five customer segments and their centroids.

Analyzed each cluster based on:
- Average age
- Average annual income
- Average spending score
- Number of customers

## 📊 Results

The model identified five customer segments:

| Cluster | Customers | Avg. Income (k$) | Avg. Spending Score |
|---|---:|---:|---:|
| 0 | 81 | 55.30 | 49.52 |
| 1 | 39 | 86.54 | 82.13 |
| 2 | 22 | 25.73 | 79.36 |
| 3 | 35 | 88.20 | 17.11 |
| 4 | 23 | 26.30 | 20.91 |

### 🧠 Cluster Interpretation

- **Cluster 0 – Average Customers:** Customers with moderate income and spending scores.
- **Cluster 1 – High-Income, High-Spending Customers:** Customers with high annual income and high spending scores.
- **Cluster 2 – Low-Income, High-Spending Customers:** Customers with relatively low income but high spending scores.
- **Cluster 3 – High-Income, Low-Spending Customers:** Customers with high income but low spending scores.
- **Cluster 4 – Low-Income, Low-Spending Customers:** Customers with relatively low income and low spending scores.

## 💡 Key Insights

- Five distinct customer segments were identified.
- Cluster 0 represents the largest customer group, with 81 customers.
- Cluster 1 contains customers with the highest average spending score.
- Cluster 3 represents an interesting group of high-income customers with low spending scores.
- Income and spending behavior provide useful dimensions for understanding customer segments.

## 📁 Project Files

- `Customer_Segmentation.ipynb` – Jupyter Notebook containing the complete analysis and model implementation.
- `Mall_Customers.csv` – Original dataset.
- `Customer_Segmentation_Results.csv` – Dataset with assigned cluster labels.

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open the notebook using Google Colab or Jupyter Notebook.

3. Upload `Mall_Customers.csv` or place it in the notebook's working directory.

4. Run the notebook cells sequentially.

## 📌 Conclusion

This project demonstrates how Unsupervised Machine Learning can be used to identify meaningful customer segments.

By applying K-Means clustering and evaluating the results with the Elbow Method and Silhouette Score, five customer groups were identified based on annual income and spending behavior.

The results can help businesses better understand customer behavior and support data-driven marketing decisions.

---

**Author:** Radin Hashemi

**Project Type:** Unsupervised Machine Learning

**Algorithm:** K-Means Clustering
