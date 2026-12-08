

**Source:** Sup3rLoad, U.S. Department of Energy, produced by Evolved Energy Research.

The notebook reads `Energy.csv` and:

1. Filters to **California**, the **Central** scenario, and **electricity** only
2. Keeps the years **2020–2050**
3. Sums demand across all sectors for each year
4. Converts mmBtu to TWh (1 TWh = 3,412,142 mmBtu)

The result is one annual series with 31 observations. Because it comes from a projection model rather than metered usage, the series is very smooth, and it has no missing years and no outliers.

## Train / test split

| Set | Years | Observations |
|---|---|---|
| Training | 2020–2044 | 25 |
| Test | 2045–2050 | 6 |

Models are scored on the test years with **RMSE**, **MAE**, and **MAPE**.

## Files

| File | What it is |
|---|---|
| `Final_Notebook.qmd` | The full analysis: data prep, EDA findings, and models |
| `Energy.csv` | Raw Sup3rLoad data (not included; place it next to the notebook) |
| `figures/` | PNG copies of every chart, written when the notebook renders |

## How to run

1. Put `Final_Notebook.qmd` and `Energy.csv` in the same folder.
2. Install the R packages once:
   ```r
   install.packages(c("fpp3", "readr", "scales", "knitr"))
   ```
3. Render from the terminal:
   ```bash
   quarto render Final_Notebook.qmd
   ```
   or click **Render** in RStudio. This writes `Final_Notebook.html` and the PNGs in `figures/`.

## Notebook structure

1. **Setup** (hidden): reads and filters the data and creates the shared objects
2. **Overview** and a **data check** table (columns used, filters applied, years, train/test counts)
3. **Finding 1: Demand more than doubles.** Total demand from 2020 to 2050, with the test period shaded
4. **Finding 2: Growth peaks, then slows.** Year-over-year change, with training and test years colored separately
5. **Finding 3: A few sectors drive the growth.** Demand by sector and each sector's share of the growth
6. **Exponential smoothing (ETS).** Automatic and manual ETS models, forecasts, and test accuracy

## Shared objects

Every number, chart, and model comes from these objects, created in the setup chunk:

| Object | Contents |
|---|---|
| `elec` | tsibble of annual demand, 2020–2050: `year`, `mmbtu`, `twh` |
| `train` | `elec` filtered to 2020–2044 |
| `test` | `elec` filtered to 2045–2050 |
| `by_sector` | Annual demand by sector in TWh |

New model sections should use `train` to fit and `test` / `elec` to score, so all results stay comparable. For example:

```r
arima_fit <- train |> model(arima = ARIMA(twh))
arima_fc  <- arima_fit |> forecast(h = nrow(test))
accuracy(arima_fc, elec) |> select(.model, RMSE, MAE, MAPE)
```

## Models

| Model | Status | Notes |
|---|---|---|
| ETS, automatic | In notebook | `ETS(twh)`, selected by AICc |
| ETS, manual | In notebook | ETS(A,A,N): additive error and trend, no seasonality |
| ARIMA | To add | The series has a strong trend, so it needs differencing |
| TSLM | To add | Trend on time |

**Main modeling risk:** growth peaks and then slows, so the training years cover the steep part of the curve and the test years cover the flattening. Models that carry the training slope forward in a straight line (linear TSLM, undamped ETS, drift) are likely to over-forecast 2045–2050. Models that can bend, such as differenced ARIMA or damped ETS, should come closer.

## Troubleshooting

| Problem | Fix |
|---|---|
| `could not find function ...` | Install or load the package: `install.packages("fpp3")` |
| `Every year has the same total` | The wrong energy column was picked. Set `value_col` at the top of the setup chunk. |
| Wrong year, state, scenario, fuel, or sector column | Set `year_col`, `state_col`, `scen_col`, `fuel_col`, or `sector_col` by hand at the top of the setup chunk. The data check table shows which columns were used. |
| A filter shows "no match, skipped" | That filter didn't match any values. Check the column's values and adjust the pattern in `apply_f()`. |
| `Energy.csv` not found | Put the CSV in the same folder as the notebook. |
