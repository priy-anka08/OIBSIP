# Customer Segmentation Analysis Using K-Means Clustering

## Overview
This project applies customer segmentation techniques to the UCI Online Retail dataset. It uses Recency, Frequency, and Monetary (RFM) analysis with K-Means clustering to identify distinct customer groups based on purchasing behaviour.

## Objective
To segment e-commerce customers into meaningful groups and develop targeted marketing strategies that improve customer engagement, retention, and business value.

## Dataset
- Source: UCI Machine Learning Repository – Online Retail
- Original records: 541,909
- Cleaned records: 392,692
- Unique customers analysed: 4,338
- Period: December 2010 – December 2011

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology
1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. RFM feature engineering
5. Log transformation and StandardScaler normalisation
6. Elbow Method and Silhouette Score for cluster selection
7. K-Means clustering
8. Cluster visualisation and profiling
9. Business insights and marketing recommendations

## Model Evaluation
- Algorithm: K-Means Clustering
- Optimal clusters: 2
- Customers segmented: 4,338
- Silhouette Score: 0.4328

## Customer Segments

| Segment | Customers | Percentage | Recency (days) | Frequency | Monetary Value |
|---|---:|---:|---:|---:|---:|
| At-Risk / Low-Engagement | 2,672 | 61.6% | 134.09 | 1.67 | £495.59 |
| Loyal / High-Value | 1,666 | 38.4% | 25.89 | 8.44 | £4,539.60 |

## Business Recommendations

### Cluster 0 – At-Risk / Low-Engagement
- Send personalised re-engagement emails.
- Offer targeted discounts and incentives.
- Recommend products based on previous purchases.
- Use reminders to encourage repeat purchases.

### Cluster 1 – Loyal / High-Value
- Introduce VIP rewards and loyalty benefits.
- Provide exclusive offers and early access to products.
- Recommend premium products and cross-selling opportunities.
- Encourage referrals through customer rewards.

## Project Structure
- `notebooks/Customer_Segmentation_Analysis.ipynb` – Complete analysis notebook
- `dataset/Online_Retail.xlsx` – Dataset copy used by the notebook
- `outputs/Customer_Segmentation_Analysis.html` – Exported notebook report
- `outputs/customer_segmentation_results.csv` – Customer-level segmentation results
- `outputs/cluster_profiles.csv` – Cluster summary
- `outputs/cleaned_online_retail.csv` – Cleaned dataset (excluded from GitHub)

## How to Run
1. Install the required libraries:
   `pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter`
2. Open Jupyter Notebook from the project directory.
3. Run `notebooks/Customer_Segmentation_Analysis.ipynb` cell by cell.

## Conclusion
The analysis identified two distinct customer segments. The results demonstrate how RFM analysis and K-Means clustering can support data-driven marketing, customer retention, and customer value optimisation.

## Author
Priyanka Gupta

