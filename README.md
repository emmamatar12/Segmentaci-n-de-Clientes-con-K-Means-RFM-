# Sales Performance Segmentation using K-Means

## Project Overview

This project applies **RFM (Recency, Frequency, Monetary) analysis combined with K-Means clustering** to segment customers based on purchasing behavior.

The objective is to identify behavioral patterns within transactional data and classify customers into actionable business segments.

The analysis is built using unsupervised learning techniques applied to real retail transaction data.

---

## Dataset

The project uses the **Online Retail dataset**, which contains:

- 541,909 transactions
- 8 variables
- Customer-level purchase history
- Time-based transactional records

Key variables used for segmentation:

- InvoiceDate  
- CustomerID  
- Quantity  
- UnitPrice  

A new variable was created:

- MONETARY = Quantity × UnitPrice  

---

## Methodology

### 1. Data Preparation

- Removal of null CustomerID values
- Filtering of invalid transactions
- Creation of RFM metrics

---

### 2. RFM Feature Engineering

Three behavioral metrics were calculated:

- **Recency** → Days since last purchase  
- **Frequency** → Number of transactions per customer  
- **Monetary** → Total spending per customer  

Statistical summaries and distribution analysis were performed for each metric.

---

### 3. K-Means Clustering

K-Means was applied independently to:

- RECENCY
- FREQUENCY
- MONETARY

The optimal number of clusters was evaluated using the **Elbow Method**.

Final selection: **4 clusters per metric**

Clusters were reordered for interpretability.

---

### 4. Segmentation Score

A composite segmentation score was created:

SCORE = RECENCY_CLUSTER + FREQUENCY_CLUSTER + MONETARY_CLUSTER

Customers were classified into:

- Low-Value
- Average
- Potential
- High-Value

---

## Results Summary

- Majority of customers fall into the **Average** segment (~72%)
- Around 26% are categorized as **Low-Value**
- Very small proportion represent **High-Value customers**

The clustering reveals:

- Clear separation between high and low spending groups
- Strong inverse relationship between Recency and Monetary
- High-frequency customers tend to have higher spending levels

---

## Business Interpretation

**Low-Value**
- Inactive customers with low spending
- Reactivation campaigns recommended

**Average**
- Active but moderate spenders
- Opportunity for upselling and frequency incentives

**Potential**
- Recent customers with growing spending patterns
- Loyalty and personalized offers recommended

**High-Value**
- High frequency and high spending
- VIP retention programs suggested

---

## Visualizations

The analysis includes:

- Distribution histograms for RFM metrics
- Elbow curve validation
- Scatter plots:
  - Monetary vs Recency by segment
  - Monetary vs Frequency by segment

---

## Technologies Used

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn (KMeans)

---
