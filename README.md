# BITS F464 Machine Learning Course Project

**Hourly Electricity Demand Forecasting** — a comparative study of statistical, tree-based and recurrent neural-network models on the PJME and PJMW hourly load series (24-hour-ahead forecast).

Author: Arnav Kulkarni

## Contents
- `ML_Project_Final.pdf` — technical project report
- `energy_demand_forecasting_local.ipynb` — full pipeline notebook
- `pjm_data/` — PJME and PJMW hourly demand data
- `outputs/` — result tables, figures and spreadsheets (including `linear_experiment/` and `deep_learning/`)
- `linear_experiment.zip`, `pjm_outputs.zip` — archived copies of experiment outputs

## Models compared
Seasonal-naive benchmark, one-hot linear regression (plus Ridge / Lasso / Elastic Net), LightGBM, XGBoost, LSTM and GRU.

> **Caveat:** results come from a FAST run mode (LSTM/GRU trained for 2 epochs, tree models tuned with 2 random-search trials and capped at 150 trees). The ranking is a preliminary comparison under a restricted compute budget.
