# California Electricity Demand Forecasting

**ADS-506 Applied Time Series Analysis, Group 4**
Brian Paulotzky, Guillermo Valencia, Nessa Jafari | 
University of San Diego | Professor Jules Malin

## Overview

California's electricity demand is projected to more than double between 2020 and 2050 as vehicles and buildings switch from gas to electricity. This project forecasts that demand and compares how well different time series models capture it, especially the slowdown in growth after 2040.

**Full analysis:** [California_Electricity_Forecast.md](California_Electricity_Forecast.md)

## Data

- **Source:** Sup3rLoad dataset, Evolved Energy Research for the U.S. Department of Energy
- **Filter:** California, Central scenario, electricity only
- **Series:** annual demand summed across all sectors, converted from mmBtu to TWh (1 TWh = 3,412,142 mmBtu)
- **Size:** 31 yearly observations, 2020–2050, no missing values
- **Split:** train 2020–2044 (25 years), test 2045–2050 (6 years)

`data/energy_ca.csv` is a pre-filtered extract (California, Central scenario) of the full 795 MB `Energy.csv`.

## Models

| Model | Description |
|---|---|
| ARIMA(1,2,0) | Chosen from ACF/PACF and confirmed by automatic search |
| ETS(A,A,N) | Additive error and trend, no seasonality; also chosen by automatic search |
| Drift | Benchmark: extends the average yearly change forward |
| TSLM | Linear trend regression |
| Log-TSLM | Log-linear trend regression (constant percentage growth) |

## Results (test set, 2045–2050)

| Model | RMSE (TWh) | MAE (TWh) | MAPE (%) |
|---|---|---|---|
| ARIMA(1,2,0) | 4.68 | 3.94 | 0.63 |
| ETS(A,A,N) | 16.25 | 13.50 | 2.16 |
| Drift | 26.52 | 22.78 | 3.65 |
| TSLM | 28.34 | 23.32 | 3.73 |
| Log-TSLM | 92.41 | 85.42 | 13.72 |

**Key findings**

- Demand rises from 268 TWh in 2020 to 632 TWh in 2050 along an S-shaped path. Growth peaks around 2035 and then slows, driven mainly by transportation electrification.
- ARIMA was the only model that bent with the slowdown, and its residuals passed the Ljung-Box test (p = 0.71).
- ETS, drift, and both TSLM models extended a fixed trend and overshot. Both regression models lost to the drift benchmark even though they fit the training data well.
- The data are scenario projections, not metered demand, so results reflect how well each method follows a smooth projected path.

## How to Run

1. Clone the repo and open it in RStudio or Posit Cloud.
2. Install packages:
   ```r
   install.packages(c("tidyverse", "fpp3", "urca"))
   ```
3. Open `California_Electricity_Forecast.qmd` and click **Render**.

## Repository

| File | Description |
|---|---|
| `California_Electricity_Forecast.qmd` | Full analysis code: data prep, EDA, models, comparison |
| `California_Electricity_Forecast.md` | Rendered version with all charts, viewable on GitHub |
| `California_Electricity_Forecast_files/` | Chart images used by the rendered file |
| `data/energy_ca.csv` | Filtered input data |
