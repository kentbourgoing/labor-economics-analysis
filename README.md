# Labor Economics Analysis: Work Hours and Salary Study

A statistical analysis of 69,000+ US workers examining how weekly work hours relate to annual earnings, using regression modeling on 2023 US Census data to provide evidence-based insights for labor policy and work-life balance decisions.

---

## Problem and Goal

- **Problem:** Workers, employers, and policymakers lack quantitative evidence about the economic trade-offs of working additional hours. Existing labor economics research often focuses on narrow subsets or uses outdated data, limiting applicability to current policy discussions around overtime regulations and income inequality.

- **Why It Matters:** Understanding the hours-earnings relationship informs critical decisions at multiple levels—workers evaluating career trade-offs, employers designing compensation structures, and policymakers crafting labor regulations affecting millions of Americans.

- **Goal:** Quantify the statistical relationship between weekly work hours and annual salary using 2023 US Census data. Specifically: (1) Determine if a statistically significant relationship exists, (2) Estimate the magnitude of earnings changes per additional work hour, and (3) Compare multiple regression specifications. Delivered as a 4-person academic project, May-August 2024.

---

## Approach

1. **Data Acquisition:** Downloaded 2023 CPS ASEC microdata (146,133 observations) from US Census Bureau, filtered to employed workers by removing 76,985 zero-wage observations, resulting in 69,148 valid cases.

2. **Exploratory Analysis:** Generated distribution plots revealing right-skewed salary distribution ($1-$1.5M range) and bimodal work hours distribution (30-40 hours peak), identifying need for log transformation.

3. **Model Specification:** Built and compared four regression models—linear, log-linear, log-log, and log-polynomial—evaluating R², RMSE, residual diagnostics, and interpretability.

4. **Robust Inference:** Computed heteroskedasticity-robust standard errors (HC1) to ensure valid hypothesis tests despite non-constant variance in cross-sectional earnings data.

5. **Validation:** Evaluated IID assumptions considering Census sampling methodology and BLP existence despite heavy-tailed distributions.

---

## Results

### Technical Deliverables

- **Cleaned Dataset:** 69,148 employed workers from 146K-row CPS ASEC 2023, filtering zero salaries and selecting HRSWK and WSAL_VAL variables
- **Linear Model:** $2,232 annual salary increase per additional work hour (p<0.01, R²=0.083, RMSE=$81,605)
- **Log-Linear Model:** 5.6% salary increase per additional work hour (coefficient=0.024, p<0.01, R²=0.307)
- **Statistical Report:** 12-page PDF with regression tables, diagnostic plots, assumption validation, and LaTeX-formatted equations

### Key Outcomes

- **Statistical Significance:** Strong evidence (p<0.01) of positive hours-earnings relationship across all specifications
- **Practical Impact:** Effect sizes represent substantial income differences—$2,232/hour or 5.6%/hour translate to meaningful earnings gaps between part-time and full-time work
- **Model Improvement:** Log transformation increased explanatory power from R²=0.083 to R²=0.307 (4x improvement)
- **Policy Insights:** Quantitative evidence supporting labor policy discussions around overtime regulations, work-life balance, and income inequality

---

## Tech/Methods

**Languages & Frameworks:** R, R Markdown (knitr)

**Statistical Libraries:** dplyr, ggplot2, sandwich (robust SEs), lmtest, stargazer (regression tables), gridExtra

**Data Source:** US Census Bureau 2023 CPS ASEC - 146K observations, 800+ variables covering labor force, income, demographics

**Methods:** Linear regression, log-linear regression, log₁₀ transformation, HC1 robust standard errors, residual diagnostics, hypothesis testing

---

## Repo Structure

```
Labor-Economics-Analysis/
├── Data/
│   └── pppub23.csv                        # Raw 2023 CPS ASEC (146K rows, 800+ cols)
│
├── Rmd File/
│   └── Labor Economics Analysis.Rmd       # MAIN ANALYSIS - R Markdown source
│                                           # Data loading, EDA, regression models,
│                                           # diagnostics, results interpretation
│
├── Report/
│   └── Labor Economics Analysis.pdf       # Final compiled report (12 pages)
│
└── README.md                              # Project documentation
```

