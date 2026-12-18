# Rice Yield Experiment

## Data

**Data Source:** Gomez, K.A. and Gomez, A.A.. 1984, Statistical Procedures for Agricultural Research. Wiley-Interscience. Page 143

**Access:** Use the `gomez.splitsplit` dataset found in the R package `agridat`

### Data Structure
 
**Experimental Design:**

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

1. Nitrogen levels 80, 110, and 140 produce the highest yields for each rice variety, and are not significantly different from each other. If there are no other drawbacks to choosing a fertilizer with a higher nitrogen level (such as cost), then 140 kg/ha is optimal for rice varieties 2 and 3, and 80 kg/ha is optimal for variety 1. If we wish to choose the lowest nitrogen level that produces a significantly higher yield, then 80 kg/ha is optimal for all 3 varieties.

![Rice Yield by Fertilizer and Variety](nitro-gen.png)

2. The "Intensive" management practice produces significantly higher yields for all 3 varieties of rice. Yield increases significantly between each increase in management level. The size of the average yield difference should be compared to the difference in labor and material costs to determine the optimal management practice.

![Rice Yield by Management Practice and Variety](mgmt.png)

3. For all 3 varieties, the best combination of fertilizer nitrogen level and management practice is "Intensive" management and either 140 or 110 kg/ha of nitrogen. 
