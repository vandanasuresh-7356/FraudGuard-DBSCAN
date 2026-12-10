 FraudGuard-DBSCAN
Credit Card Fraud Detection Using DBSCAN Clustering

 Project Overview

FraudGuard-DBSCAN is a machine learning project that explores credit card transaction data using **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**, an unsupervised machine learning algorithm.

The project analyses transaction patterns, identifies clusters, and detects unusual data points (noise). Different epsilon (`eps`) values are compared to understand their impact on clustering results.

 Project Objectives

- Analyse credit card transaction data.
- Apply DBSCAN clustering to transaction features.
- Identify clusters and unusual transaction patterns.
- Compare different epsilon values.
- Use a K-Distance Graph to help select a suitable epsilon value.
- Visualize clustering results using scatter plots and PCA.
- Explore the relationship between DBSCAN noise points and known fraud labels.

 Dataset Information

The dataset contains **10,000 credit card transactions** with the following features:

| Feature | Description |
|---|---|
| transaction_id | Transaction identification number |
| amount | Transaction amount |
| transaction_hour | Hour of the transaction |
| merchant_category | Merchant category |
| foreign_transaction | Foreign transaction indicator |
| location_mismatch | Location mismatch indicator |
| device_trust_score | Device trust score |
| velocity_last_24h | Transaction activity in the last 24 hours |
| cardholder_age | Cardholder age |
| is_fraud | Actual fraud label |

**Note:** `transaction_id` and `is_fraud` are excluded from DBSCAN model training. The fraud label can be used separately for evaluation.

 Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
 Project Workflow

1. Import the required Python libraries.
2. Load and explore the credit card transaction dataset.
3. Select the relevant input features.
4. Encode categorical data and scale numerical features.
5. Apply the DBSCAN clustering algorithm.
6. Compare different epsilon (`eps`) values.
7. Generate a K-Distance Graph to inspect the suitable epsilon range.
8. Visualize the clusters and noise points.
9. Apply
