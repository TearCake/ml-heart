# Heart Disease Prediction

## Problem
Predict whether a patient has heart disease based on clinical features like age, 
cholesterol, chest pain type, and maximum heart rate.

## Dataset
- Source: Kaggle — Heart Failure Prediction Dataset
- 918 patients, 12 features
- Target: HeartDisease (0 = No, 1 = Yes)

## Results
|        Model        | Accuracy |
|---------------------|----------|
|    Random Forest    |  88.04%  |
|        XGBoost      |  85.87%  |
| Logistic Regression |  85.33%  |
|    Decision Tree    |  80.98%  |

## Best Model
Random Forest with 88.04% accuracy

## Key Findings
- ASY (Asymptomatic) chest pain is the strongest predictor of heart disease
- MaxHR and Oldpeak are the most important numerical features
- Males in this dataset had significantly higher heart disease rate
- Random Forest outperformed XGBoost with default hyperparameters on this dataset size
