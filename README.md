# Monthly PM2.5 Forecasting, Malaysia

A small machine-learning project that forecasts next month's national average
PM2.5 concentration in Malaysia, built to practise a complete workflow:
data cleaning, feature engineering, baselines, time-based validation and
documenting limitations.

## Data
- Source: [Monthly Air Pollution, data.gov.my / OpenDOSM](https://open.dosm.gov.my/data-catalogue/air_pollution)
  (Department of Statistics Malaysia and Department of Environment), CC BY 4.0.
- Monthly average concentrations by pollutant, tabulated from hourly station
  readings. This project uses the PM 2.5 series. Unit: [state the unit from the dataset page].
- Raw series: [first date] to [last date] (check with df["date"].min() / max()).
  After building lag features, 72 monthly observations remain (2019-01 to 2024-12).
- Cleaning: reindexed to a full monthly calendar, interpolated gaps of up to
  2 months, checked for duplicate dates. [Edit to match your printed output.]

## Method
- Features: lags (1-3 months), 3-month rolling mean (shifted to avoid leakage),
  cyclical month encoding (sin/cos).
- Split: first 57 months for training, last 15 (2023-10 to 2024-12) for testing.
  Time-ordered, no shuffling.
- Baselines: last month (persistence) and same month last year.
- Models: Ridge regression and Random Forest, with TimeSeriesSplit cross-validation.

## Results (test set, 15 months)
| Model | MAE | RMSE |
|---|---|---|
| Persistence (last month) | 1.77 | 2.96 |
| Seasonal (same month last year) | 2.48 | 3.76 |
| Ridge | 1.44 | 2.05 |
| Random Forest | 2.52 | 4.43 |

Ridge had about 19% lower MAE than persistence. Random Forest did not beat
the persistence baseline, probably because the dataset is small.

![Predictions vs actual](pm25_predictions.png)

## Limitations
- Small data: 57 training and 15 test months, so results are indicative only.
- The test period was less volatile (std 2.93) than the training period
  (std 6.3), so test scores may look better than performance in a haze year.
- Cross-validation error for Ridge (4.56) is much higher than the hold-out
  error, which shows sensitivity to the time window.
- National average only: no station-level data, weather or fire-hotspot inputs.
- Not validated for health or policy decisions.

## Reproduce
```
pip install -r requirements.txt
```
Open `pm25_forecasting.ipynb` and run all cells from the top.

## Licence and attribution
Data: Department of Statistics Malaysia / Department of Environment via
data.gov.my, CC BY 4.0.
