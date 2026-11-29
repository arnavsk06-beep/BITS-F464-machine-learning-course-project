LINEAR-MODEL EXPERIMENT: Ridge / Lasso / Elastic Net vs one-hot OLS baseline
=====================================================================
Protocol
  * Inputs: identical to the baseline (one-hot hour/dow/month + standardised lags, rolling stats, is_weekend, is_holiday).
  * Preprocessing fitted on train (<= 2015). Hyperparameters chosen on validation (2016) by MAE. Fitted on train only.
  * Test (2017-07 onwards) used for reporting only. Forecast horizon: 24 h.
  * Grids: ridge alpha [0.01, 0.1, 1, 10, 100, 1000]; lasso alpha [0.0001, 0.001, 0.01, 0.1, 1];
           elastic_net alpha [0.001, 0.01, 0.1, 1] x l1_ratio [0.1, 0.25, 0.5, 0.75, 0.9] (full grid).
  * Variants: raw_target (y in MW, like the baseline) and scaled_target (y standardised, same grids, predictions back in MW).
    With y in MW the penalties are tiny relative to the loss, so raw_target is expected to be ~ OLS; scaled_target is where
    regularisation actually bites.

Files
  summary_all.csv                      all models, both regions, both variants (test metrics, selected alpha/l1_ratio, % vs baseline)
  linear_experiment_results.xlsx       same tables, plus every tuning grid and coefficient table, one sheet each
  tuning_<region>_<variant>.csv        every grid point: val + test MAE/RMSE/MAPE, non-zero coefficients, fit time, 'selected' flag
  comparison_<region>_<variant>.csv    seasonal naive, one-hot OLS, best ridge/lasso/elastic_net, LightGBM, XGBoost
  coefficients_<region>_<variant>.csv  coefficients (MW per unit) of OLS and the selected ridge/lasso/elastic_net models
  tuning_*.png                         validation/test MAE vs alpha (ridge, lasso) and alpha x l1_ratio heatmaps (elastic net)
  comparison_*.png                     test MAE and MAPE bars for all models (incl. LSTM / GRU when enabled)
  coefficients_*.png                   coefficient shrinkage on the 20 largest baseline terms
  week_and_hourly_error_*.png          one test week and MAE by target hour for the linear models
  improvement_vs_baseline.png          % change in test MAE vs the one-hot baseline, all regions/variants

Results at a glance
region       variant             model  alpha  l1_ratio  val_MAE      MAE  MAPE_%  n_nonzero_coef  MAE_vs_linear_baseline_%
  PJME    raw_target linear_regression    NaN       NaN 1754.016 1986.561   6.231            59.0                     0.000
  PJME    raw_target             ridge  0.010       NaN 1754.016 1986.561   6.231            59.0                     0.000
  PJME    raw_target             lasso  1.000       NaN 1752.280 1985.858   6.229            50.0                    -0.035
  PJME    raw_target       elastic_net  0.001       0.9 1754.177 1986.783   6.232            59.0                     0.011
  PJME scaled_target linear_regression    NaN       NaN 1754.016 1986.561   6.231            59.0                     0.000
  PJME scaled_target             ridge  0.010       NaN 1754.016 1986.561   6.231            59.0                     0.000
  PJME scaled_target             lasso  0.001       NaN 1749.068 1987.738   6.231            31.0                     0.059
  PJME scaled_target       elastic_net  0.001       0.9 1749.384 1987.471   6.231            30.0                     0.046
  PJMW    raw_target linear_regression    NaN       NaN  304.592  318.943   5.465            59.0                     0.000
  PJMW    raw_target             ridge  0.010       NaN  304.592  318.943   5.465            59.0                     0.000
  PJMW    raw_target             lasso  0.000       NaN  304.592  318.942   5.465            58.0                    -0.000
  PJMW    raw_target       elastic_net  0.001       0.9  304.624  318.947   5.465            59.0                     0.002
  PJMW scaled_target linear_regression    NaN       NaN  304.592  318.943   5.465            59.0                     0.000
  PJMW scaled_target             ridge  0.010       NaN  304.592  318.943   5.465            59.0                     0.000
  PJMW scaled_target             lasso  0.000       NaN  304.643  318.910   5.465            50.0                    -0.010
  PJMW scaled_target       elastic_net  0.001       0.1  304.941  318.984   5.466            51.0                     0.013
