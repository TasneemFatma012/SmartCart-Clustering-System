# 🛒 Customer Segmentation Using Machine Learning

## 📌 Project Overview

This project focuses on **Customer Segmentation using Unsupervised Machine Learning** techniques. The main objective is to identify different groups of customers based on their demographics, income, purchasing behaviour, and spending patterns.

The project implements **K-Means Clustering** and **Hierarchical Clustering** to group similar customers and understand their purchasing behaviour.

By analyzing customer data, businesses can identify different customer segments and develop effective marketing strategies.

## 🎯 Project Objectives

- Analyze customer demographics and purchasing behaviour.
- Perform data cleaning and preprocessing.
- Handle missing values and outliers.
- Create meaningful features using feature engineering.
- Apply categorical encoding and feature scaling.
- Perform dimensionality reduction using PCA.
- Find the optimal number of clusters.
- Implement K-Means and Hierarchical Clustering.
- Visualize and analyze customer segments.
- Understand relationships between customer income and spending patterns.

## 📂 Dataset Information

**Dataset Name:** `smartcart_customers.csv`

The dataset contains:

- 2,240 customer records
- 22 original columns
- Customer demographic information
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

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Optimal Cluster Detection:** Kneed
- **Development Environment:** Jupyter Notebook

## 🔄 Project Workflow

### 1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Examined the first five records using `head()`.
- Analyzed dataset structure using `info()`.
- Checked dataset dimensions using `shape`.
- Performed statistical analysis using `describe()`.

### 2. Data Cleaning

- Identified missing values in the dataset.
- Found 24 missing values in the `Income` column.
- Replaced missing income values using median imputation.
- Verified that missing values were handled.

### 3. Feature Engineering

Created new meaningful features:

- **Age:** Calculated using the birth year.
- **Customer_Tenure_Days:** Calculated using the customer registration date.
- **Total_Spending:** Sum of spending across six product categories.
- **Total_Childern:** Sum of children and teenagers at home.
- **Living_With:** Grouped marital status into Alone and Partner.

Education categories were also grouped into broader categories.

### 4. Outlier Detection and Removal

Used the following visualization techniques:

- Pairplot
- Boxplot

Applied filtering conditions:

- Age less than 90
- Income less than 60,000

After outlier removal, the dataset contained **1,397 customer records**.

### 5. Exploratory Data Analysis (EDA)

- Analyzed numerical features.
- Created a correlation heatmap.
- Identified relationships between different numerical variables.
- Studied customer income and spending patterns.

### 6. Categorical Encoding

Applied **One-Hot Encoding** to convert categorical variables into numerical format.

Encoded features:

- Education
- Living_With

The encoded dataset contained **18 features**.

### 7. Feature Scaling

Applied `StandardScaler` to standardize numerical features.

Feature scaling ensures that variables with different ranges do not dominate distance-based clustering algorithms.

### 8. Dimensionality Reduction Using PCA

Applied **Principal Component Analysis (PCA)** to reduce the 18 features into three principal components.

**Explained Variance Ratio:**

| Principal Component | Explained Variance |
|---|---:|
| PC1 | 21.42% |
| PC2 | 11.42% |
| PC3 | 10.67% |
| **Total** | **43.51%** |

A 3D PCA visualization was created to understand the transformed customer data.

### 9. Finding the Optimal Number of Clusters

Two evaluation techniques were used:

**Elbow Method**

- Used WCSS (Within-Cluster Sum of Squares).
- Analyzed the reduction in WCSS for different cluster values.
- The elbow point suggested **K = 3**.

**Silhouette Score**

- Evaluated clustering quality for different K values.
- Highest Silhouette Score: **0.4052**.
- Best K according to this evaluation: **9**.

### 10. Clustering Algorithms

**K-Means Clustering**

- Applied K-Means clustering.
- Used 4 clusters.
- Visualized customer groups using a 3D scatter plot.

**Hierarchical Clustering**

