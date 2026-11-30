# econ3916-lab21-arima-prophet
Lab 21 Submission

# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I forecast U.S. log CPI 24 months ahead with ARIMA and Prophet, and compared their accuracy against a naive forecast.

## Methodology
- Pulled monthly U.S. CPI (CPIAUCSL, seasonally adjusted) from FRED with `fredapi`, January 1990 to July 2026 (439 months). I filled the one missing month (October 2025) by time interpolation and took logs.
- Plotted the ACF and PACF of differenced log CPI (approximately monthly inflation) to guess the ARIMA orders before automatic selection.
- Held out the last 24 months as a test period and ran `auto_arima` (pmdarima) on the rest, with `d=1` and no seasonal part, keeping the order with the lowest AIC.
- Checked the ARIMA residuals with the Ljung-Box test at lags 6, 12, 18 and 24, after dropping the first residual, which is not a real forecast error.
- Fitted Prophet on the same training months, with yearly seasonality and the default changepoint prior scale (0.05).
- Scored both 24-month forecasts with MAE and MASE, where the MASE denominator is the one-month naive error on the training months.
- Wrote `expanding_mae()`, which refits ARIMA with the same order before each of the 24 test months, forecasts one month ahead, and averages the absolute errors. I compared it with the naive forecast (last month's value) on the same months.

## Key Findings
- **Model choice:** `auto_arima` chose ARIMA(0,1,2) with an intercept, AIC -3821.21. The intercept of 0.0022 is a drift of about 0.2% a month, so beyond the first month or two the forecast is nearly a straight line.
- **Residuals:** Ljung-Box p-values were 0.5803 at lag 6, 0.0034 at lag 12, 0.0013 at lag 18 and 0.0022 at lag 24. The residuals pass up to lag 6 but not beyond. The residual ACF shows the leftover correlation at lags 11 and 12, an annual pattern the seasonal adjustment did not fully remove. The next step would be to rerun the search with a seasonal part.
- **24-month forecasts:** ARIMA had an MAE of 0.00341 and a MASE of 1.2564. Prophet had an MAE of 0.00530 and a MASE of 1.9529. ARIMA was the more accurate of the two. Both MASE values are above 1, but this compares forecasts up to 24 months ahead with a one-month naive error (0.002713 on the training months), so it does not mean either model loses to a random walk.
- **Same-horizon comparison:** Refitted before every month and forecasting one month ahead, ARIMA had an MAE of 0.00140, against 0.00283 for the naive forecast on the same 24 months. That ratio of 0.495 means ARIMA's errors were about half the naive forecast's once both forecast the same distance ahead.
