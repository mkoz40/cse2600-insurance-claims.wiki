# Data
The dataset we used contained 54 variables and 100,000 observations. Our response variable was total claims paid, while some of our important predictors included annual premiums, visits in the previous year, and network tier. These variables provide insight into a policyholder's healthcare utilization and insurance coverage.

There were concerns with data leakage. For example, total claims paid was the product of claims count and average claim amount. Therefore, using an interaction term for these variables resulted in an R² of 1, which would be perfect if insurance companies knew how many claims a policyholder would file before the policy term started. Based on this finding, we decided to only use variables that could be known before reserves are set.

During preprocessing, we removed variables that introduced data leakage, used one-hot encoding to convert categorical variables into numerical indicators, and split the dataset into training and testing sets.

The dataset is relevant because it contains information that insurance companies could use to estimate future claim expenses. Additionally, approximately 37.7% of policyholders had no claims paid, while others had significantly higher payouts. This right-skewed distribution is consistent with what we would expect from real-world insurance claims data. 

[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

## Important Features

<!-- TODO: Identify the target and explain the key predictors. -->

[Dataset and source](https://github.com/mkoz40/cse2600-insurance-claims/blob/main/data/README.md)

## Preprocessing

<!-- TODO: Describe how variables were selected, checked, and encoded. -->

## Relevance and Credibility

<!-- TODO: Explain why the data fit the question and assess the source’s credibility. -->
