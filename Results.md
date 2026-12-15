# Results
[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

The GBM was the most accurate model on every error metric, and the interactions model was the best linear model. The table compares all five models with 5-fold cross-validation. Once again, the GBM’s predictions were floored at 0 and the linear model’s were not, so the comparison is not perfect. 

| Metric | Null | Main Effects | Interactions | Full | GBM |
|---|---:|---:|---:|---:|---:|
| RMSE | 2,305.5 | 1,418.0 | 1,259.8 | 1,417.7 | 1,151.9 |
| MSE | 5,315,162 | 2,010,805 | 1,587,157 | 2,009,966 | 1,326,810 |
| MAE | 1,415.4 | 839.7 | 727.7 | 839.3 | 606.5 |
| R-Squared | 0.000 | 0.622 | 0.701 | 0.622 | 0.750 |
| Negative Predictions | 0 | 16,298 | 10,767 | 16,286 | 0 |
| Training Time (s) | 0.038 | 0.061 | 0.075 | 0.627 | 410.276 |

The interaction and polynomial terms improved the linear model, raising R-squared from 0.622 to 0.701 and lowering RMSE from 1,418.0 to 1,259.8. This means that the effect of visits depends on health and usage, which the main effects model cannot capture. Adding every possible variable adds almost no benefits, showing that we were successful in using backward selection to remove insignificant variables and find where the main predictive information was. 

The GBM further lowered RMSE by 8.6% (1,151.9 versus 1,259.8) and MAE by 17% (606.5 versus 727.7) using the interaction model to compare it and raised the R-Squared to 0.750. As mentioned, the code for the GBM put a floor on the predictions of the GBM, giving it a significant advantage over the linear models, which predicted a negative amount on over 10% of records. 

### GBM Performance Analysis

![GBM Performance Analysis](https://raw.githubusercontent.com/mkoz40/cse2600-insurance-claims/main/figures/cse%20gbm%202600.png)

[Final presentation (PDF)](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/presentation/CSE%202600%20Presentation.pdf)
