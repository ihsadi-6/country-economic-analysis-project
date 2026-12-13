# Does Country Size Predict Wealth? 

Tests whether a country's size (population, land area) predicts its
wealth per person (GDP per capita) as well as development indicators
(life expectancy, internet use, etc) do. The full write up is in the report PDF in this repo.

## How to run

Everything is in one notebook: country_wealth_project.ipynb

* **Codebench / Jupyter / Google Colab:** open country_wealth_project.ipynb and Run All.

**Data access:** the raw World Bank data is included in data/raw/. If that
folder is missing, the first code cell downloads it automatically from the
World Bank API.

The notebook creates the SQLite database data/simple.db when it runs. It is saved with its outputs, so the tables and charts can be read here without running anything.

## Steps in the notebook

1. Load the raw World Bank data
2. Clean it (remove 79 aggregates such as "World", drop missing values)
3. Store it in SQLite: countries, indicators, observations (primary and foreign keys)
4. SQL: latest value per country with a window function, pivoted into a features view; population groups with NTILE
5. Explore: Spearman correlations and charts
6. ML: ridge regression and random forest on size-only, development-only and all features, 5-fold CV ×3, compared with a baseline
7. Feature importance (permutation importance on held-out countries)

## Requirements

Python 3.9+, plus pandas, numpy, scipy, scikit-learn and matplotlib (see requirements.txt).

## Data source

World Bank, World Development Indicators, Indicators API v2 (CC BY 4.0).
