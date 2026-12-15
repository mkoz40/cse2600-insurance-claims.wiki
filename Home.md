# Introduction

Being able to accurately forecast the total claims a policyholder will generate in a year is crucial to the solvency of an insurance company. A traditional business can know the cost of producing a good or service before selling it and is therefore able to incorporate this cost in the final price. An insurer cannot do this, as the cost of a policy is unknown until a policyholder files a claim. Insurers must therefore model the risk of each pool of policyholders and set aside the necessary reserves to cover the claims that will follow. 

Our original plan was to model the factors that dictate housing prices. However, we used a very similar dataset in class, and therefore Professor Lamoureux asked us to consider a new topic, and we switched to health insurance. Our goal was to see how an insurer could use policyholder data that is available before the policy term starts to model total claims paid in a year, and which modeling approach works best for setting reserves. 

We compared two modeling techniques. The first is multiple linear regression (MLR), which is simple, fast, and sets a standard interpretable baseline since each coefficient has a clear meaning, which matters when pricing and reserves must be explained. The second model is a gradient-boosted model (GBM), which is non-parametric, so it can pick up non-linear effects and interactions without us specifying them ahead of time. The main question is whether the GBM’s improved accuracy justifies its complexity compared to the MLR.

## Table of Contents

1. [Introduction](https://github.com/mkoz40/cse2600-insurance-claims/wiki)
2. [Data](https://github.com/mkoz40/cse2600-insurance-claims/wiki/Data)
3. [Modeling Techniques](https://github.com/mkoz40/cse2600-insurance-claims/wiki/Modeling-Techniques)
4. [Results](https://github.com/mkoz40/cse2600-insurance-claims/wiki/Results)
5. [Discussion](https://github.com/mkoz40/cse2600-insurance-claims/wiki/Discussion)
6. [Conclusion](https://github.com/mkoz40/cse2600-insurance-claims/wiki/Conclusion)
