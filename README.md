# SAT Trends & Socioeconomic Influences (2017–2023)

A data science project analyzing how average SAT scores changed across all 50 U.S. states from 2017 to 2023, and testing how much of that variation is explained by SAT participation rate, median household income, poverty rate, and state education revenue.

Originally completed as the final project for **COGS 108: Introduction to Data Science** at UC San Diego (Fall 2025). Mirrored here from the original private course repository with the team's project permissions.

## Research Question

How did average SAT scores change across U.S. states from 2017 to 2023, and to what extent can participation rates and state-level socioeconomic factors statistically explain these trends and interstate differences?

## Key Finding

SAT participation rate was the single strongest predictor of state-level scores — a strong negative correlation (**r = -0.849, R² = 0.721, p < 0.001**) meaning ~72% of the variance in state SAT scores is explained by *who takes the test*, not underlying academic ability. States with mandatory, universal testing report lower average scores than states where mostly college-bound students opt in. After controlling for this confounder, income and poverty still showed meaningful (smaller) relationships with performance; state education revenue showed only a weak relationship, likely due to data limitations (total funding rather than per-student, and missing the most recent year).

## Data

Four public datasets merged into a unified state-year panel (~1,800 raw observations):

| Dataset | Source | Years |
|---|---|---|
| SAT Scores by State | [NCES Digest of Education Statistics](https://nces.ed.gov/programs/digest/) | 2017–2023 |
| Median Household Income by State | [KU School District Data](https://ksdata.ku.edu/) | 2017–2023 |
| Poverty Rate by State | [U.S. Census Bureau](https://www.census.gov/data/tables/time-series/demo/income-poverty/historical-poverty-people.html) | 2017–2023 |
| State Education Revenue | [NCES / IES](https://nces.ed.gov/programs/digest/) | 2017–2022 |

## Methods

- **Data wrangling:** cleaned and standardized state names, years, and formats across four independently-structured sources; handled missing data and outliers (`pandas`, `numpy`)
- **Geospatial visualization:** choropleth maps of score and participation trends by state (`geopandas`)
- **Distribution analysis:** ridge plots of score distributions over time (`joypy`)
- **Statistical analysis:** correlation and partial correlation to isolate participation rate as a confounding variable, linear regression with R² reporting (`scipy.stats`)

## Repository Structure

```
├── 01-DataCheckpoint.ipynb    # Data collection & wrangling
├── 02-EDA.ipynb               # Exploratory analysis
├── 03-FinalProject.ipynb      # Full analysis, results, and writeup
├── data/                      # Local copies of raw/cleaned data
├── modules/                   # Shared helper functions (e.g. get_data.py)
└── results/                   # Output figures and tables
```

The full analysis, methodology, ethics assessment, and discussion live in **`03-FinalProject.ipynb`**.

## Team

Ahmed Issa · Favio Espejo · Yajie Zou · Yuxuan Zhang · Youzhang Li

## Ethics

This project uses only public, aggregate, non-identifiable state-level data. A full ethics checklist (bias, privacy, fairness, and limitations) is included in the final notebook, along with a discussion of the study's limitations (observational data, no causal inference, COVID-era test policy changes).
