# SmartCart-Clustering-System

# 🛒 Customer Segmentation Using Machine Learning

## 📌 Project Overview

This project focuses on **Customer Segmentation using Unsupervised Machine Learning** techniques. The main objective is to identify groups of customers based on their demographics, purchasing behaviour, income, and spending patterns.

The project uses **K-Means Clustering** and **Hierarchical Clustering** to group similar customers and understand their behaviour.

## 🎯 Objectives

- Analyze customer demographics and purchasing behaviour.
- Perform data cleaning and preprocessing.
- Handle missing values and outliers.
- Create meaningful features using feature engineering.
- Apply feature scaling and dimensionality reduction using PCA.
- Find the optimal number of clusters.
- Perform customer segmentation using clustering algorithms.
- Visualize and analyze customer segments.

## 📂 Dataset Information

**Dataset:** `smartcart_customers.csv`

The dataset contains:

- 2,240 customer records
- 22 original columns
- Customer demographics
- Income and purchasing information
- Product spending details
- Online and offline purchasing behaviour

### Important Features

| Feature | Description |
|---|---|
| Income | Customer's annual income |
| Age | Customer's age |
| Recency | Days since the last purchase |
| Total_Spending | Total spending across product categories |
| Total_Childern | Number of children and teenagers at home |
| Customer_Tenure_Days | Customer relationship duration |
| NumWebPurchases | Number of web purchases |
| NumStorePurchases | Number of store purchases |
| Living_With | Whether the customer lives alone or with a partner |

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kneed

## 🔄 Project Workflow

### 1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Checked the first five records using `head()`.
- Analyzed dataset structure using `info()`.
- Checked dataset dimensions using `shape`.
- Used `describe()` for statistical analysis.

### 2. Data Cleaning

- Identified missing values.
- Found 24 missing values in the `Income` column.
- Replaced missing income values using the median.
- Checked the dataset again to ensure missing values were handled.

### 3. Feature Engineering

Created new features:

- **Age:** Calculated using the birth year.
- **Customer_Tenure_Days:** Calculated from the customer registration date.
- **Total_Spending:** Sum of spending across six product categories.
- **Total_Childern:** Sum of children and teenagers at home.
- **Living_With:** Grouped marital status into Alone and Partner.

Education categories were also grouped into broader categories.

### 4. Outlier Detection and Removal

Used:

- Pairplot
- Boxplot

Removed records using the following conditions:

- Age less than 90
- Income less than 60,000

After outlier removal, the dataset contained **1,397 customer records**.

### 5. Exploratory Data Analysis (EDA)

Performed correlation analysis using a heatmap to understand relationships between numerical features.

### 6. Categorical Encoding

Applied **One-Hot Encoding** to:

- Education
- Living_With

The encoded dataset contained 18 features.

### 7. Feature Scaling

Applied `StandardScaler` to standardize numerical features before clustering.

### 8. Dimensionality Reduction using PCA

Applied Principal Component Analysis (PCA) with three principal components.

**Explained Variance Ratio:**
- PC1: 21.42%
- PC2: 11.42%
- PC3: 10.67%

**Total Explained Variance: 43.51%**

Created a 3D PCA visualization to understand the transformed data.

### 9. Finding the Optimal Number of Clusters

Two methods were used:

**Elbow Method**
- Used WCSS (Within-Cluster Sum of Squares).
- Identified the elbow point.
- Obtained optimal K = 3.

**Silhouette Score**
- Evaluated clustering quality for different K values.
- Highest score: 0.4052
- Best K according to this evaluation: 9.

### 10. Clustering Algorithms

**K-Means Clustering**
- Applied K-Means clustering.
- Used 4 clusters.
- Visualized customer groups in 3D.

**Hierarchical Clustering**
- Applied Agglomerative Clustering.
- Used 4 clusters.
- Visualized customer groups in 3D.

### 11. Cluster Analysis

Performed cluster characterization using the Hierarchical Clustering labels.

Created visualizations to understand:

- Customer distribution by cluster.
- Income vs. spending patterns.
- Differences between customer groups.

## 📊 Visualizations

The project includes the following visualizations:

| Visualization | Image |
|---|---|
| Outlier Detection | `pairplot_outliers.png` |
| Correlation Heatmap | `correlation_heatmap.png` |
| 3D PCA Visualization | `pca_3d_visualization.png` |
| Elbow Method | `elbow_method_for_K.png` |
| Silhouette Score | `silouette_method.png` |
| K-Means Clustering | `kmeans_clustering_3d.png` |
| Hierarchical Clustering | `hierarchical_clustering_3d.png` |
| Cluster Distribution | `cluster_distribution.png` |
| Income vs Spending | `income_spending_patterns.png` |

## 📁 Project Structure

```text
Customer-Segmentation-Using-Machine-Learning/
│
├── smartcart_customers.csv
├── Customer_Segmentation.ipynb
│
├── pairplot_outliers.png
├── correlation_heatmap.png
├── pca_3d_visualization.png
├── elbow_method_for_K.png
├── silouette_method.png
├── kmeans_clustering_3d.png
├── hierarchical_clustering_3d.png
├── cluster_distribution.png
├── income_spending_patterns.png
│
└── README.md
```

## 💡 Key Findings

- The dataset initially contained 2,240 customer records.
- Missing income values were handled using median imputation.
- Outlier filtering reduced the dataset to 1,397 records.
- PCA transformed the 18 encoded features into three principal components.
- The Elbow Method suggested 3 clusters.
- The Silhouette Score method identified 9 as the best K.
- Both K-Means and Hierarchical Clustering were implemented with 4 clusters in the current notebook.
- Customer income and spending patterns were visualized to support cluster analysis.

## 🚀 Conclusion

This project demonstrates how Unsupervised Machine Learning can be used to identify customer groups based on their purchasing behaviour and demographic characteristics.

By applying data preprocessing, feature engineering, PCA, K-Means Clustering, and Hierarchical Clustering, the project provides insights into customer segmentation.

These insights can help businesses understand customer behaviour, identify spending patterns, and develop targeted marketing strategies.

## 👩‍💻 Author

**Tasneem Fatma**

GitHub: [TasneemFatma012](https://github.com/TasneemFatma012)
