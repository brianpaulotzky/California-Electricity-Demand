# California Electricity Demand Forecasting
Brian Paulotzky, Guillermo Valencia, Nessa Jafari

## Setup

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.4     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(fpp3)
```

    ── Attaching packages ──────────────────────────────────────────── fpp3 1.0.3 ──
    ✔ tsibble     1.2.0     ✔ feasts      0.5.0
    ✔ tsibbledata 0.4.1     ✔ fable       0.5.0
    ✔ ggtime      1.2.0     
    ── Conflicts ───────────────────────────────────────────────── fpp3_conflicts ──
    ✖ lubridate::date()    masks base::date()
    ✖ dplyr::filter()      masks stats::filter()
    ✖ tsibble::intersect() masks base::intersect()
    ✖ tsibble::interval()  masks lubridate::interval()
    ✖ dplyr::lag()         masks stats::lag()
    ✖ tsibble::setdiff()   masks base::setdiff()
    ✖ tsibble::union()     masks base::union()

``` r
library(urca)
```

## Data Preparation

``` r
# Load data and take a peek
energy_ca <- read_csv('data/energy_ca.csv')
```

    Rows: 66185 Columns: 10
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (8): SCENARIO, demand_technology, final_energy, other_index_1, sector, s...
    dbl (2): year, VALUE

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
  glimpse(energy_ca)
```

    Rows: 66,185
    Columns: 10
    $ SCENARIO          <chr> "Central", "Central", "Central", "Central", "Central…
    $ demand_technology <chr> "4ft LFL: LED Integrated Luminaire", "4ft LFL: LED I…
    $ final_energy      <chr> "electricity", "electricity", "electricity", "electr…
    $ other_index_1     <chr> "assembly", "assembly", "assembly", "assembly", "ass…
    $ sector            <chr> "commercial", "commercial", "commercial", "commercia…
    $ state             <chr> "california", "california", "california", "californi…
    $ subsector         <chr> "commercial lighting", "commercial lighting", "comme…
    $ unit              <chr> "mmBtu", "mmBtu", "mmBtu", "mmBtu", "mmBtu", "mmBtu"…
    $ year              <dbl> 2020, 2021, 2022, 2023, 2024, 2025, 2026, 2027, 2028…
    $ VALUE             <dbl> 7895.269, 7147.600, 12902.773, 19981.619, 27301.255,…

Each row is one slice of California’s energy use. One technology, in one
sector, using one fuel, for one year. VALUE is energy use in mmBtu.

``` r
# What is actually inside these columns
energy_ca |> count(SCENARIO)
```

    # A tibble: 1 × 2
      SCENARIO     n
      <chr>    <int>
    1 Central  66185

``` r
energy_ca |> count(final_energy, sort = TRUE)
```

    # A tibble: 28 × 2
       final_energy          n
       <chr>             <int>
     1 electricity       39401
     2 pipeline gas      10540
     3 diesel fuel        6944
     4 lpg fuel           2573
     5 steam               899
     6 gasoline fuel       868
     7 liquid hydrogen     806
     8 residual fuel oil   527
     9 on-site hydrogen    496
    10 non-energy co2      465
    # ℹ 18 more rows

``` r
energy_ca |> count(sector)
```

    # A tibble: 4 × 2
      sector             n
      <chr>          <int>
    1 commercial     39215
    2 productive     13082
    3 residential    10881
    4 transportation  3007

``` r
energy_ca |> distinct(year) |> nrow()
```

    [1] 31

``` r
sum(is.na(energy_ca$VALUE))
```

    [1] 0

The data covers a single scenario (Central), 28 fuel types, and 4
sectors (commercial, productive, residential, transportation), across
all 31 years from 2020 to 2050. There are no missing values in VALUE.

``` r
# Now lets build
# Filter energy to electricity, group by year(31), and convert mmBtu -> twh
elec <- energy_ca |>
  filter(final_energy == 'electricity') |>
  group_by(year) |>
  summarise(demand_twh = sum(VALUE) / 3412142) |>
  as_tsibble(index = year)

elec
```

    # A tsibble: 31 x 2 [1Y]
        year demand_twh
       <dbl>      <dbl>
     1  2020       268.
     2  2021       271.
     3  2022       276.
     4  2023       281.
     5  2024       287.
     6  2025       295.
     7  2026       304.
     8  2027       315.
     9  2028       327.
    10  2029       341.
    # ℹ 21 more rows

