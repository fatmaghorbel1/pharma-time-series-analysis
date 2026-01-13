# Time Series Analysis of U.S. Pharmaceutical Production

## Author
**Fatma Ghorbel**

## Project Overview
This project presents a comprehensive time series analysis of U.S. pharmaceutical production data.  
The original series (`pharma_ts`) is log-transformed (`log_pharma_ts`) to stabilize variance and improve model performance.

The analysis follows three required phases:
1. Statistical and graphical analysis
2. Time series adjustment and model selection
3. Residual diagnostics and ARIMA modeling

## Objectives

### Phase 1 – Exploratory Analysis
- Analyze trend and seasonality using descriptive statistics
- Apply STL decomposition
- Examine ACF and PACF plots
- Use statistical tests such as the Box-Ljung test to assess autocorrelation

### Phase 2 – Time Series Adjustment
- Apply differencing and/or regression with seasonal components
- Justify the chosen adjustment method
- Select the best model using information criteria (AIC)

### Phase 3 – Modeling and Validation
- Fit an ARIMA model using `auto.arima`
- Validate residuals using Box-Ljung test
- Evaluate model performance using RMSE and AIC

## Methodology
- Dataset spans **January 1992 to December 2017** (312 observations)
- Analysis conducted in **R**
- Techniques used:
  - STL decomposition
  - Seasonal regression models
  - ARIMA modeling
- Forecasts for **2018** are generated and exponentiated to return to the original production index scale

## Results
- The final model adequately captures trend and seasonality
- Residual diagnostics confirm randomness
- Forecasts provide meaningful insights into future pharmaceutical production

## Tools & Libraries
- R
- forecast
- tseries
- ggplot2

## Notes
This project was developed in accordance with academic requirements for time series analysis and emphasizes statistical justification at each modeling step.
