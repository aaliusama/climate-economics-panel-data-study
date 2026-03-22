# Climate Economics: Panel Data Study
## Economic Activity and CO₂ Emissions Nexus

A comprehensive panel data analysis investigating the causal relationship between GDP per capita and CO₂ emissions per capita across 187 countries from 1992 to 2024.

---

## Research Question

**To what extent does economic activity (GDP per capita) cause CO₂ emissions per capita?**

This study employs panel econometric methods to separate the causal effect of economic growth on carbon emissions from confounding country-level characteristics. The analysis reveals substantial omitted variable bias in cross-sectional estimates and provides robust within-country elasticity estimates using fixed effects models.

---

## Dataset

Data sourced from the World Bank's World Development Indicators (WDI):

| Variable | Indicator Code | Unit | Coverage |
|----------|---|---|---|
| CO₂ Emissions per Capita | EN.GHG.ALL.PC.CE.AR5 | Tonnes CO₂e per person | 187 countries, 1992–2024 |
| GDP per Capita | NY.GDP.PCAP.PP.KD | PPP, constant 2021 USD | 187 countries, 1992–2024 |
| Urban Population Share | SP.URB.TOTL.IN.ZS | Percent of total population | 187 countries, 1992–2024 |

**Sample:** 187 countries with at least 20 years of joint data coverage.
**Total Observations:** 6,142 country-year pairs.

---

## Methodology

### Functional Form
A log-log specification throughout:
$$\ln(\text{Emissions}_{it}) = f(\ln(\text{GDP}_{it}), \text{controls})$$

Coefficients are interpreted as elasticities: a 1% increase in GDP per capita is associated with a β% change in emissions per capita.

### Models Estimated

1. **Cross-Section OLS (2005)**: Between-country comparison at a fixed point in time
2. **Cross-Section OLS (2024)**: Assesses temporal stability of the relationship
3. **First Difference, No Lags**: Removes time-invariant confounders via differencing
4. **First Difference, 2-Year Lags**: Tests for dynamic effects and delayed responses
5. **First Difference, 6-Year Lags**: Extends lag structure to capture longer-term adjustment
6. **Two-Way Fixed Effects**: Country + time fixed effects; our preferred specification

**Confounder Analysis:** Urbanization (urban population share) is added to Models 1, 4, and 6 to assess sensitivity to an important time-varying control variable.

**Diagnostics:** Hausman test (FE vs. RE), subsample analysis by income quartile, variance decomposition, residual diagnostics.

---

## Key Findings

### Primary Result
**GDP-Emissions Elasticity: 0.47** (95% CI: [0.364, 0.567])

From the two-way fixed effects model: When a country's own GDP per capita increases by 1%, its emissions per capita increase by 0.47% (controlling for all time-invariant country characteristics and common global trends). The elasticity below 1.0 indicates **partial decoupling** between economic growth and carbon emissions.

### Omitted Variable Bias
- **Cross-sectional estimate:** β = 0.65–0.74
- **Panel estimate (FE):** β = 0.47
- **Gap reveals:** ~25–37% upward bias in naive cross-sectional comparisons

The gap demonstrates that time-invariant country characteristics (geography, institutions, energy infrastructure) substantially confound the cross-sectional relationship.

### Dynamic Structure
- **Immediate effect:** 0.39
- **3-year cumulative:** 0.38
- **7-year cumulative:** 0.41

GDP growth's effect on emissions is **predominantly contemporaneous**; only modest additional effects materialize over subsequent years.

### Heterogeneity Across Income Levels
Lower-middle income countries (0.53 elasticity) show the strongest GDP-emissions link, consistent with emissions-intensive industrialization. Low-income countries (0.29) exhibit lower elasticity due to less carbon-intensive growth patterns.

### Confounder Analysis
Urbanization matters most in cross-sectional and fixed effects specifications but has minimal impact on first-difference estimates. This reinforces the robustness of panel methods to slowly-moving confounders.

---

## Project Structure

