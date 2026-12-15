# Data
[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

## Important Features

The dataset we used contained 54 variables and 100,000 observations. Our response variable was total claims paid, while some of our important predictors included annual premiums, visits in the previous year, and network tier. These variables provide insight into a policyholder's healthcare utilization and insurance coverage.

There were concerns with data leakage. For example, total claims paid was the product of claims count and average claim amount. Therefore, using an interaction term for these variables resulted in an R² of 1, which would be perfect if insurance companies knew how many claims a policyholder would file before the policy term started. Based on this finding, we decided to only use variables that could be known before reserves are set.

Annual premium has by far the strongest correlation with the target, followed by visits in the previous year, chronic condition count, and risk score.

| Predictor | Correlation with Total Claims Paid |
|---|---|
| annual_premium | 0.714 |
| visits_last_year | 0.442 |
| chronic_count | 0.366 |
| risk_score | 0.308 |


[Dataset and source](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/data/README.md)

## Preprocessing

Prior to actualizing our models, we had to ensure that all of the variables could be adequately leveraged. The only variable with missing values was alcohol use frequency for about 30% of records. We set each of these to “missing” as there was no clear way to fill them in, and removing 30% of observations could have biased the coefficients and shrunk the sample. It was imperative that we correctly distinguish which variables were numerical versus categorical. Due to regression requiring purely numerical inputs, we converted selected categorical variables into dummy variables with one-hot encoding. In addition to this, excluding variables claims_count and avg_claim_amount was necessary due to the data leakage they would introduce; they are directly related to our target variable. This became apparent when a model including an interaction between the two variables had an R-Squared of 1. We obviously stopped here and called Travelers, because we solved reserving. After doing that, we removed those two variables along with all variables not known before reserves would be set for a period.  The dataset’s metadata said that the rest of the variables met this condition. We also performed feature engineering when creating additional predictors such as visits_x_chronic, premium_x_visits, as well as visits_squared, which permitted us to examine more complex relationships. 

## Relevance and Credibility

We deemed this dataset as relevant to our project as it contained a myriad of variables that could prove to be useful in predicting our target variable. It contains 54 variables that could aid our estimations and the 100,000 observations gave us ample data to compare modeling techniques that were designed. We took the dataset from Kaggle and it the data seems like it would align closely with what real insurance companies would utilize to estimate future costs. In addition to this, the approximate 37.7% of policyholders having no claims paid while others having extremely high payouts seems plausible; this right-skew distribution does seem realistic. The dataset does not clarify if it was synthetically generated or real, which would make us doubt applying it in practice.
