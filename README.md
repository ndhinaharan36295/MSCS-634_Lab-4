# MSCS-634 Lab 4: Regression Modeling and Regularization — Diabetes Dataset

Author: Nitish Dhinaharan

Course: MSCS-634 Advanced Big Data and Data Mining

## Overview

This lab explores a range of regression techniques to model disease progression using the Diabetes dataset from sklearn.datasets. The objective was to understand how different regression models (Simple Linear Regression, Multiple Regression, Polynomial Regression, Ridge Regression, and Lasso Regression) perform on a real-world medical dataset and how regularization can reduce overfitting and improve generalization. Throughout the analysis, model performance was evaluated using MAE, MSE, RMSE, and R², supported by visualizations to better interpret predictive behavior and model fit.

## Key Insights

1. Model Performance Comparison

Simple Linear Regression using only the BMI feature performed poorly, explaining only about 23% of the variance and producing high prediction error. In contrast, Multiple Linear Regression significantly improved both accuracy and explanatory power by incorporating all available clinical features, confirming that disease progression is influenced by multiple interacting variables. Polynomial Regression offered little benefit even at degrees 2 and 3, showing that adding nonlinear terms to a single weak predictor does not meaningfully improve results.

2. Effectiveness of Regularization (Ridge & Lasso)

The strongest performance came from the regularization models. Ridge Regression consistently improved stability and reduced error, especially at higher alpha values. Lasso Regression, particularly with α = 1.0, achieved the best overall results—lowest RMSE and highest R²—indicating its effectiveness at both reducing overfitting and performing implicit feature selection by shrinking irrelevant coefficients. These findings underscore the value of regularization when dealing with correlated predictors and datasets where not all features contribute equally to prediction accuracy.

3. Insights About the Diabetes Dataset

The dataset’s target variable is influenced by multiple moderately correlated clinical features rather than any single dominant predictor. This is why multivariate models and regularization techniques outperform simple or polynomial forms applied to individual features. The success of Lasso also suggests that only a subset of the dataset’s features are truly influential, highlighting the importance of feature selection in medical prediction tasks.

## Challenges

One of the key challenges in this lab involved determining which regression approaches offered meaningful improvements without introducing overfitting. Polynomial regression, while nonlinear, did not improve performance because BMI alone is not sufficiently predictive, reinforcing the need to test features before increasing complexity. Choosing appropriate regularization strengths (alpha values) required experimentation, as overly small alpha values behave like standard linear regression, while overly large values oversuppress the coefficients. Feature scaling was also necessary to ensure fair treatment across all models, especially for Ridge and Lasso. Additionally, interpreting scatter plots and performance metrics required attention to ensure that improvements were genuine and not artifacts of overfitting or noise. These decisions helped develop a clearer understanding of model behavior and the tradeoffs involved in regression modeling.
