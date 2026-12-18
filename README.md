# Rice Yield Experiment

## Executive Summary

Rice yield was measured across an experimental field for 3 varieties of rice, fertilizers with 5 levels of nitrogen, and 3 different management practices in a randomized complete block factorial split-split plot design. A mixed model with random effects for each level of randomization in the experiment was used to model the yield of rice from each of 135 locations within the field. 

The effect of nitrogen level on yield differs by rice variety, with Variety 1 producing the highest yield at 80 kg/ha and Varieties 2 & 3 producing the highest yield at 140 kg/ha. Yield for Variety 1 took a slight downward turn past 80 kg/ha, while yield for Varieties 2 and 3 increased steadily across all 5 nitrogen levels. 

Variety 3 produces significantly more rice than Varieties 1 and 2 at all nitrogen levels, and Variety 2 produces significantly more rice at all nitrogen levels except 0 kg/ha.

The effect of management practice on yield was independent of nitrogen level and rice variety. "Intensive" management produced the highest yield by about 0.8 t/ha over "Optimum" management, and 1.4 t/ha more than "Minimum" management. 

If the goal is simply to produce the most rice possible, then farmers should plant rice variety 3 and use fertilizer with 140 kg/ha of nitrogen and Intensive management practices. If the goal is to balance yield with costs across all 3 varieties, then farmers should use Intensive management practices with 80 kg/ha fertilizer.

A cost-benefit analysis to compare the increases in average rice yield to the increase in cost for fertilizer with higher nitrogen levels and the increase in labor and materials cost for more involved management practices. If the market price of rice justifies the higher costs at the estimated average yield quantity, then the optimal nitrogen levels and management practices found in this study for each variety of rice should be used. 


## Data Structure & Background

**Data Source:** 

This dataset comes from research done by Kwanchai A. Gomez and Arturo A. Gomez in the 1970’s and 1980’s. K. Gomez is Head of the Dept. of Statistics at the International Rice Research Institute in the Phillippines, and A. Gomez is a consultant to the Ministry of Agriculture of the Phillippines. The book on their research and methods can be found at https://tinyurl.com/gomez-data. The data for this specific experiment can be found starting on page 140.

**Reference:** Gomez, K.A. and Gomez, A.A.. 1984, Statistical Procedures for Agricultural Research. Wiley-Interscience. Page 143

**Access:** Use the `gomez.splitsplit` dataset found in the R package `agridat`

**Experiment Design:**

The data comes from an experiment with a randomized complete block factorial split-split-plot design.
- The experimental field was split into 15 rows and 9 columns. Columns 1-3, 4-6, and 7-9 form the 3 blocks. 
- Whole plots (rows 1-3, 4-6, 7-9, 10-12, and 13-15 within each block) were randomly assigned a fertilizer nitrogen level. 
- Sub-plots (columns within each whole plot) were randomly assigned a management practice.
- Sub-sub-plots (field location within each sub-plot) were randomly assigned a rice variety.

![Yield Across Experiment Field Labeled with Treatments](yield-heatmap.png)

**Data Dictionary:**

- `rep`: Block / Replication (Factor with levels R1, R2, or R3)
- `nitro`: Fertilizer Nitrogen level in kg/ha (Factor with levels 0, 50, 80, 110, or 140)
- `management`: Management Practice (Factors with levels 1 = "Minimum", 2 = "Optimum", and 3 = "Intensive")
- `gen`: Rice Variety / Genome (Factors with levels V1, V2, or V3)
- `yield`: Rice Yield (Numeric)


## Research Questions

1. Which nitrogen level provides the highest yield for each rice variety, and does it change depending on which management practice is used?
2. Which management practice level provides the highest yield for each rice variety, and does it change depending on which fertilizer is used?
3. Which combination of fertilizer, management practice, and rice variety provides the highest yield?

## Methodology & Modeling Notes

**Experimental Unit & Sample Size:** 

Rice yield from the plant at each row / column location in the field (n = 135)

**Cleaning & Transformations:** 

There were no transformations, imputations, exclusions, or any other noteworthy changes to the original dataset.

**Model Specification:** 

A mixed model with random effects for the blocks, whole-plots, and sub-plots was used initially. The block and sub-plot random effects had a variance of zero or near-zero, resulting in singularity in the model. These components will be silently dropped from uncertainty calculations resulting in too-narrow confidence intervals and inflating the type I error rate. 

A reduced model with blocks as a fixed effect and no sub-plot random effect was selected as the final model. Estimated marginal means and confidence intervals remained nearly the same for both models, with the reduced model being slightly more conservative.

**Diagnostics & Sensitivity Checks:** 

- There was not significant evidence of non-normality in the whole-plot and sub-sub-plot residuals, nor in the whole-plot random effects. 
- There was not significant evidence of heterogeneity of the whole-plot or sub-sub-plot residuals.
- Residuals did not show any evidence of remaining spatial dependence and can be assumed to be independent.

## Conclusions

1. Best Fertilizer Nitrogen Level for Each Variety:

- Nitrogen levels 80, 110, and 140 produce the highest yields for each rice variety. There is not significant evidence (at the 0.05 significance level when controlling for Type I errors across all pairwise tests) that the top 3 nitrogen levels produce different yield amounts for any variety.
- The effect of nitrogen on yield for Variety 1 diminishes past 80 kg/ha with a slight downward curve. This effect is statistically significant (p = 0.0032). 
- Yield increases linearly across all 5 nitrogen levels for Varieties 2 and 3 (p < 0.0001), so we expect 140 kg/ha to produce the highest yield for these varieties.

If there are no other drawbacks to choosing a fertilizer with a higher nitrogen level (such as cost), then 140 kg/ha is optimal for rice Varieties 2 and 3, and 80 kg/ha is optimal for Variety 1. 

If we wish to choose the lowest nitrogen level that produces a significantly higher yield, then 80 kg/ha is optimal for all 3 varieties. 

![Rice Yield by Fertilizer and Variety](nitro-gen-curve.png)

2. Best Management Practice:

- The "Intensive" management practice produces significantly higher yields for all 3 varieties of rice. 
- Yield increases significantly between each increase in management level (linear trend). Average yield increases by an estimated 0.6 t/ha from Minimum to Optimum management, and increases by 0.8 t/ha from Optimum to Intensive management.

Intensive management should be used for all 3 rice varieties unless the additional cost of labor and materials outweighs the increase in average yield. 

![Rice Yield by Management Practice and Variety](mgmt.png)

3. Best Combination of Nitrogen and Management Practice for Each Variety:

The best combination is "Intensive" management, plus fertilizer with 140 kg/ha of nitrogen for Varieties 2 & 3 and 80 kg/ha for Variety 1.

![Rice Yield by Fertilizer, Management Practice, and Variety](nitro-gen-mgmt.png)
