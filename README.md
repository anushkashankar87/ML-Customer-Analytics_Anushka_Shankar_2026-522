# ML Customer Analytics – Supervised Learning Notebooks

**Anushka Shankar** · Roll No. 2026/522

## Contents
All notebooks use the same dataset and run on their own (locally or via the **Open in Colab** badge at the top of each).

| # | Notebook | Topics | Status |
|---|---|---|---|
| 1 | `Supervised_Learning_Part_1_Data_Pre_Processing_Anushka_Shankar_2026_522.ipynb` | Exploring the data; cleaning inconsistent text, numbers stored as text, decimal commas, hidden zeros, mixed date formats, duplicates and outliers; missing values; encoding; train/test split; feature scaling | ✅ Complete |
| 2 | `Supervised_Learning_Part_2_Data_Pre_Processing_Anushka_Shankar_2026_522.ipynb` | Going deeper: comparing imputation strategies (group-wise, KNN, missing indicators), outlier methods (IQR, z-score, capping), skewness and log transforms, encoding alternatives, binning, Standard/MinMax/Robust scaling, feature engineering | ✅ Complete |
| 3 | `Supervised_Learning_Part_3_Pipelines_Anushka_Shankar_2026_522.ipynb` | `Pipeline` and `ColumnTransformer`, linear regression on annual spend, leak-free cross-validation, `GridSearchCV`, predicting for new raw customers | ✅ Complete |
| 4 | `Supervised_Learning_Part_4_Data_Visualisation_Anushka_Shankar_2026_522.ipynb` | Skewness, outliers and boxplots, spread, relationships and correlation heatmap, business questions (groupby, crosstab, pivot tables) with charts, EDA workflow | ✅ Complete |
| 5 | `Supervised_Learning_Part_5_Linear_Regression_Anushka_Shankar_2026_522.ipynb` | Linear regression in depth: equation by hand, OLS summary, t/F tests, confidence vs prediction intervals, residual diagnostics, Breusch–Pagan, VIF, Durbin–Watson, influence, transformations, Ridge/Lasso | ✅ Complete |
| 6 | `Supervised_Learning_Part_6_Regression_Algorithms_Anushka_Shankar_2026_522.ipynb` | Business case: simple vs multiple linear vs logistic regression, each with a management interpretation; probabilities, confusion matrix, precision/recall and choosing a decision threshold | ✅ Complete |
| — | `customers.csv` | Messy made-up retail customer dataset: 1,000 customers, 15 columns incl. decimal values; targets `Purchased` (Yes/No) and `Annual_Spend` (₹) | — |

## Tools
Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · statsmodels