We kept electricity only, added up every sector and technology into one
total per year, and converted from mmBtu to terawatt-hours (1 TWh =
3,412,142 mmBtu). The result is a single yearly series of 31
observations, from 268 TWh in 2020 to 632 TWh in 2050.

## Exploratory Data Analysis

``` r
# Plot!
elec |>
  autoplot(demand_twh) +
  labs(title = 'California Electricity Demand, 2020 - 2050',
       subtitle = 'Central Scenario, all sectors',
       x = "Year", y = 'Demand (TWh)')
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-5-1.png)

Demand more than doubles over the period, rising from 268 TWh to 632
TWh. The curve is S-shaped. Growth starts slowly, accelerates through
the 2030s, and levels off in the 2040s.

``` r
# Run an STL decomposition to split demand into trend + remainder
elec |>
  model(STL(demand_twh)) |>
  components() |>
  autoplot() +
  labs(title = 'STL Decomposition: California Electricity Demand')
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-6-1.png)

The STL decomposition confirms that trend explains nearly all of the
series. There’s no seasonal component, since the data is yearly, and the
remainder never exceeds about 3 TWh, under 1% of demand.

``` r
# Time to dive deeper into the year-over-Year difference in growth
elec |>
  mutate(growth = difference(demand_twh)) |>
  autoplot(growth) +
  labs(title = 'Year-over-Year Change in Electricity Demand',
       x = 'Year', y = 'Change from prior year (TWh)')
```

    Warning: Removed 1 row containing missing values or values outside the scale range
    (`geom_line()`).

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-7-1.png)

Looking at the yearly change shows the S-curve more clearly. Growth
climbs from about 3 TWh in 2021 to a peak of about 21 TWh around 2035,
then falls back to about 5 TWh by 2050. Demand never declines. It keeps
rising, just more slowly after 2035. This slowdown is the key pattern a
good forecast needs to capture, since a model that assumes steady growth
will overshoot the later years.

``` r
# What does electricity demand in California look like by sector?t
energy_ca |>
  filter(final_energy == 'electricity') |>
  group_by(year, sector) |>
  summarise(demand_twh = sum(VALUE) / 3412142, .groups = 'drop') |>
  ggplot(aes(year, demand_twh, fill = sector)) +
  geom_area() +
  labs(title = 'California Electricity Demand by Sector', 
      x = 'year', y= 'Demand (TWh)', fill = 'sector')
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-8-1.png)

Breaking demand down by sector shows where the growth comes from.
Transportation rises from nearly zero in 2020 to roughly 225 TWh by
2050, about a third of total demand, as vehicles shift from gasoline to
electricity. The commercial, residential, and productive sectors also
grow, but much more gradually.

``` r
# What does the Year-over-Year change by sector look like?
energy_ca |>
  filter(final_energy == 'electricity') |>
  group_by(year, sector) |>
  summarise(demand_twh = sum(VALUE) / 3412142, .groups = 'drop') |>
  as_tsibble(index = year, key = sector) |>
  group_by_key() |>
  mutate(growth = difference(demand_twh)) |>
  ungroup() |>
  autoplot(growth) +
  labs(title = 'Year-over-Year Change in Electricity Demand by Sector',
       x = 'Year', y = 'Change from prior year (TWh)', colour = 'Sector')
```

    Warning: Removed 4 rows containing missing values or values outside the scale range
    (`geom_line()`).

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-9-1.png)

The yearly change by sector shows the overall growth peak comes almost
entirely from transportation. Its growth climbs to about 13 TWh per year
around 2035, then falls to about 2 TWh by 2050 as electric vehicle
adoption matures. The other sectors grow at a steady 0.5–3.5 TWh per
year throughout. This explains the overall slowdown. Once the shift to
electric vehicles levels off, total demand growth slows with it.

``` r
train <- elec |> filter(year <= 2044)

train |>
  features(demand_twh, unitroot_ndiffs)
