# R Statistical Analysis

Two self-contained R notebooks applying classical statistical analysis — descriptive statistics,
hypothesis testing, and linear regression with full diagnostics — to public datasets. Both fetch
or load their data automatically, so no local data files are needed.

## Notebooks

### [`bulgaria-regional-demographics.ipynb`](bulgaria-regional-demographics.ipynb)

Descriptive statistics and hypothesis testing on Eurostat's regional population data
(`demo_r_pjanaggr3`) for Bulgaria's 28 NUTS-3 regions, fetched live via the `eurostat` R package.

- Population pyramids, a heatmap, and a treemap of population by region, sex, and age group
- Three hypothesis tests, each chosen to fit the question at hand: a Shapiro-Wilk normality test
  on population counts by sex, a Kolmogorov-Smirnov test comparing age-group distributions, and a
  Wilcoxon signed-rank test comparing Bulgaria's regional median population to the European median
- A contingency table analysis of population by sex and region, tested for independence with
  Pearson's Chi-squared test, plus a discussion of why a statistically significant result can
  still correspond to a practically small effect at this sample size

### [`storm-index-regression-analysis.ipynb`](storm-index-regression-analysis.ipynb)

Linear regression modeling of the **Storm Index** (a measure of Atlantic tropical storm activity)
using the built-in `ex1028` dataset from the `Sleuth2` package (1950-1997 storm counts, hurricane
counts, sea surface temperature, and West African rainfall).

- Progressive model building: single numeric regressor → categorical regressor → combined model
  with interaction terms → backward stepwise selection via AIC (`step()`) for the final model
- Full diagnostics at each stage: residual plots, Shapiro-Wilk normality test, Breusch-Pagan test
  for heteroscedasticity, and Cook's distance / leverage plots for influential points
- Explicit correlation-vs-causation framing when interpreting regression coefficients

## Running it

Both notebooks use an R kernel (e.g. via [IRkernel](https://irkernel.github.io/) in Jupyter).
Install the required packages once:

```r
install.packages(c("eurostat", "dplyr", "ggplot2", "treemap", "RColorBrewer",
                    "Sleuth2", "plotly", "lmtest"))
```

Then open either notebook and run all cells — both pull their data automatically (Eurostat API /
bundled `Sleuth2` dataset), so nothing needs to be downloaded manually.

**Note:** analysis commentary in both notebooks is in Czech (original coursework language) —
happy to translate on request.
