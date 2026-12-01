# Sovereign Economic Growth Regime Prediction

## Overview
This project predicts whether a country will achieve **above-median 2-year forward real GDP per capita growth** using macroeconomic, trade, demographic, and energy indicators. 

Instead of using a pre-made Kaggle or Hugging Face dataset, the notebook collects data live from the official **World Bank Open Data API**, processes it into a clean panel dataset (`2009–2023`), and trains machine learning models using a strict time-based train/test split.

## Data Collection & Compliance
* **Original Collection:** Programmatically fetches 14 indicators across ~217 sovereign economies directly from the World Bank REST API and saves the raw dataset locally (`artifacts/raw_worldbank_panel.csv`).
* **Terms of Use:** Uses official public endpoints with polite rate-limiting (`time.sleep(0.25)`), retry logic, and a descriptive `User-Agent` header in compliance with World Bank dataset terms.
* **No Personal Data (Zero PII):** All records are country-level macroeconomic aggregates indexed only by ISO-3 country code and year. No personal or user data is collected.

## Data Sources & Citations
* **Source:** The World Bank Group — World Bank Open Data API (v2)
* **Endpoints:**
  * Country Metadata: `https://api.worldbank.org/v2/country?format=json&per_page=400`
  * Indicator Data: `https://api.worldbank.org/v2/country/all/indicator/{INDICATOR_CODE}?date=2009:2023&format=json&per_page=20000`
* **License:** [Creative Commons Attribution 4.0 (CC BY 4.0)](https://datacatalog.worldbank.org/public-licenses#cc-by)
* **Terms of Use:** [World Bank Terms of Use for Datasets](https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets)

### Indicators Used
* **Growth & Output:** `NY.GDP.PCAP.KD`, `NY.GDP.PCAP.KD.ZG`
* **Investment & Trade:** `NE.GDI.TOTL.ZS`, `NE.EXP.GNFS.ZS`, `NE.IMP.GNFS.ZS`, `BX.KLT.DINV.WD.GD.ZS`
* **Inflation & Labor:** `FP.CPI.TOTL.ZG`, `SL.UEM.TOTL.ZS`
* **Economic Structure:** `NV.IND.TOTL.ZS`, `NV.SRV.TOTL.ZS`
* **Demographics, Digital & Energy:** `SP.URB.TOTL.IN.ZS`, `SP.POP.GROW`, `IT.NET.USER.ZS`, `EG.USE.PCAP.KG.OE`

## Workflow Summary
1. **API Ingestion & Audit:** Downloads raw indicators, merges them by `(iso3, year)`, and logs timestamps, URLs, and SHA-256 hashes to `artifacts/data_provenance_log.json`.
2. **Feature Engineering:** Computes 2-year forward GDP growth targets, trade openness/balance, real investment efficiency, and 1-year lagged momentum features.
3. **Time-Series Validation:** Trains on pre-pandemic years (`2010–2019`) using expanding-window `TimeSeriesSplit` and evaluates on holdout years (`2020–2021`).
4. **Modeling & Tuning:** Benchmarks Logistic Regression, Random Forest, Extra Trees, Gradient Boosting, and MLP, followed by `GridSearchCV` tuning and threshold optimization.
5. **Outputs:** Saves evaluation plots (`artifacts/eda_diagnostics.png`, `artifacts/holdout_evaluation.png`, `artifacts/feature_importance.png`) and exports the final model (`artifacts/sovereign_growth_pipeline.joblib`).

## How to Run
1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `sovereign_macro_ml_end_to_end.ipynb` (**File > Upload notebook**).
3. Click **Runtime > Run all**.