```

    # A tibble: 1 × 1
      ndiffs
       <int>
    1      2

A KPSS-based unit root test on the training data (2020–2044) indicates
two rounds of differencing are needed to make the series stationary.
This supports using d = 2 in the ARIMA model.

No log or Box-Cox transformation was applied, since the variation in the
series doesn’t grow with its level and there’s no seasonality to
stabilize.

## Modeling

All models are trained on 2020–2044 and tested on 2045–2050, so every
model is scored on the same six years it never saw.

``` r
# ACF and PACF of the twice-differenced training data, to choose p and q
train |>
  gg_tsdisplay(difference(difference(demand_twh)), plot_type = 'partial') +
  labs(title = 'Training data after two rounds of differencing')
```

    Warning: Removed 2 rows containing missing values or values outside the scale range
    (`geom_line()`).

    Warning: Removed 2 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-11-1.png)

After two rounds of differencing, the PACF shows a single significant
spike at lag 1 and then cuts off, while the ACF decays gradually. This
pattern points to an AR(1) model, so we selected ARIMA(1,2,0) as our
manual specification.

``` r
# Fit Manual ARIMA(1,2,0) and let auto ARIMA search for a comparison
fit_arima <- train |>
  model(
    arima_manual = ARIMA(demand_twh ~ pdq(1, 2, 0) + PDQ(0, 0, 0)),
    arima_auto = ARIMA(demand_twh)
  )

fit_arima
```

    # A mable: 1 x 2
        arima_manual     arima_auto
             <model>        <model>
    1 <ARIMA(1,2,0)> <ARIMA(1,2,0)>

``` r
fit_arima |> select(arima_manual) |> report()
```

    Series: demand_twh 
    Model: ARIMA(1,2,0) 

    Coefficients:
             ar1
          0.8406
    s.e.  0.1049

    sigma^2 estimated as 0.5258:  log likelihood=-25.21
    AIC=54.41   AICc=55.01   BIC=56.68

``` r
# Forecast the 6 test years (2045-2050) and score against actual demand
fc_arima <- fit_arima |> forecast(h = 6)

fc_arima |>
  accuracy(elec) |>
  select(.model, RMSE, MAE, MAPE) |>
  knitr::kable(digits = 2)
```

| .model       | RMSE |  MAE | MAPE |
|:-------------|-----:|-----:|-----:|
| arima_auto   | 4.68 | 3.94 | 0.63 |
| arima_manual | 4.68 | 3.94 | 0.63 |

On the 2045–2050 test set, ARIMA(1,2,0) achieved an RMSE of 4.68 TWh, an
MAE of 3.94 TWh, and a MAPE of 0.63%. On average, its forecasts missed
actual demand by about 4 TWh per year, less than 1% of total demand. The
manual and automatic models produced identical scores because the
automatic search selected the same ARIMA(1,2,0) specification.

``` r
# Plot the ARIMA forecast against actual demand
fc_arima |>
  filter(.model == 'arima_manual') |>
  autoplot(elec, level = c(80, 95)) +
  geom_vline(xintercept = 2044, linetype = 'dashed') +
  labs(title = 'California Electricity Demand Forecast',
       subtitle = 'ARIMA(1,2,0) | Training: 2020–2044',
       x = 'Year', y = 'Electricity Demand (TWh)') +
  theme_minimal()
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-14-1.png)

On the 2045–2050 test set, ARIMA(1,2,0) had an RMSE of 4.68 TWh, an MAE
of 3.94 TWh, and a MAPE of 0.63%, meaning it missed actual demand by
less than 1% on average. The forecast runs slightly high but stays
within the 80% prediction interval every year and bends with the
slowdown in growth instead of extending a straight line.

``` r
# Residual check: leftovers should look like random noise
fit_arima |>
  select(arima_manual) |>
  gg_tsresiduals()
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-15-1.png)

``` r
augment(fit_arima) |>
  filter(.model == 'arima_manual') |>
  features(.innov, ljung_box, lag = 5, dof = 1)
