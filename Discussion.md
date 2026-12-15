# Discussion

[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

As mentioned in class, prediction and inference run in opposite directions. The GBM is more accurate but also took 410 seconds to train the one model, compared to under one second for any of the regression models, as the process of building trees sequentially takes a long time. The GBM is also much harder to explain to non-technical audiences. The regression coefficients give the actual effect of changing a variable on claims, and the interaction model already explains about 70% of the variation in the dataset. In return, the GBM needs less data preparation for missing values and outliers, as well as handling non-linear relationships without having to specify them like in the interactions model. 

The best outcome from comparing the models is that they agree on what variables are important and their relationships to the response variable. That is, the annual premium’s relationship is linear, and the visits' relationship is quadratic. Also, the eight-variable model being only slightly worse than the full model makes us think that we did a good job finding the right predictors. 
