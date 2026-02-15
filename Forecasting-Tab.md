## Forcasting tab

**This tab has two complementary components:**

**1- Interactive SEIR simulation** — a simple, parameter-driven SEIR model to explore *plausible* epidemic trajectories under user-defined assumptions.

_**Model parameters**_

Use the controls on the left to run a “sandbox” SEIR simulation:

- **Initial proportion immune (human):** sets the starting immune fraction (0–1).
- **Estimated R₀:** sets transmission intensity in the simulated scenario.
- **Number of infectious humans:** initial seeding in humans.
- **Number of infectious vectors:** initial seeding in vectors.

_**Output**_

The model output panel displays the simulated trajectories (e.g., infections over time and cumulative infections), allowing rapid sensitivity exploration by adjusting parameters.

---

**2- Data upload + short-term forecasting** — upload your surveillance dataset (CSV/CSV2/XLS/XLSX) to (i) visually validate the data structure, (ii) plot the epidemic curve and the time-varying **relative R₀**, and (iii) generate short-term forecasts using the **climateR0** workflow.

_**Goal**_

Upload your own surveillance data to:

- visualize the epidemic curve,
- compute/visualize **relative R₀**,
- run short-term forecasting.

_**Accepted formats and size limits**_

- CSV (comma-separated)
- CSV2 (semicolon-separated) 
- Excel:XLSX and XLS  
- Maximum file size: 5 MB

_**Separator selection (CSV only)**_

If you upload a CSV/CSV2, select the correct separator so the columns are parsed properly:
- Comma `,` (standard CSV)
- Semicolon `;` (CSV2, common in French/EU exports)

> Tip: If your entire dataset appears in a single column after upload, the separator is almost always the issue.

---
_**Uploaded file data and Simulations panel**_ 

This panel contains three subtabs:

_**(a) Data Table**_

Displays the uploaded dataset as a table, check if:
- expected column names are present,
- date formats look correct,
- numeric fields are correctly parsed.

_**(b) Cases by Date**_

Shows:
- the epidemic curve (reported cases over time),
- the relative R₀ over time (as implemented in the dashboard).

_**(c) Simulation Output**_

Runs short-term forecasts using the climateR0 R package:
> Finch E, Kucharski A (2026). climateR0: Estimate Temperature-dependent R0 for Climate-Sensitive Pathogens. R package version 0.0.0.900. [climateR0](https://epiverse-trace.github.io/climateR0/articles/climateR0.html)

---

> **Important:** Model outputs are scenario-based projections conditional on assumptions and chosen parameters and should **not** be interpreted as precise forecasts. Real-world dynamics may differ due to data uncertainty, behavioral/environmental variation, and public health interventions.  
---