```

    # A tibble: 1 × 3
      .model       lb_stat lb_pvalue
      <chr>          <dbl>     <dbl>
    1 arima_manual    2.13     0.712

The residuals behave like random noise, which is what a well-fitted
model should leave behind. They fluctuate around zero with no visible
pattern over time, all ACF bars stay within the significance bounds, and
the histogram is centered near zero. The Ljung-Box test supports this (Q
= 2.13, p = 0.71), indicating that the model captured the underlying
structure of the data and that its prediction intervals are reliable.

``` r
# Hold out 2045-2050 as the test set
test <- elec |>
  filter(year >= 2045)

# Fit a linear trend and a log-linear trend
fit_tslm <- train |>
  model(
    TSLM = TSLM(demand_twh ~ trend()),
    Log_TSLM = TSLM(log(demand_twh) ~ trend())
  )

fit_tslm
```

    # A mable: 1 x 2
         TSLM Log_TSLM
      <model>  <model>
    1  <TSLM>   <TSLM>

``` r
fit_tslm |>
  select(TSLM) |>
  report()
```

    Series: demand_twh 
    Model: TSLM 

    Residuals:
        Min      1Q  Median      3Q     Max 
    -22.656 -14.749   2.089  11.178  40.433 

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
    (Intercept) 212.5176     7.0987   29.94   <2e-16 ***
    trend()      15.0713     0.4775   31.56   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 17.22 on 23 degrees of freedom
    Multiple R-squared: 0.9774, Adjusted R-squared: 0.9765
    F-statistic: 996.2 on 1 and 23 DF, p-value: < 2.22e-16

``` r
fit_tslm |>
  select(Log_TSLM) |>
  report()
```

    Series: demand_twh 
    Model: TSLM 
    Transformation: log(demand_twh) 

    Residuals:
          Min        1Q    Median        3Q       Max 
    -0.037864 -0.025860 -0.001231  0.022793  0.063098 

    Coefficients:
                 Estimate Std. Error t value Pr(>|t|)    
    (Intercept) 5.4906451  0.0119475  459.56   <2e-16 ***
    trend()     0.0373264  0.0008037   46.44   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 0.02898 on 23 degrees of freedom
    Multiple R-squared: 0.9894, Adjusted R-squared: 0.989
    F-statistic:  2157 on 1 and 23 DF, p-value: < 2.22e-16

We fit two regression models on the training years. TSLM assumes demand
grows by the same number of TWh each year, while Log-TSLM assumes it
grows by the same percentage each year. Both draw a straight line
through time, so neither can bend with the slowdown we saw in the EDA.

``` r
# Coefficients and fit statistics for both models
fit_tslm |>
  tidy()
```

    # A tibble: 4 × 6
      .model   term        estimate std.error statistic  p.value
      <chr>    <chr>          <dbl>     <dbl>     <dbl>    <dbl>
    1 TSLM     (Intercept) 213.      7.10          29.9 6.34e-20
    2 TSLM     trend()      15.1     0.478         31.6 1.93e-20
    3 Log_TSLM (Intercept)   5.49    0.0119       460.  4.38e-47
    4 Log_TSLM trend()       0.0373  0.000804      46.4 3.06e-24

``` r
fit_tslm |>
  glance() |>
  select(.model, r_squared, adj_r_squared, AIC, AICc, BIC)
```

    # A tibble: 2 × 6
      .model   r_squared adj_r_squared   AIC  AICc   BIC
      <chr>        <dbl>         <dbl> <dbl> <dbl> <dbl>
    1 TSLM         0.977         0.976  146.  147.  150.
    2 Log_TSLM     0.989         0.989 -173. -172. -169.

Both models fit the training data closely on paper, with high R² values.
The AICc values can’t be compared between the two, though, since
Log-TSLM is fit on the log scale. Test accuracy is the fair way to
compare them.

``` r
# Forecast the test years and plot against actual demand
fc_tslm <- fit_tslm |>
  forecast(new_data = test)

fc_tslm |>
  autoplot(elec, level = c(80, 95)) +
  geom_vline(xintercept = 2044, linetype = "dashed") +
  labs(
    title = "California Electricity Demand Forecast",
    subtitle = "TSLM vs. Log-TSLM | Training: 2020–2044",
    x = "Year",
    y = "Electricity Demand (TWh)",
    colour = "Model",
    fill = "Model"
  ) +
  theme_minimal()
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-18-1.png)

