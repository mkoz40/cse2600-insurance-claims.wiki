# Discussion

[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

## What Worked

One aspect of our research that went well was identifying and eliminating data leakage early in the modeling process. This allowed us to develop models that better reflected the information available to insurance companies when estimating future claim expenses. Additionally, incorporating interaction and polynomial terms improved our linear regression model, while gradient boosting further improved predictive accuracy.

## Potential Improvements

One area that could be improved is our ability to accurately predict larger insurance payouts. As demonstrated by our residual plots, prediction errors generally increased as predicted claim amounts increased. Additionally, approximately 37.7% of observations had no claims paid, making it difficult to accurately predict both zero and nonzero payouts. One potential solution would be to develop a two-stage model that first predicts whether a policyholder will receive a payout and then estimates the amount of that payout.

## Future Research Questions

Future research could explore whether other modeling techniques, such as random forests or generalized linear models, could improve predictive accuracy. We could also investigate how changes in healthcare costs, inflation, and policyholder behavior affect model performance over time. Finally, testing our models on additional insurance datasets would help determine whether our findings are generalizable to other policyholder populations.