---

## Prerequisites

**Software:**
- **[R](https://www.r-project.org/)** (version 4.0+)
- **[RStudio](https://posit.co/products/open-source/rstudio/)** (recommended)

**Required R Packages:**
```r
install.packages(c("dplyr", "ggplot2", "sandwich", "lmtest", "stargazer", "gridExtra", "knitr"))
```

**Data:** 2023 CPS ASEC microdata included in `Data/` folder

---

## How to Run

### Reproduce Full Analysis (Recommended)

**Location:** `Rmd File/Labor Economics Analysis.Rmd`

1. **Open in RStudio**
   - Open `Labor Economics Analysis.Rmd`
   - Ensure working directory is project root

2. **Install Packages** (if needed)
   ```r
   install.packages(c("dplyr", "ggplot2", "sandwich", "lmtest", "stargazer", "gridExtra", "knitr"))
   ```

3. **Knit Document**
   - Click "Knit" button (or Ctrl/Cmd + Shift + K)
   - Or run: `rmarkdown::render("Rmd File/Labor Economics Analysis.Rmd")`

**Output:** Generates PDF with complete analysis, tables, plots, and statistical results

**Pipeline:** Data loading → filtering (69K observations) → EDA → regression models → robust SEs → diagnostics → results

### Quick Start

- **View Results:** Open `Report/Labor Economics Analysis.pdf`
- **View Code:** Open `Rmd File/Labor Economics Analysis.Rmd`

---

## Notes: Limitations and Next Steps

### Current Limitations:

- **Single Predictor:** Model omits education, occupation, experience, industry, geography (R²=0.307 means 69% variance unexplained)
- **Cross-Sectional Data:** 2023 snapshot prevents causal inference—can't determine if more hours *cause* higher earnings
- **Heavy Tails:** Salary range ($1-$1.5M) may violate finite variance assumptions; outliers influence coefficients
- **Linear Form:** Assumes constant percentage effect; may miss non-linearities (diminishing returns, overtime thresholds)

### Next Steps:

- **Multivariate Regression:** Add controls (education, occupation, industry) to isolate hours effect and improve R²
- **Interaction Effects:** Test if hours-earnings relationship varies by education or occupation
- **Non-Linear Models:** Explore splines or piecewise regression to capture overtime premium effects at 40+ hours
- **Causal Inference:** Apply instrumental variables or fixed effects using longitudinal CPS data

---

## Credits / Data / Licenses

### Data Sources:

- **[US Census Bureau - 2023 CPS ASEC](https://www.census.gov/data/datasets/2023/demo/cps/cps-asec-2023.html):** Current Population Survey ASEC microdata (146K observations, 800+ variables), public domain

### R Packages:

- dplyr, ggplot2: MIT License
- sandwich, lmtest, stargazer: GPL-2/GPL-3

### Academic Context:

- **Institution:** UC Berkeley School of Information
- **Course:** Statistical Analysis (W203)
- **Timeline:** May 2024 - August 2024

---

## Team Members

| Name               | Email                           | LinkedIn                                               |
|--------------------|---------------------------------|--------------------------------------------------------|
| Kent Bourgoing     | kent1bp@berkeley.edu            | [LinkedIn](https://www.linkedin.com/in/kent-bourgoing/) |
| Sebastian Rosales  | sebastian.rosales@berkeley.edu  | [LinkedIn](https://www.linkedin.com/in/s-rosales/)      |
| Adwith Malpe       | adwith.malpe@berkeley.edu       | [LinkedIn](https://www.linkedin.com/in/adwith-malpe/)   |
| Jonathan Hsiao     | jonathan.hsiao@berkeley.edu     | [LinkedIn](https://www.linkedin.com/in/hsiao-jonathan/) |