Both forecasts keep climbing in a straight line while actual demand
flattens. TSLM finishes around 680 TWh in 2050 against an actual 632,
and actual demand drops below even its 95% interval in the last few
years. Log-TSLM does worse. Because percentage growth compounds, it
reaches about 770 TWh, and actual demand sits below its entire interval
from the very first test year. Neither model can capture the slowdown in
growth, which is exactly what ARIMA handles.

``` r
# Training accuracy
fit_tslm |>
  accuracy() |>
  select(.model, RMSE, MAE, MAPE, MASE)
```

    # A tibble: 2 × 5
      .model    RMSE   MAE  MAPE  MASE
      <chr>    <dbl> <dbl> <dbl> <dbl>
    1 TSLM      16.5 13.9   3.97 1.02 
    2 Log_TSLM  10.8  9.41  2.40 0.693

``` r
# Test accuracy (2045-2050)
fc_tslm |>
  accuracy(elec) |>
  select(.model, RMSE, MAE, MAPE)
```

    # A tibble: 2 × 4
      .model    RMSE   MAE  MAPE
      <chr>    <dbl> <dbl> <dbl>
    1 Log_TSLM  92.4  85.4 13.7 
    2 TSLM      28.3  23.3  3.73

On the training years, Log-TSLM fit better than TSLM (RMSE 10.8 vs 16.5
TWh). On the 2045–2050 test set, that flipped. TSLM had an RMSE of 28.3
TWh and Log-TSLM 92.4 TWh, both far worse than ARIMA’s 4.68. Log-TSLM’s
percentage growth matched the steep rise of the 2030s but kept
compounding after demand slowed. A model that fits the past well can
still forecast poorly when the pattern changes.

``` r
# Fit auto ETS (chosen by AICc) and manual ETS(A,A,N)
fit_ets <- train |>
  model(
    ETS_auto   = ETS(demand_twh),
    ETS_manual = ETS(demand_twh ~ error("A") + trend("A") + season("N"))
  )

fit_ets
```

    # A mable: 1 x 2
          ETS_auto   ETS_manual
           <model>      <model>
    1 <ETS(A,A,N)> <ETS(A,A,N)>

``` r
fit_ets |>
  select(ETS_auto) |>
  report()
```

    Series: demand_twh 
    Model: ETS(A,A,N) 
      Smoothing parameters:
        alpha = 0.9998998 
        beta  = 0.9998998 

      Initial states:
        l[0]     b[0]
     264.555 2.923256

      sigma^2:  1.8715

         AIC     AICc      BIC 
    101.7818 104.9397 107.8762 

The automatic ETS search landed on ETS(A,A,N), the same model we picked
by hand, so both agree on an additive trend with no seasonality. Both
smoothing parameters sit right at 1, which means the model basically
just looks at the most recent year. It takes the latest level and the
latest yearly change and runs them forward in a straight line, with no
way to slow down as growth eases.

``` r
# Forecast the test years and score against actual demand
fc_ets <- fit_ets |>
  forecast(h = 6)

fc_ets |>
  accuracy(elec) |>
  select(.model, RMSE, MAE, MAPE)
```

    # A tibble: 2 × 4
      .model      RMSE   MAE  MAPE
      <chr>      <dbl> <dbl> <dbl>
    1 ETS_auto    16.3  13.5  2.16
    2 ETS_manual  16.3  13.5  2.16

Both ETS models scored the same on the 2045–2050 test set, since they’re
the same model: an RMSE of 16.25 TWh, an MAE of 13.50 TWh, and a MAPE of
2.16%. That beats both regression models but is still about three and a
half times worse than ARIMA’s 4.68. Because ETS keeps pushing the last
yearly change forward, it overshoots once demand starts to level off.

