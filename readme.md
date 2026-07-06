# Customer Segmentation using K-Means Clustering

## Project Overview

This project applies K-Means Clustering, an unsupervised machine learning algorithm, to segment mall customers into different groups based on their Annual Income and Spending Score.

Customer segmentation helps businesses better understand customer behavior and create targeted marketing strategies. By grouping customers with similar characteristics, companies can identify valuable customers, improve customer engagement, and make data-driven business decisions.

---

## Dataset

The project uses the Mall Customers dataset, which contains information about 200 customers.

### Features

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

For clustering, the following features were used:

- Annual Income (k$)
- Spending Score (1-100)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Validation
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Finding the Optimal Number of Clusters using the Elbow Method
6. Training the K-Means Clustering Model
7. Visualizing Customer Segments
8. Interpreting Business Insights

---

## Elbow Method

The Elbow Method was used to determine the optimal number of clusters.

By plotting WCSS (Within Cluster Sum of Squares) against different values of K, the optimal number of clusters was found to be:

**K = 5**

> ![Elbow mwthord](images/elbow_method.png)

---

## Customer Segments Identified

### Cluster 1 - Average Customers
Medium income and medium spending score.

### Cluster 2 - Premium Customers
High income and high spending score.

### Cluster 3 - Impulsive Customers
Low income but high spending score.

### Cluster 4 - Careful Customers
High income but low spending score.

### Cluster 5 - Budget Customers
Low income and low spending score.
---

## Business Insights

- Premium Customers are the most valuable customers and can be targeted with loyalty programs and exclusive offers.
- Careful Customers have high purchasing power but spend less, making them good candidates for personalized marketing campaigns.
- Impulsive Customers spend actively despite having lower income and may respond well to promotional offers.
- Average Customers represent a stable customer base with moderate spending behavior.
- Budget Customers are more price-sensitive and may be attracted through discounts and affordable product options.

---

## Results

The K-Means algorithm successfully grouped customers into five distinct segments based on their income and spending patterns.

The resulting clusters provide meaningful insights that can help businesses improve customer targeting and marketing strategies.

---

## Project Structure
Customer-Segmentation_ml/
│
├── customer_segmentation.ipynb
├── Mall_Customers.csv
├── segmented_customers.csv
├── images/
│   └── customer_segments.png
│   └── elbow_method.png
├── README.md
└── requirements.txt


---

## Future Improvements

- Include additional customer features such as Age and Gender.
- Compare K-Means with other clustering algorithms.
- Build an interactive Streamlit application for customer segmentation.
- Perform advanced customer behavior analysis.

---

## Author

Kanthi Shivatej

B.Sc. Data Science Student

This project was created as part of my machine learning learning journey to understand and apply unsupervised learning techniques using K-Means Clustering.