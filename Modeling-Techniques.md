# Modeling Techniques
[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

[linear.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/linear.py) · [linear_improved.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/linear_improved.py) · [gradient_boosting_model.py](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/src/gradient_boosting_model.py)
## Multiple Linear Regression

The first modeling technique we used was multiple linear regression using ordinary least squares. We thought this would be an excellent starting point due to its efficiency as well as the potential for its coefficients to give us greater insight on the impact of individual variables. The eight variables we found most relevant were annual_premium, visits_last_year, network_tier, age, smoker, chronic_count, hospitalizations_last_3yrs, and plan_type; we avoided using claim count and average claim amount due to the data leakage they would enable. These predictors were ascertained as the most relevant to our model through backward selection. After making this initial model, we opted to add two interaction terms (visits_x_chronic & premium_x_visits) as well as one polynomial term (visits_squared). These additional terms were evidently rather successful, and increased our R<sup>2</sup> from 0.622 to 0.701, a reasonable improvement. These specific predictors helped us account for the relationship between medical visits and claims paid could differ based on the number of chronic conditions or their premium, and the polynomial term let us account for the nonlinear relationship between medical visits and claims paid. Overall the linear regression model performed moderately well considering its low computational requirements. 



## Gradient Boosting

For our second modeling technique, we used a Gradient Boosting Machine (GBM), which sequentially builds decision trees to correct errors made by previous trees. We chose gradient boosting because insurance payouts may depend on complex, nonlinear relationships and interactions between predictors. We also used five-fold cross-validation to tune our hyperparameters and reduce the risk of overfitting.
