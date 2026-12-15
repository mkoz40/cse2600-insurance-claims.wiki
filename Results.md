# Results
To evaluate the performance of both models, we compared their Root Mean Squared Error (RMSE) using the same testing dataset of 33,000 observations. We chose RMSE because it penalizes larger prediction errors more heavily, which is particularly important when estimating insurance reserves.

Multiple linear regression produced an RMSE of $1,416.04, while gradient boosting produced an RMSE of $1,175.24, representing approximately a 17% reduction in prediction error as measured by RMSE. Additionally, gradient boosting achieved an R² of 0.748, explaining approximately 74.8% of the variation in total claims paid.

Although multiple linear regression was easier to interpret, gradient boosting was ultimately our preferred modeling technique due to its superior predictive accuracy. Its ability to capture nonlinear relationships and interactions between predictors likely contributed to its improved performance, making it more suitable for estimating future insurance claim expenses.

[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

## Visualizations

<!-- TODO: Select plots and explain what each shows. -->

[Figures](https://github.com/mkoz40/cse2600-insurance-claims/tree/main/figures)

## Evaluation Metrics

<!-- TODO: Report metrics and distinguish the holdout split from cross-validation. -->

[Final presentation (PDF)](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/presentation/CSE%202600%20Presentation.pdf)

## Method Comparison

<!-- TODO: Compare the methods under the same evaluation conditions. -->
