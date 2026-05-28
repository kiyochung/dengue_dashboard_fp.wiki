# **Models**

This section has two complementary components:

1. an **interactive scenario simulator** for exploring plausible epidemic trajectories under user-defined assumptions
2. a **data upload and short-term forecasting** module that generates climate-informed forecasts from your own surveillance data

---

## 1. Interactive scenario simulator *(top portion of the section — green box, collapsed by default)*

A simple SEIR-vector model to explore plausible epidemic trajectories under user-defined assumptions. The output is a projected curve of infected and cumulative human cases over a year.

### Model parameters

Use the controls on the left to run a "sandbox" SEIR-vector simulation:

- **Initial proportion immune (human)** — sets the starting immune fraction (0–1)
- **Estimated R₀** — assumed basic reproduction number
- **Number of infectious humans** — initial number of infected humans
- **Number of infectious vectors** — initial number of infected mosquitoes

### Output

The model output panel displays the simulated trajectories (infections over time and cumulative infections).

> **Use case:** education and exploration, not operational forecasting. 
---

## 2. Data upload and short-term forecasting *(bottom of the section — blue box)*

Upload your surveillance dataset (CSV / CSV2 / XLS / XLSX) to:

- visually validate the data structure
- plot the epidemic curve and the time-varying **relative R₀**
- generate short-term forecasts using the **climateR0** workflow

### Accepted formats and size limits

| Format | Description |
|--------|-------------|
| `.csv` | Comma-separated |
| `.csv` (CSV2) | Semicolon-separated |
| `.xlsx` | Excel (modern) |
| `.xls` | Excel (past) |

Maximum file size: **5 MB**.

### Separator selection

If you upload a CSV/CSV2, select the correct separator so columns are parsed correctly:

- **Comma** `,` — standard CSV
- **Semicolon** `;` — CSV2, common in French/EU exports

> Note: if your entire dataset appears in a single column after upload, the separator is almost always the issue.

### Required columns

| Column | Description |
|--------|-------------|
| `date` | Week-anchored date (Monday). Accepted formats: YYYY-MM-DD, DD/MM/YYYY, DD-MM-YYYY |
| `cases` | Weekly case count (integer) |
| `av_temp` *(optional)* | Mean weekly temperature in °C. If absent, the app joins FAAA weather data automatically (Tahiti airport, 2023 onward) |

### Model parameters

| Parameter | Description | Values/range |
|-----------|-------------|---------------|
| **Population size** | Total population of the area covered by the surveillance data |e.g. 279 500 (2024) for French Polynesia|
| **Reporting proportion** | Estimated fraction of true cases that get reported |0.05–0.30|
| **Number of weeks to forecast** | Forecast horizon | min: 2 weeks, max: 10 weeks |
| **Forecast initialization date** | Last observed week to use for fitting (Mondays only) | Defaults to most recent week in uploaded data |
---

## Uploaded file data and simulations panel

This panel contains three tabs:

### (a) Data Table tab

Displays the uploaded dataset as a table. Check that:

- expected column names are present
- date formats look correct (dates are displayed as YYYY-MM-DD regardless of upload format)
- numeric fields are correctly parsed

### (b) Cases by Week and Relative R₀ tab

Two stacked time series:

- **Top:** the epidemic curve (reported cases over time)
- **Bottom:** the relative R₀ over time, computed from temperature via `climateR0::temperature_r0()` using the Aedes aegypti–DENV temperature response curve

### (c) Simulation Output tab

Select this tab and set the parameters on the left, then click on the "Run forecast" button to see the results of short-term forecasts which uses the **climateR0** R package.

Output is a forecast plot showing:

- **Dark blue points** — cases the model was trained on (training-period data)
- **Red points** — observed cases after the cutoff, shown for backtesting (absent for true real-time forecasts)
- **Green line** — median forecast
- **Darker blue ribbon** — 50% prediction interval
- **Lighter blue ribbon** — 90% prediction interval
- **Dashed vertical line** — forecast initialization date

> **Methodology:** the model fits a negative-binomial GAM to weekly case counts, with temperature-dependent relative R₀, serial-interval-weighted lagged cases, and a susceptibility offset derived from cumulative cases, reporting proportion, and population size. Future temperatures over the forecast horizon are assumed equal to the last observed weekly mean temperature.

---

## References

> Finch E, Kucharski A (2026). *climateR0: Estimate Temperature-dependent R₀ for Climate-Sensitive Pathogens.* R package version 0.0.0.900.  
> [climateR0 documentation](https://epiverse-trace.github.io/climateR0/articles/climateR0.html)
---

## Important note on interpretation

Model outputs are **scenario-based projections**, conditional on the assumptions and parameters you choose. They should **not** be interpreted as precise forecasts.

Real-world dynamics may differ due to:

- data uncertainty (case reporting delays, under-reporting variability)
- behavioural and environmental variation
- public health interventions (vector control, communication campaigns)

**Prediction intervals reflect uncertainty in the model fit given a specified reporting proportion.** They do not include uncertainty in that reporting value itself. To explore this, re-run the forecast at several plausible reporting values and compare estimates.

Forecasts are best used for **operational alerting and trend awareness**, not for precise case-count prediction.

---

*Last updated: May 2026 — corresponds to dashboard version v0.3.2026* 
---