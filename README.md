Task 02 - Mall Customer Segmentation

📌 Overview

This project uses K-Means Clustering to segment mall customers based on their Annual Income and Spending Score.
The goal is to help the mall understand different customer groups and plan targeted marketing strategies.


📂 Dataset

Source: Mall_Customers.csv

Columns:

CustomerID → Unique ID for each customer

Genre → Gender (Male/Female)

Age → Age of the customer

Annual Income (k$) → Income in thousands of dollars

Spending Score (1-100) → Mall’s rating based on customer behavior & spending


🔍 Steps Performed

1. Load and inspect the dataset


2. Select relevant features: Annual Income & Spending Score


3. Use Elbow Method to find the optimal number of clusters (K)


4. Apply K-Means Clustering


5. Visualize the clusters


6. Interpret the results


📊 Example Output

Elbow Method Graph: Shows a bend at K=5, meaning 5 clusters are optimal.

Cluster Visualization:

Cluster 1: Low Income, Low Spending

Cluster 2: High Income, High Spending

Cluster 3: Medium Income, Medium Spending

Cluster 4: High Income, Low Spending

Cluster 5: Low Income, High Spending



🛠 Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Google Colab



📬 Author

Bhoomika S J