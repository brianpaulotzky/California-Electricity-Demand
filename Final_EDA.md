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

![](Final_EDA_files/figure-commonmark/unnamed-chunk-5-1.png)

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

![](Final_EDA_files/figure-commonmark/unnamed-chunk-6-1.png)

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

![](Final_EDA_files/figure-commonmark/unnamed-chunk-7-1.png)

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

![](Final_EDA_files/figure-commonmark/unnamed-chunk-8-1.png)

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

![](Final_EDA_files/figure-commonmark/unnamed-chunk-9-1.png)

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

## Modeling
