# Conclusion

[Back to Home](https://github.com/mkoz40/cse2600-insurance-claims/wiki)

The GBM is the best model by predictive performance, but its gains over the interactions model are moderate and inflated by its floored predictions. Annual premium and prior-year visits carry most of the signal in both techniques. We recommend the following. 

1. Use the GBM for more technical audiences and when accuracy is the priority. It has a lower error and lacks negative predictions, which makes it better for reserving. 

2. Use the interaction regression when the audience is less technical. It trains much quicker and explains about 70% of the variation, as well as showing the direct effects of each variable on claims. It is a good stand-in for the GBM because it captures what the GBM deems the most important: a linear relationship with annual premium, and a quadratic relationship with visits last year. 

Our work has limitations too. The metadata states that this real data and all variables would be known before the prediction period, but we are unable to independently verify that claim. We also put a floor on the predictions of the GBM but not the linear model, which is a logical error that gives the GBM an advantage in model evaluation. This floor is the first thing that we would fix in the next steps. Lastly, we did not test a generalized linear model, even though the heteroskedasticity makes it seem likely that one would fit the data better. Finally, 37.7% of records have zero claims, which could be better fit by a model that predicts a lot of zeros and only has positive predictions. 

I have also concluded that Josh Allen is the best quarterback in the NFL, and the Bills are winning the Super Bowl. (Shameless pandering)