# Does Country Size Predict Wealth? (simple version)

The whole project is in one notebook: **`project.ipynb`**.

It loads World Bank data, cleans it, stores it in a SQLite database, uses SQL to build an
analysis table, explores it with correlations and charts, and trains ML models to test
whether a country's **size** (population, land area) predicts its **wealth** (GDP per capita)
as well as **development** indicators (life expectancy, internet use, ...) do.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook project.ipynb      # then: Run All
```

Or upload the folder to Google Colab / Codebench and run all cells. No internet is needed.

## Files

```
project.ipynb      the whole project, step by step
data/raw/          World Bank API responses (countries.json + one file per indicator)
data/simple.db     SQLite database created by the notebook
requirements.txt   Python packages
```

## Data

World Bank, World Development Indicators, via the Indicators API v2 (CC BY 4.0).
