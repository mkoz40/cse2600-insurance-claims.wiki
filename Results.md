# Results
To evaluate the performance of our models, we used five-fold cross-validation and compared their Root Mean Squared Error (RMSE), Mean Absolute Error (MAE), and R². We chose RMSE as our primary metric because it penalizes larger prediction errors more heavily, which is particularly important when estimating insurance reserves.

![Multiple Linear Regression Analysis](https://raw.githubusercontent.com/mkoz40/cse2600-insurance-claims/main/figures/mutiple%20linear%20regression%20analysis.png)

The residual plots demonstrate that prediction errors generally become more dispersed as predicted claim amounts increase. Although incorporating interaction and polynomial terms improved the performance of multiple linear regression, gradient boosting ultimately produced the most accurate predictions.

Our best-performing linear regression model produced an RMSE of $1,259.80, while gradient boosting produced an RMSE of $1,151.90, representing approximately an 8.6% reduction. Additionally, gradient boosting reduced MAE by approximately 17% and achieved an R² of 0.750, explaining 75% of the variation in total claims paid.

![Gradient Boosting Model](https://raw.githubusercontent.com/mkoz40/cse2600-insurance-claims/main/figures/cse%20gbm%202600.png)

Although multiple linear regression was easier to interpret and significantly faster to train, gradient boosting was ultimately our preferred modeling technique due to its superior predictive accuracy. Its ability to capture nonlinear relationships and interactions between predictors likely contributed to its improved performance, making it more suitable for estimating future insurance claim expenses.

[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

## Visualizations

<!-- TODO: Select plots and explain what each shows. -->

[Figures](https://github.com/mkoz40/cse2600-insurance-claims/tree/main/figures)

## Evaluation Metrics

<!-- TODO: Report metrics and distinguish the holdout split from cross-validation. -->

[Final presentation (PDF)](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/presentation/CSE%202600%20Presentation.pdf)

## Method Comparison

<!-- TODO: Compare the methods under the same evaluation conditions. -->
