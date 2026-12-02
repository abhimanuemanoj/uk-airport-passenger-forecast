# UK Airport Passenger Forecasting (Luton)

**Question:** How accurately can monthly passenger numbers at London Luton be forecast from published data?

**Data:** UK CAA monthly airport statistics (Table 09, terminal passengers), January 2022 to September 2026, 57 months. Earlier years were excluded to avoid COVID distortion.

**Method:** Cleaned and combined 33 monthly CAA files with Python and pandas. Held back the last 12 months (October 2025 to September 2026) as a test set. Compared a seasonal naive baseline (same month last year) with a Holt-Winters exponential smoothing model (additive trend, multiplicative seasonality).

**Results:** Holt-Winters MAPE 3.6% versus 5.4% for the seasonal naive baseline. The baseline missed year-on-year growth, while Holt-Winters captured both trend and seasonality.

![Forecast vs actual](Output/02_forecast_vs_actual.png)

**Commercial takeaway:** Demand peaks in July and August and is lowest in November and January. Peak months are where pricing and capacity decisions matter most.

**Tools:** Python, pandas, statsmodels, matplotlib, Google Colab

**Next steps:** Test a later start date to reduce the COVID recovery effect, and try SARIMA or adding external drivers.