```
climate-economics-panel-data-study/
├── README.md                          # This file
├── Analysis.ipynb                     # Full Jupyter notebook with all analysis, figures, and interpretations
├── Report.pdf                         # Formatted report (same analysis, professional PDF format)
│
├── data/
│   ├── EmissionsPerCapital.csv        # Raw WDI data: CO₂ emissions per capita
│   ├── GdpPerCapita.csv               # Raw WDI data: GDP per capita (PPP, const 2021 USD)
│   ├── UrbanPopulation.csv            # Raw WDI data: Urban population share
│   ├── panel_data_clean.csv           # Processed dataset: merged, cleaned, with all transformations
│   └── coverage_analysis.csv          # Country-level coverage and sample selection decisions
│
└── figures/
    ├── fig01_coverage_by_year.png     # Data coverage: countries per year
    ├── fig02_distributions.png        # Variable distributions (raw vs. log-transformed)
    ├── fig03_scatter_cross_section.png # Cross-sectional scatter: 2005, 2023, pooled
    ├── fig04_time_series_selected.png  # Time series for representative countries
    ├── fig05_global_averages.png       # Global mean and median evolution
    ├── fig06_between_vs_within.png     # Between vs. within-country variation visualization
    ├── fig07_first_difference_scatter.png # First-differenced changes
    ├── fig08_impulse_response.png      # Lag structure and cumulative effects
    └── fig09_subsample_income.png      # Income-group heterogeneity
```

---

## How to Use This Repository

### For Quick Understanding
1. Read the **Report.pdf** for a self-contained summary
2. Browse the figures in the `figures/` folder

### For Detailed Analysis
1. Open **Analysis.ipynb** in Jupyter (requires pandas, statsmodels, linearmodels, matplotlib)
2. Each cell is self-contained with markdown explanations and code
3. All figures are generated inline

### For Replication or Extension
1. Start with **data/panel_data_clean.csv** for pre-processed data
2. Raw sources are in **data/Emissions\*.csv**, **data/Gdp\*.csv**, **data/Urban\*.csv**
3. The notebook documents all transformations (logs, first differences, lags)
4. Modify the Jupyter notebook to test alternative specifications or additional countries

---

## Technical Details

### Variables in panel_data_clean.csv

- `country`: Country name
- `country_code`: ISO 3-letter country code
- `year`: Calendar year (1992–2024)
- `emissions_pc`: CO₂ emissions per capita (t CO₂e)
- `gdp_pc`: GDP per capita (PPP, const 2021 USD)
- `urban_pct`: Urban population as % of total
- `ln_emissions_pc`: Natural log of emissions per capita
- `ln_gdp_pc`: Natural log of GDP per capita
- `ln_urban`: Natural log of urban percentage
- `d_ln_emissions`: First difference of log emissions (within country)
- `d_ln_gdp`: First difference of log GDP (within country)
- `d_ln_gdp_L1` through `d_ln_gdp_L6`: Lagged first differences (up to 6 years)
- `d_ln_urban`: First difference of log urbanization
- `time_trend`: Year minus 1992

### Statistical Methods

- **Cross-sectional:** OLS with HC1 robust standard errors
- **First difference:** OLS with clustered standard errors (at country level)
- **Fixed effects:** Linear panel regression (linearmodels) with two-way effects and clustered standard errors
- **Hausman test:** Specification test for FE vs. Random Effects

---

## Data Quality and Coverage

- **Sample selection:** Countries with ≥20 years of joint data on emissions and GDP
- **Dropped countries:** 30 entities (mostly small islands and territories with sparse reporting)
- **Missing values:** Rows with missing emissions or GDP are excluded; urbanization was merged with left join
- **Time range:** 1992–2024, with coverage declining slightly in 2023–2024 as countries complete reporting

---



## License

This repository is provided as-is for research and educational purposes. Data sources (World Bank WDI) are subject to their respective licenses.

---

## Contact & Questions

For questions about the analysis, methodology, or data: aaliusama@gmail.com

---

**Last Updated:** March 2026