- Applied Agglomerative Clustering.
- Used 4 clusters.
- Visualized customer groups using a 3D scatter plot.

### 11. Cluster Analysis

Performed cluster characterization using Hierarchical Clustering labels.

Analyzed:

- Customer distribution by cluster.
- Income versus spending patterns.
- Differences between customer groups.
- Customer purchasing behaviour.

## 📊 Project Visualizations

### 1. Outlier Detection Using Pairplot

Visualized relationships between numerical features and identified potential outliers.

![Pairplot Outliers](pairplot_outliers.png)

### 2. Correlation Heatmap

Analyzed correlations between numerical features.

![Correlation Heatmap](correlation_heatmap.png)

### 3. 3D PCA Visualization

Visualized customer data using three principal components.

![3D PCA Visualization](pca_3d_visualization.png)

### 4. Elbow Method

Used WCSS to identify the possible optimal number of clusters.

![Elbow Method](elbow_method_for_K.png)

### 5. Silhouette Score Analysis

Evaluated clustering quality using Silhouette Scores.

![Silhouette Score](silouette_method.png)

### 6. K-Means Clustering (3D)

Visualized customer segments generated using K-Means Clustering.

![KMeans Clustering](kmeans_clustering_3d.png)

### 7. Hierarchical Clustering (3D)

Visualized customer segments generated using Agglomerative Clustering.

![Hierarchical Clustering](hierarchical_clustering_3d.png)

### 8. Customer Cluster Distribution

Analyzed the distribution of customers across different clusters.

![Cluster Distribution](cluster_distribution.png)

### 9. Income vs Spending Patterns

Analyzed customer income and spending behaviour across different segments.

![Income Spending Patterns](income_spending_patterns.png)

## 📁 Project Structure

```text
Customer-Segmentation-Using-Machine-Learning/
│
├── smartcart_customers.csv
├── Customer_Segmentation.ipynb
├── README.md
│
├── pairplot_outliers.png
├── correlation_heatmap.png
├── pca_3d_visualization.png
├── elbow_method_for_K.png
├── silouette_method.png
├── kmeans_clustering_3d.png
├── hierarchical_clustering_3d.png
├── cluster_distribution.png
└── income_spending_patterns.png
```

## 💡 Key Findings

- Initially, the dataset contained 2,240 customer records.
- Identified and handled 24 missing values in the Income column.
- Outlier filtering reduced the dataset to 1,397 records.
- Feature engineering created meaningful customer-related features.
- One-Hot Encoding transformed categorical features into numerical values.
- PCA reduced 18 features into three principal components.
- The three principal components explained 43.51% of the total variance.
- The Elbow Method suggested 3 clusters.
- The Silhouette Score identified 9 as the best K, with a score of 0.4052.
- Both K-Means and Hierarchical Clustering were implemented using 4 clusters.
- Customer income and spending patterns were visualized for cluster analysis.

## 🚀 Conclusion

This project demonstrates the practical application of **Unsupervised Machine Learning** for customer segmentation.

By performing data cleaning, feature engineering, exploratory data analysis, feature scaling, PCA, K-Means Clustering, and Hierarchical Clustering, the project identifies groups of customers with similar characteristics and purchasing behaviours.

The analysis helps understand customer spending patterns, income distribution, and purchasing preferences.

These insights can help businesses:

- Identify valuable customer segments.
- Understand customer purchasing behaviour.
- Develop targeted marketing campaigns.
- Improve customer engagement.
- Make data-driven business decisions.

## 🔮 Future Improvements

- Compare additional clustering algorithms such as DBSCAN.
- Improve cluster selection using multiple evaluation metrics.
- Perform detailed customer profiling for each cluster.
- Build an interactive customer segmentation dashboard using Power BI or Streamlit.

## 👩‍💻 Author

**Tasneem Fatma**

MCA Student | Machine Learning & Data Analytics Enthusiast

- **GitHub:** [TasneemFatma012](https://github.com/TasneemFatma012)

---

⭐ If you find this project useful, consider giving it a star!
