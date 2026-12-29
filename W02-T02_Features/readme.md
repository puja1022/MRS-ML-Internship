
# Week 2 - Task 04: Feature Engineering and Baseline Model

## Overview

In this task, I performed feature engineering on the Titanic dataset and trained my first Logistic Regression model using Python and Scikit-learn.

## What I Did

- Loaded the cleaned Titanic dataset from the previous task.
- Created three new features:
  - `family_size`: Total number of family members, including the passenger.
  - `is_alone`: Identifies whether a passenger was travelling alone.
  - `age_group`: Groups passengers into Child, Teenager, Adult, and Senior.
- Split the dataset into 80% training data and 20% testing data.
- Scaled numerical features using StandardScaler.
- Trained a Logistic Regression model.
- Compared model accuracy with and without the new features.

## Model Accuracy Comparison

| Model | Accuracy |
|---|---:|
| With New Features | 78.34% |
| Without New Features | 78.34% |

Both models achieved the same accuracy. The new features did not improve the model's accuracy in this experiment.

## Tools and Libraries Used

- Google Colab
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Files Included

1. `W02-T02_Features.ipynb` - Notebook containing the feature engineering process and model training.
2. `README.md` - Description of the task and model comparison.

## Conclusion

Through this task, I learned how to create new features, split a dataset, scale numerical data, and train a Logistic Regression model. I also learned how to compare model performance using accuracy.
