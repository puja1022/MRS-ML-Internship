# Week 2 - Task 03: Data Cleaning

## Overview

In this task, I cleaned the Titanic dataset using Python and Pandas. I handled missing values, removed duplicate rows, detected outliers, encoded categorical columns, and prepared the dataset for machine learning.

## What I Did

- Loaded the Titanic dataset using Seaborn.
- Checked missing values in each column.
- Filled missing values in age, embarked, and embark_town.
- Removed the deck column because it had many missing values.
- Found and removed 107 duplicate rows.
- Detected outliers in age and fare using box plots and the IQR rule.
- Kept the outliers because they may represent real passenger information.
- Converted sex and embarked values into numbers.
- Removed unnecessary columns.
- Saved the cleaned dataset as titanic_clean.csv.

## Before and After Cleaning

| Details | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 891 | 784 |
| Total Columns | 15 | 8 |
| Missing Values | Present | 0 |
| Duplicate Rows Removed | - | 107 |
| Data Types | Mixed | Numerical |
| Memory Usage | 80.7 KB | 55.1 KB |

## Outlier Results

| Column | Number of Outliers | Decision |
|---|---:|---|
| Age | 39 | Kept |
| Fare | 102 | Kept |

Outliers were kept because they may represent real passenger data.

## Tools Used

- Google Colab
- Python
- Pandas
- Seaborn
- Matplotlib

## Files Included

1. `W02-T01_Cleaning.ipynb` - Notebook containing the cleaning process and outputs.
2. `titanic_clean.csv` - Final cleaned Titanic dataset.
3. `README.md` - Description of the task and before/after comparison.

## Conclusion

Through this task, I learned how to clean a dataset by handling missing values, removing duplicates, detecting outliers, and encoding categorical data. The final dataset contains 784 rows and 8 columns with no missing values. It is now prepared for further machine learning analysis.