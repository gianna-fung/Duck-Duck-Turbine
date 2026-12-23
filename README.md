# Duck Duck Turbine: Forecasting Wildlife Strike Risk at U.S. Airports

> This is the code and analysis for a four-person course project (MIE368: Analytics in Action at the University of Toronto), shared with my teammates' permission but as a single commit to preserve anonymity. Project contents including but not limited to data analysis, modelling, and final conclusions were completed collaboratively.


We rank the 600 airport-months (50 busiest U.S. airports x 12 months) by **expected damaging wildlife strikes**, so airports know where and when to focus prevention.

- **Model 1** (Poisson regression) predicts each airport-month's strike rate (strikes per 10,000 takeoffs and landings).
- **Model 2** (logistic regression) predicts the probability that a strike causes damage.
- Expected damaging strikes = predicted rate x movements / 10,000 x damage probability.

Both models are trained on rolling 5-year windows: to predict year *t*, each model is refit on the five years before *t*. Validation years (2016-2021) choose the window, settings and models; test years (2022-2025) are used only to report performance.

## Data

Put the files in `data/` (they are not in the repo):

| File | Source | Used for |
|---|---|---|
| `data/FAA_strikes.csv` | FAA Wildlife Strike Database | Strikes, damage, bird size, flight phase, height |
| `data/airports.csv` | OurAirports | Airport codes, state (flyway) and elevation |
| `data/t100/*.csv` | BTS T-100 Segment, all carriers, 2009-2025 (17 files) | Takeoffs and landings per airport-month |

Use a lowercase `t100` folder: Windows ignores the case, but Mac, Linux and Colab do not.

## Notebooks

Run in this order:

1. `MIE368_EDA.ipynb`: filtering, missing data, seasonality, trend, damage drivers, and checks on carcass reports, strikes with no height and strikes with no bird size. Saves the tables the models notebook reads.
2. `MIE368_Models.ipynb`: model selection on the validation years, test results, input checks, calibration, the ranking and its comparison with historical baselines, a bootstrap, include/exclude tests, and the 2026 ranking.

## Figures

| Figure | Notebook |
|---|---|
| 1. Seasonality by flyway | EDA |
| 2. Trend over time | EDA |
| 3. Carcass reports by airport | EDA |
| 4. Data gaps by year | EDA |
| 5. Rolling vs fixed window | Models |
| 6. Calibration | Models |
| 7. Ranking bootstrap | Models |

## Main results (test years 2022-2025)

- **Model 1:** test RMSE 1.959 (5-year historical average 2.020, same month last year 2.418).
- **Model 2:** test AUC 0.662 (each airport's historical damage share 0.609). It uses each airport-month's past share of medium and large birds, which cause 63% of damaging strikes.
- **Ranking:** the top 10% of airport-months hold 29.2% of damaging strikes (historical damaging-strike rate 27.2%, historical strike rate 20.8%). It beats the historical damaging-strike rate in 3 of 4 test years and ties in 2022, but the bootstrap range of the gain includes zero.
- **Include/exclude tests:** adding the no-height strikes or the carcass reports back leaves the ranking's quality the same (28.9-29.8% in the top 10%).
- **2026:** Denver in May and April and Boston in October have the most expected damaging strikes.
