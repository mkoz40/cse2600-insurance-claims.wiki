# Modeling Techniques
[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

[linear.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/linear.py) · [linear_improved.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/linear_improved.py) · [gradient_boosting_model.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/gradient_boosting_model.py)
## Multiple Linear Regression

The first modeling technique we used was multiple linear regression using ordinary least squares, with total claims paid modeled in dollars and no transformation. We thought this would be an excellent starting point due to its efficiency as well as the potential for its coefficients to give us greater insight on the impact of individual variables. The eight variables we found most relevant were annual_premium, visits_last_year, network_tier, age, smoker, chronic_count, hospitalizations_last_3yrs, and plan_type; we avoided using claim count and average claim amount due to the data leakage they would enable. These predictors were ascertained as the most relevant to our model through backward selection. We fit four models. The null model contains only the intercept and is a baseline average. The full model used every eligible variable to show the value of extra information. After making this initial model, we opted to add two interaction terms (visits_x_chronic & premium_x_visits) as well as one polynomial term (visits_squared). These additional terms were evidently rather successful, and increased our R<sup>2</sup> from 0.622 to 0.701, a reasonable improvement. These specific predictors helped us account for the relationship between medical visits and claims paid could differ based on the number of chronic conditions or their premium, and the polynomial term let us account for the nonlinear relationship between medical visits and claims paid. Overall the linear regression model performed moderately well considering its low computational requirements. 

To test models, we used 5-fold cross-validation, which uses every observation for training four times and for testing once, so the estimate does not vary as much by which split is used.  

![Multiple Linear Regression Analysis](https://raw.githubusercontent.com/mkoz40/cse2600-insurance-claims/main/figures/mutiple%20linear%20regression%20analysis.png)

Based on the residual plot, it appears that residual variance grows with the predicted mean. Running a Breusch-Pagan test confirms this heteroskedasticity with a p-value below 0.001, while the mean of the residuals was roughly zero. The decile chart shows the largest gap between predicted and actual claims in the lowest decile, which the interaction terms slightly corrected. The interaction model also tracked actual claims more closely in higher deciles, such as decile 9. Because of the heteroskedasticity, a generalized linear model may have handled the data better than ordinary least squares. 

## Gradient Boosting

Our second model was a gradient-boosted model, which builds decision trees sequentially, so that each tree corrects the errors of the trees before it. We set a maximum of 1,000 trees, and early stopping ended training at about 500. We picked hyperparameters using a grid search algorithm, although it is difficult to do this on a Mac. Therefore, it is possible that the algorithm was a bit greedy and did not test a very large range of possible combinations. The fitted hyperparameters are below. 

| Hyperparameter | Fitted Value |
|---|---|
| Learning Rate | 0.01 |
| Maximum Depth | 6 |
| Minimum Leaf Sample | 10 |
| Number of Trees | 1,000 |
| Subsample | 0.7 |

The GBM’s residuals are very similar to those of the linear models, but the decile chart performed best. Part of this may come from our code flooring the GBM’s predictions at 0. That makes sense for claims, but it gave the GBM an advantage the linear model didn’t get. Feature importance showed that annual premium and visits in the last year together account for about 92% of the GBM’s importance. The GBM treats premium as an essentially linear relationship, while visits had a diminishing relationship. Binary dummy variables offer fewer possible splits than the continuous variables, making it possible that the GBM’s importance understates their contributions. 
