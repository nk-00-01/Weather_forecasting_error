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
    E -->|Jan 2024 to Sep 2025| F[Train models]
    E -->|Oct to Dec 2025| G[Test models]
    F --> G
    G --> H[Compare MAE]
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

**Why did a simple average beat linear regression?** Linear regression treats the hour as a number and can only apply a straight-line correction across the day. The average learns a separate correction for each month and hour.

## 🛠️ Tools

Python, pandas, scikit-learn, requests, Google Colab, [Open-Meteo](https://open-meteo.com)

**Features:** forecast temperature, humidity, wind speed, surface pressure, hour and month.

## ⚠️ Limitations

- One location and temperature only.
- Short-range forecasts only, not 7-day forecasts.
- "Actual" means ERA5 reanalysis, not a weather station reading.
- Methods were compared on the test months, so the best score may be slightly optimistic.

## 🚀 Next steps

- Add a separate validation period.
- Add rainfall and more locations.
- Build a FastAPI + React dashboard.
