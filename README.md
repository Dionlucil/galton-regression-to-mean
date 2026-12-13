# Regression to the mean in Galton's family heights

Francis Galton's 1886 records give the heights of 934 adult children in 205 families, with both parents' heights. This notebook asks three things of the data: how strongly child height follows mid-parent height, whether regression to the mean is about inheritance or just about correlation below 1, and how much the uncertainty changes once you admit that siblings are not independent.

## Data

`GaltonFamilies` from the R package `HistData`, transcribed from Galton's notebook by Beverley Shipley (2001) and documented in Hanley, J. A. (2004), "Transmuting" women into men: Galton's family data on human stature, *The American Statistician* 58, 237-243. The CSV copy comes from the Rdatasets archive: https://vincentarelbundock.github.io/Rdatasets/csv/HistData/GaltonFamilies.csv (a copy is in `data/`).

Mid-parent height is Galton's (father + 1.08 x mother) / 2. Daughters' heights are multiplied by 1.08 in the same way so sons and daughters can be pooled; a model with a sex term is fitted as a check.

## Method

Least squares slope of child on mid-parent height, with

ŷ = ȳ + β̂ (x − x̄),  β̂ = r · s_y / s_x

Then the father-son regression in both directions, a simulation of X = F + e₁, Y = F + e₂ where both slopes equal σ_F² / (σ_F² + σ_e²), and two family-aware uncertainty estimates: a cluster-robust sandwich variance and a bootstrap that resamples whole families (5,000 replicates).

## Results

| | value |
|---|---|
| Slope, child on mid-parent | 0.713 |
| 95% interval, family bootstrap | 0.607 to 0.811 |
| R² | 0.247 |
| SE naive / cluster-robust / bootstrap | 0.041 / 0.051 / 0.052 |
| Residual intraclass correlation (siblings) | 0.19 |
| Son on father slope / father on son slope | 0.447 / 0.345 |
| Slope with a sex term instead of 1.08 rule | 0.687 (cluster SE 0.049) |
| Slope for sons / daughters | 0.713 / 0.714 |

Sons of the tallest tenth of fathers are 1.79 in above the son mean while their fathers were 3.97 in above. Fathers of the tallest tenth of sons are 1.94 in above the father mean while the sons were 4.44 in above. Regression to the mean shows up in both directions, and the noise-only simulation reproduces it.

![Regression to the mean](figures/regression_to_mean.png)

## Caveats

Galton's families are not a random sample, many heights were self-reported and rounded, and 29 children with non-numeric heights are not in the data set. The 1.08 scaling is a convention. The mid-parent slope is not heritability: families share environment as well as genes.

## Files

- `galton_regression.ipynb`: the analysis, executed, with outputs
- `build.py`, `concl.py`: build the notebook
- `cards.py`: makes the four summary cards in `cards/`
- `results_*.csv`: tables written by the notebook
- `figures/`: charts from the notebook

Run: `python build.py`, then `jupyter nbconvert --to notebook --execute --inplace galton_regression.ipynb`. Needs numpy, pandas, scipy, matplotlib.
