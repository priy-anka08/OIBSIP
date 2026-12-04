# Credit Card Fraud Detection

## OIBSIP Data Analytics – Level 2

### Project Overview
This project uses machine learning to identify fraudulent credit card transactions in a highly imbalanced dataset.

### Dataset
- Total transactions: 284,807
- Genuine transactions: 284,315
- Fraudulent transactions: 492
- Features: Time, V1–V28, Amount
- Target: Class (0 = Genuine, 1 = Fraud)

**Dataset source:** [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Download `creditcard.csv` from Kaggle and place it inside the `dataset` folder as `creditcard_data.csv`.

The original dataset is excluded from this repository because it exceeds GitHub's individual file size limit.

### Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Jupyter Notebook

### Project Workflow
1. Data loading and inspection
2. Exploratory Data Analysis
3. Fraud distribution and transaction amount analysis
4. Time-based analysis
5. Stratified train-test split
6. Feature scaling
7. Class balancing using SMOTE
8. Logistic Regression model
9. Random Forest model
10. Model evaluation and comparison
11. Feature importance analysis

### Model Performance

| Model | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.0580 | 0.9184 | 0.1092 | 0.9699 |
| Random Forest | 0.5563 | 0.8571 | 0.6747 | 0.9788 |

Random Forest achieved the best overall F1-score and ROC-AUC.

### Key Findings
- Fraud transactions account for only 0.1727% of the dataset.
- Accuracy alone is misleading for this imbalanced classification problem.
- SMOTE was applied only to training data.
- V14, V10, V4, V12 and V17 were the top five Random Forest features.
- The Time feature represents elapsed seconds, not actual clock time.

### Scalability
A system processing one million transactions per hour would need to handle approximately 278 transactions per second. Potential production improvements include streaming ingestion, low-latency prediction APIs, monitoring, and periodic model retraining.

### Project Structure
```text
DataAnalytics-L2-FraudDetection/
├── dataset/
├── notebooks/
│   └── Credit_Card_Fraud_Detection.ipynb
├── outputs/
│   ├── Credit_Card_Fraud_Detection.html
│   ├── feature_importance.csv
│   ├── fraud_predictions.csv
│   └── model_performance_comparison.csv
├── screenshots/
├── README.md
└── .gitignore


`
### How to Run
1. Download the dataset from Kaggle.
2. Place creditcard_data.csv inside dataset/.
3. Install dependencies:
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter


4. Open Jupyter Notebook:
jupyter notebook


5. Open and run Credit_Card_Fraud_Detection.ipynb.
### Disclaimer
This project is an educational machine learning demonstration. It is not a production-ready fraud detection system.

