# Medicare Part D Capstone: Analysis Notebooks

Exploratory analysis, diagnostics and predictive modeling for my capstone, **What Drove Medicare Part D Spending, 2019–2023?**

**Research question:** Did high-cost drugs drive Part D price growth, or does market competition (single-source vs. multi-source drugs) explain it?

## Files

| File | What it is |
|---|---|
| `PartD_EDA.Rmd` | R Markdown notebook (source code and write-up) |
| `PartD_EDA.html` | Knitted report with all outputs and figures. Open this to read the analysis. |
| `PartD_Tableau_Data.xlsx` | Cleaned CMS Medicare Part D Spending by Drug data, 2019–2023 |
| `PartD_Modeling.Rmd` | Predictive modeling notebook: linear regression, lasso, random forest and gradient boosting |
| `PartD_Modeling.html` | Knitted modeling report with metrics, tuning results and feature importance |
| `partd_model_ready.csv` | Model-ready dataset produced by the notebook, used by the DoubleML/causal forest stage |

## What the EDA notebook covers

1. **Data integrity:** missing values (CMS small-count suppression), unbalanced panel, outliers (IQR rule, winsorizing)
2. **EDA:** descriptive statistics, distributions of the outcome and features, Spearman correlation matrix
3. **Hypothesis tests:** Welch t-test, Welch ANOVA, chi-square and Spearman correlation, each with a non-parametric check
4. **Multicollinearity:** exact linear dependence (`alias`), VIF before and after remediation
5. **Treatment imbalance:** single- vs. multi-source balance, propensity-score overlap, trimming and inverse-probability weighting

## What the modeling notebook covers

1. **Data preparation:** one-hot encoding, standardized features, stratified 80/20 train/test split, leakage controls
2. **Model tournament:** baseline, linear regression, lasso, random forest and gradient boosting, tuned with 5-fold cross-validation
3. **Evaluation:** test-set RMSE, R² and MAE; predicted-vs-actual and residual plots
4. **Feature importance:** permutation importance, boosting relative influence and lasso coefficients

## How to reproduce

1. Clone this repository and open the folder in RStudio.
2. Install the packages:
   ```r
   install.packages(c("readxl", "dplyr", "tidyr", "ggplot2", "car", "knitr", "rmarkdown", "scales", "glmnet", "ranger", "gbm"))
   ```
3. Open `PartD_EDA.Rmd` or `PartD_Modeling.Rmd` and click **Knit**. The data file must be in the same folder.

## Data source

Centers for Medicare & Medicaid Services, *Medicare Part D Spending by Drug*, 2019–2023 (data.cms.gov). Spending is gross (before rebates) and adjusted to 2023 dollars with CPI-U.
