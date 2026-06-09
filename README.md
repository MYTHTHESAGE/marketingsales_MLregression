# Multiple Linear Regression - Multi-Channel Marketing Analysis

A data science project that builds a robust Multiple Linear Regression model using Python and statsmodels to predict Sales based on marketing spend across various channels (TV, Radio, Social Media, and Influencer size).

---

## Regression Equation (Quick Reference)

Sales = 218.5261 - 154.2971 * TV_Low - 75.3120 * TV_Medium + 2.9669 * Radio

*Where:*
- `TV_High` is the reference (baseline) category where `TV_Low = 0` and `TV_Medium = 0`.
- All variables are in units of $000s (e.g., spent $10,000 on Radio means `Radio = 10`, predicting a $29,669 sales increase, holding TV constant).

---

## Project Structure

```text
├── multiple_regression_analysis.ipynb   # Main analysis notebook (ASCII-only, fully executed)
├── marketing_sales_data.csv             # Raw dataset (TV, Radio, Social Media, Influencer, Sales)
└── README.md                            # This file
```

---

## Dataset Description

The dataset `marketing_sales_data.csv` contains 572 rows and 5 columns:

| Column | Description | Data Type | Units |
|---|---|---|---|
| `TV` | TV advertising budget (Low, Medium, High) | Categorical | N/A |
| `Radio` | Radio advertising budget | Continuous | $000s |
| `Social Media` | Social Media advertising budget | Continuous | $000s |
| `Influencer` | Size of Influencer hired (Nano, Micro, Macro, Mega) | Categorical | N/A |
| `Sales` | Revenue generated | Continuous | $000s |

---

## Key Findings & Variable Selection

Starting with a full model including all variables, we sequentially simplified it based on statistical significance (p-values) and Adjusted R-squared:
- **Influencer Size**: Not statistically significant (p-values: Mega = 0.471, Micro = 0.385, Nano = 0.811). Excluding it simplifies the model without losing predictive power.
- **Social Media**: Not statistically significant (p-value = 0.837), and its exclusion increases the Adjusted R-squared.
- **Final Model (TV + Radio)**: Explains 90.35% of the variance in Sales (Adjusted R-squared = 0.9035) and contains only highly significant predictors (all p-values < 0.001).

---

## Detailed Statistical Results

### OLS Regression Coefficients (Final Model)
- **Intercept (Baseline)**: 218.5261
  - **p-value**: 0.0000 (highly statistically significant, p < 0.001)
  - **95% Confidence Interval**: [206.228, 230.824]
- **TV_Low**: -154.2971
  - **p-value**: 0.0000 (highly statistically significant, p < 0.001)
  - **95% Confidence Interval**: [-163.979, -144.616]
- **TV_Medium**: -75.3120
  - **p-value**: 0.0000 (highly statistically significant, p < 0.001)
  - **95% Confidence Interval**: [-82.431, -68.193]
- **Radio Spend**: 2.9669
  - **p-value**: 0.0000 (highly statistically significant, p < 0.001)
  - **95% Confidence Interval**: [2.551, 3.383]
- **Model F-statistic**: 1,780.00 (p-value = 0.0000, model is highly significant)

### Residual Assumption Verification
- **Linearity**: LOWESS curve of Residuals vs Fitted values is flat and centered at zero (Linearity met).
- **Normality (Jarque-Bera Test)**:
  - **JB Statistic**: 0.0311
  - **p-value**: 0.9846
  - **Verdict**: Fail to reject null hypothesis (p > 0.05). Residuals follow a normal distribution.
- **Homoscedasticity (Breusch-Pagan Test)**:
  - **LM Statistic**: 0.000059
  - **p-value**: 0.9939
  - **Verdict**: Fail to reject null hypothesis (p > 0.05). Residual variance is constant.
- **Multicollinearity (VIF Check)**:
  - All VIF values are below 5 (Radio: 3.46, Social Media: 1.66, TV_Low: 4.06, TV_Medium: 2.22), confirming multicollinearity is not an issue.

---

## Budget Recommendations

1. **Prioritize TV Spend (High Category)**: Shifting TV budget from Low/Medium to High generates massive incremental returns. Upgrading from Low to High TV budget increases sales by $154,297 on average, holding Radio constant.
2. **Maintain Radio Spend**: Radio spend is a highly significant sales driver ($2.97 in Sales per $1.00 spent), indicating a positive ROI of ~197%.
3. **De-prioritize Social Media & Influencers**: These channels have no statistically significant direct impact on Sales in this dataset. Reallocate budget from these channels to TV and Radio.

---

## Environment Setup

### Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy jupyter
```

### Run the Notebook
```bash
jupyter notebook multiple_regression_analysis.ipynb
```

---

## Outputs

- `distributions.png` : Distribution plots for spend and sales variables.
- `scatter_plots.png` : Scatter plots checking relationship linearity.
- `correlation_heatmap.png` : Heatmap of correlations between continuous spend variables.
- `diagnostic_plots.png` : 2x2 grid checking Linearity, Normality, and Homoscedasticity.
- `roi_comparison.png` : Pearson correlation comparisons.
