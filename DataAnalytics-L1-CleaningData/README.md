\# Titanic Dataset – Data Cleaning and Preprocessing



\## Project Overview

This project demonstrates data cleaning and preprocessing techniques using the Titanic dataset. The objective is to identify and handle missing values, detect duplicates, standardize categorical data, review outliers, and correct data types using Python.



\## Objectives

\- Perform an initial data quality assessment.

\- Identify and handle missing values.

\- Detect and remove duplicate records.

\- Standardize categorical values.

\- Detect outliers using the IQR method.

\- Correct column data types.

\- Compare data quality before and after cleaning.

\- Export the cleaned dataset.



\## Dataset Information

\- \*\*Dataset:\*\* Titanic Training Dataset

\- \*\*Source:\*\* Kaggle Titanic Competition

\- \*\*Original Records:\*\* 891

\- \*\*Original Columns:\*\* 12



\## Data Cleaning Process



1\. \*\*Missing Values\*\*

&#x20;  - Age: Imputed using median values grouped by passenger class and gender.

&#x20;  - Embarked: Imputed using the mode.

&#x20;  - Cabin: Removed because approximately 77.10% of its values were missing.



2\. \*\*Duplicate Records\*\*

&#x20;  - Checked for duplicate rows and Passenger IDs.

&#x20;  - No duplicate records were found.



3\. \*\*Categorical Standardization\*\*

&#x20;  - Standardized Sex and Embarked values.



4\. \*\*Outlier Detection\*\*

&#x20;  - Applied the Interquartile Range (IQR) method.

&#x20;  - Reviewed potential outliers and retained plausible extreme values.



5\. \*\*Data Type Correction\*\*

&#x20;  - Converted PassengerId, Name, and Ticket to string types.

&#x20;  - Converted Sex and Embarked to categorical types.

&#x20;  - Validated numerical columns.



\## Before and After Results



| Metric | Before | After |

|---|---:|---:|

| Total Rows | 891 | 891 |

| Total Columns | 12 | 11 |

| Missing Values | 866 | 0 |

| Duplicate Rows | 0 | 0 |

| Missing Age Values | 177 | 0 |

| Missing Embarked Values | 2 | 0 |

| Cabin Column | Present | Removed |



\## Technologies Used

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Jupyter Notebook



\## Project Structure



```text

DataAnalytics-L1-CleaningData/

│

├── dataset/

│   └── train.csv

│

├── notebooks/

│   └── Titanic\_Data\_Cleaning.ipynb

│

├── outputs/

│   ├── titanic\_cleaned.csv

│   ├── outlier\_report.csv

│   └── Titanic\_Data\_Cleaning.html

│

├── screenshots/

│

├── README.md

└── .gitignore

```



\## Final Outcome

Successfully cleaned the Titanic dataset, handled all missing values, validated data types, reviewed potential outliers, and exported the cleaned dataset for further analysis.



\*\*Note:\*\* The original dataset has been preserved separately from the cleaned output.

