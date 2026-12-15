# Modeling Techniques
[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

For our first modeling technique, we used multiple linear regression to predict the total amount of insurance claims paid. Initially, we used annual premiums, visits in the previous year, and network tier as our predictors. We chose multiple linear regression because our response variable is continuous, and it provides a simple, interpretable baseline for evaluating more complex models. However, its assumption of linear relationships may limit its ability to accurately predict insurance payouts.

For our second modeling technique, we used a Gradient Boosting Machine (GBM), which sequentially builds decision trees to correct errors made by previous trees. We chose gradient boosting because insurance payouts may depend on complex, nonlinear relationships and interactions between predictors. We also used five-fold cross-validation to tune our hyperparameters and reduce the risk of overfitting.

## Multiple Linear Regression

<!-- TODO: Explain both regression specifications and why linear regression is appropriate. -->

[linear.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/linear.py) · [linear_improved.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/linear_improved.py) · [gradient_boosting_model.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/gradient_boosting_model.py)

## Gradient Boosting

<!-- TODO: Describe gradient boosting and explain why it suits this problem. -->