``` r
# Plot the ETS(A,A,N) forecast against actual demand
fc_ets |>
  filter(.model == "ETS_manual") |>
  autoplot(elec, level = c(80, 95)) +
  geom_vline(xintercept = 2044, linetype = "dashed") +
  labs(
    title = "California Electricity Demand Forecast",
    subtitle = "ETS(A,A,N) | Training: 2020–2044",
    x = "Year",
    y = "Electricity Demand (TWh)"
  ) +
  theme_minimal()
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-22-1.png)

The ETS forecast keeps climbing in a straight line while actual demand
starts to flatten, finishing around 660 TWh in 2050 against an actual
632. By the last few years, actual demand is sitting at the very bottom
of the 95% interval, so the model was pretty confident in a trend that
didn’t hold up.

``` r
# Drift benchmark: extends the average yearly change forward
fit_drift <- train |>
  model(Drift = RW(demand_twh ~ drift()))

fc_drift <- fit_drift |>
  forecast(h = 6)

fc_drift |>
  accuracy(elec) |>
  select(.model, RMSE, MAE, MAPE)
```

    # A tibble: 1 × 4
      .model  RMSE   MAE  MAPE
      <chr>  <dbl> <dbl> <dbl>
    1 Drift   26.5  22.8  3.65

The drift benchmark just takes the average yearly change from the
training years and keeps adding it. On the test set it had an RMSE of
26.52 TWh, an MAE of 22.78 TWh, and a MAPE of 3.65%. That’s the bar
every real model has to clear. ARIMA and ETS beat it easily, but both
regression models did worse than this simple rule, which shows how badly
a fixed trend handles the slowdown.

``` r
# Test accuracy for every model, ranked by RMSE
bind_rows(
  accuracy(fc_arima, elec),
  accuracy(fc_tslm, elec),
  accuracy(fc_ets, elec),
  accuracy(fc_drift, elec)
) |>
  filter(!.model %in% c('arima_auto', 'ETS_auto')) |>
  select(.model, RMSE, MAE, MAPE) |>
  arrange(RMSE) |>
  knitr::kable(digits = 2)
```

| .model       |  RMSE |   MAE |  MAPE |
|:-------------|------:|------:|------:|
| arima_manual |  4.68 |  3.94 |  0.63 |
| ETS_manual   | 16.25 | 13.50 |  2.16 |
| Drift        | 26.52 | 22.78 |  3.65 |
| TSLM         | 28.34 | 23.32 |  3.73 |
| Log_TSLM     | 92.41 | 85.42 | 13.72 |

``` r
# All forecasts against actual demand, 2035-2050
fc_all <- bind_rows(
  as_tibble(fc_arima),
  as_tibble(fc_tslm),
  as_tibble(fc_ets),
  as_tibble(fc_drift)
) |>
  filter(!.model %in% c('arima_auto', 'ETS_auto')) |>
  select(year, .model, .mean)

ggplot() +
  geom_line(data = elec |> filter(year >= 2035),
            aes(year, demand_twh), colour = 'black', linewidth = 1) +
  geom_line(data = fc_all, aes(year, .mean, colour = .model)) +
  geom_vline(xintercept = 2044, linetype = 'dashed') +
  labs(title = 'Test Forecasts vs. Actual Demand',
       subtitle = 'Black = actual | Training: 2020–2044',
       x = 'Year', y = 'Electricity Demand (TWh)', colour = 'Model') +
  theme_minimal()
```

![](California_Electricity_Forecast_files/figure-commonmark/unnamed-chunk-25-1.png)

Every model starts close to actual demand in 2045, but they spread apart
fast. ARIMA stays closest, bending with the curve and finishing just
above 632 TWh. ETS, drift, and TSLM keep climbing in nearly straight
lines and finish 30 to 50 TWh too high. Log-TSLM is off from the first
year and ends near 770 TWh, because its percentage growth compounds
while real demand levels off.

## Conclusion

ARIMA(1,2,0) was the clear winner, with a test RMSE of 4.68 TWh, about a
third of ETS (16.25) and far ahead of drift (26.52), TSLM (28.34), and
Log-TSLM (92.41). It was the only model that could bend with the
slowdown in demand growth after 2040, and its residuals passed the
Ljung-Box test (p = 0.71), so it captured the pattern in the data. Every
other model pushed a fixed trend forward and overshot. Both regression
models lost to the simple drift benchmark even though they fit the
training data well, which shows that a good fit on the past doesn’t
guarantee good forecasts.

One caveat, the data are projections from a scenario model, not real
meter readings, so these results show how well each method follows a
smooth projected path, not how it would perform on actual demand.
