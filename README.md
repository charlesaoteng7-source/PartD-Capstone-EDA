# Medicare Part D Capstone: EDA and Pre-ML Diagnostics

Exploratory data analysis, hypothesis testing and data-quality checks for my capstone, **What Drove Medicare Part D Spending, 2019–2023?**

**Research question:** Did high-cost drugs drive Part D price growth, or does market competition (single-source vs. multi-source drugs) explain it?

## Files

| File | What it is |
|---|---|
| `PartD_EDA.Rmd` | R Markdown notebook (source code and write-up) |
| `PartD_EDA.html` | Knitted report with all outputs and figures. Open this to read the analysis. |
| `PartD_Tableau_Data.xlsx` | Cleaned CMS Medicare Part D Spending by Drug data, 2019–2023 |
| `partd_model_ready.csv` | Model-ready dataset produced by the notebook, used by the DoubleML/causal forest stage |

## What the notebook covers

1. **Data integrity:** missing values (CMS small-count suppression), unbalanced panel, outliers (IQR rule, winsorizing)
2. **EDA:** descriptive statistics, distributions of the outcome and features, Spearman correlation matrix
3. **Hypothesis tests:** Welch t-test, Welch ANOVA, chi-square and Spearman correlation, each with a non-parametric check
4. **Multicollinearity:** exact linear dependence (`alias`), VIF before and after remediation
5. **Treatment imbalance:** single- vs. multi-source balance, propensity-score overlap, trimming and inverse-probability weighting

## How to reproduce

1. Clone this repository and open the folder in RStudio.
2. Install the packages:
   ```r
   install.packages(c("readxl", "dplyr", "tidyr", "ggplot2", "car", "knitr", "rmarkdown", "scales"))
   ```
3. Open `PartD_EDA.Rmd` and click **Knit**. The data file must be in the same folder.

## Data source

Centers for Medicare & Medicaid Services, *Medicare Part D Spending by Drug*, 2019–2023 (data.cms.gov). Spending is gross (before rebates) and adjusted to 2023 dollars with CPI-U.
