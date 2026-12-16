# Telco Customer Churn Prediction

Predicting which telecom customers are likely to leave, using machine learning.

## Dataset
Telco Customer Churn (7,043 customers).
File: WA_Fn-UseC_-Telco-Customer-Churn.xls (CSV format despite the extension).

## Best Model: Logistic Regression
Selected by F1 score on the churn class.

| Metric | Score |
|---|---|
| Accuracy | 0.739 |
| Precision (churn) | 0.505 |
| Recall (churn) | 0.783 |
| F1 (churn) | 0.614 |
| ROC-AUC | 0.842 |

The model catches about 78% of churning customers, but about half of its churn alerts are false positives.

## Top Factors (model coefficients)
- Two-year contract: lowers churn risk
- Fiber optic internet: raises churn risk
- Longer tenure: lowers churn risk
- One-year contract: lowers churn risk
- Monthly charges: negative coefficient, to be interpreted with care as it may be correlated with other features

## How to Run
Open telco_churn_project (1).ipynb in Jupyter and run all cells.
