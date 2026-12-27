# 🌦️ Weather Forecast Error Correction

Using machine learning to correct temperature forecast errors for **Visakhapatnam, Andhra Pradesh**, with a long-term aim of helping farmers plan better.

**Result:** average temperature error reduced from **1.31 °C to 0.55 °C** on test data.

## 💡 My explanation

My goal is to find and correct the error between the forecast and the actual weather. For example, if the forecast says 32 °C but the actual temperature is 30 °C:

- **error = actual − forecast** = 30 − 32 = **−2**
- **corrected = forecast + predicted error** = 32 + (−2) = **30**

I merged the forecast and actual data, added an error column, and trained models on older data to predict that error. I used the absolute error only to measure how wrong each method was. Random forest uses many decision trees, so it can learn patterns that are not straight lines.

## 🔄 How it works

```mermaid
flowchart TD
    A[GFS forecast data] --> C[Merge on date and hour]
    B[ERA5 actual data] --> C
    C --> D[error = actual - forecast]
    D --> E{Split by date}
    E -->|Jan 2024 to Jun 2025| F[Train]
    F --> V[Choose settings on Jul to Sep 2025]
    V --> R[Retrain on all data before Oct 2025]
    R --> G[Test on Oct to Dec 2025]
```

## 🎯 How a correction is made

```mermaid
flowchart LR
    A[Forecast: 32 °C] --> C((+))
    B[Predicted error: -2 °C] --> C
    C --> D[Corrected: 30 °C]
```

## 📊 Results

| Method | MAE (°C) | Lower than raw |
|---|---|---|
| Raw forecast | 1.31 | n/a |
| Linear regression | 0.76 | 42% |
| Month and hour average | 0.57 | 56% |
| Random forest | **0.55** | **58%** |

### Validation (July to September 2025)

| Method | MAE (°C) |
|---|---|
| Raw forecast | 1.19 |
| Month and hour average | 0.92 |
| Random forest (min_samples_leaf = 50) | **0.56** |

Settings were chosen on this period. The final model was retrained on data before October 2025 and scored **0.55 °C** on the test months, against 1.31 °C for the raw forecast.

**Why did a simple average beat linear regression?** Linear regression treats the hour as a number and can only apply a straight-line correction across the day. The average learns a separate correction for each month and hour.

## 🛠️ Tools

Python, pandas, scikit-learn, requests, Google Colab, [Open-Meteo](https://open-meteo.com)

**Features:** forecast temperature, humidity, wind speed, surface pressure, hour and month.

## ⚠️ Limitations

- One location and temperature only.
- "Actual" means ERA5 reanalysis, not a weather station reading.
- The test months had also been viewed during earlier experiments, before the validation period was added.

## 🚀 Next steps

- Measure accuracy for forecasts 1 to 7 days ahead.
- Add rainfall and more locations.
- Build a FastAPI + React dashboard.
## 📅 Accuracy by lead time (Oct to Dec 2025)

| Days ahead | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Raw MAE (°C) | 1.38 | 1.41 | 1.50 | 1.51 | 1.59 | 1.52 | 1.52 |
| Corrected MAE (°C) | 0.66 | 0.65 | 0.74 | 0.72 | 0.76 | 0.82 | 0.88 |

A separate random forest was trained for each lead time.

## 🌧️ Rain prediction (1 day ahead, rain = 2.5 mm or more)

| Oct to Dec 2025 | Precision | Recall | F1 |
|---|---|---|---|
| Raw forecast | 0.88 | 0.71 | 0.79 |
| Logistic regression (threshold 0.8) | 0.75 | 0.71 | 0.73 |

The model beat the raw forecast on the July to September validation period (F1 0.83), but not on the test months. For rain, I would currently use the raw forecast.
