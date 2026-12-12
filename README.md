<div align="center">

# TARDIS

**TGV Arrival and Delay Intelligence System: cleaning, analysing and predicting SNCF high-speed train delays (2018 to 2025), with an interactive Streamlit dashboard.**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-2.3-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.8-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.54-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Ruff](https://img.shields.io/badge/code%20style-ruff-D7FF64?logo=ruff&logoColor=black)](https://docs.astral.sh/ruff/)

<img src="assets/screenshot_overview.jpg" alt="TARDIS dashboard overview" width="800"/>

</div>

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Dataset](#dataset)
- [Data cleaning pipeline](#data-cleaning-pipeline)
- [Prediction model](#prediction-model)
- [Key findings](#key-findings)
- [Screenshots](#screenshots)
- [Team](#team)
- [Context](#context)

---

## Overview

TARDIS is an end-to-end data science project built on the SNCF open dataset of **monthly TGV punctuality per route** (departure station to arrival station), covering January 2018 to 2025.

The project is split into three steps:

1. **`tardis_eda.ipynb`** cleans the raw dataset (`project_dataset.csv`, 12,070 rows) into `cleaned_dataset.csv` (10,630 rows, 24 columns), then produces a set of exploratory charts saved in `figures/`.
2. **`tardis_model.ipynb`** trains a Random Forest regressor that predicts the **average arrival delay (in minutes)** of a route for a given month, and exports the model plus the lookup tables the dashboard needs.
3. **`tardis_dashboard.py`** is a Streamlit app to explore delay statistics by route and request a delay prediction for a departure date.

> The dashboard UI and chart labels are in French (the dataset columns come from SNCF in French).

---

## Features

**Data cleaning**
- Duplicate removal, automatic type detection (dates and numbers), `Month` / `Year` extraction
- Station name normalisation (uppercase, whitespace, `SAINT` to `ST`)
- Removal of comment columns (more than 90% empty) and of invalid or inconsistent rows
- Missing value imputation, removal of negative delays, rounding

**Exploratory analysis** (dark SNCF-inspired theme, exported as PNG)
- Average share of delays by cause
- Departure and arrival punctuality
- Monthly average number of delayed trains
- Station by month delay heatmap
- Year-over-year average arrival delay
- Top 10 most delayed and most punctual routes

**Prediction model**
- `RandomForestRegressor` tuned with `GridSearchCV` (5-fold cross-validation)
- Compared against a mean-value baseline
- Exported with `joblib`, together with per-route monthly historical means and label encodings

**Streamlit dashboard**
- Sidebar filters: arrival station, then departure station (restricted to existing routes)
- KPI cards: total planned trips, average arrival delay, punctuality rate
- Toggleable charts: monthly delayed trains (line chart) and delay causes (bar chart)
- Prediction panel: pick a departure date and get an estimated arrival delay for the selected route

---

## Tech stack

| Area | Tools |
|---|---|
| Language | Python |
| Data manipulation | pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine learning | scikit-learn (RandomForestRegressor, GridSearchCV, LabelEncoder) |
| Model serialisation | joblib |
| Dashboard | Streamlit (custom dark theme in `.streamlit/config.toml`) |
| Notebooks | Jupyter (ipykernel) |
| Linting / formatting | Ruff |

---

## Project structure

```
.
├── .streamlit/
│   └── config.toml            # Dark theme for the dashboard
├── assets/                    # Dashboard screenshots and demo GIF
├── figures/                   # Charts exported by tardis_eda.ipynb
├── project_dataset.csv        # Raw SNCF data (semicolon-separated)
├── cleaned_dataset.csv        # Output of tardis_eda.ipynb
├── historical_means.csv       # Per route / month feature means (model input for the dashboard)
├── encode_gare.csv            # Station name -> label encoding
├── le_service.csv             # Service (National / International) -> label encoding
├── tardis_eda.ipynb           # Data cleaning + exploratory visualisations
├── tardis_model.ipynb         # Model training, evaluation and export
├── tardis_dashboard.py        # Streamlit dashboard
└── requirements.txt           # Pinned Python dependencies
```

---

## Getting started

### Prerequisites

- Python 3.11 or newer (the notebooks were run with Python 3.12)
- `pip` and a virtual environment

### Installation

```bash
git clone https://github.com/mathis091/tardis.git
cd tardis

python -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows

pip install -r requirements.txt
```

`requirements.txt` already includes Jupyter kernel support, Streamlit, scikit-learn, Matplotlib, Seaborn and Ruff. If you do not have a Jupyter front end installed, add one (for example `pip install notebook`).

### Run

```bash
# 1. (Optional) regenerate cleaned_dataset.csv and the figures
jupyter notebook tardis_eda.ipynb

# 2. Train the model and export model.joblib (required before the dashboard)
jupyter notebook tardis_model.ipynb

# 3. Launch the dashboard
streamlit run tardis_dashboard.py
```

The dashboard is served at `http://localhost:8501`.

> **Important:** `model.joblib` is ignored by Git (`*.joblib` in `.gitignore`), so it is not in the repository. Run every cell of `tardis_model.ipynb` once to create it; the dashboard loads it at startup. The same notebook also rewrites `historical_means.csv`, `encode_gare.csv` and `le_service.csv`.

All scripts use relative paths, so run them from the repository root.

---

## Usage

1. Open the dashboard. With no filter selected, the KPIs and charts cover the whole network.
2. In the sidebar, choose an **arrival station**, then a **departure station**: the KPIs and charts update for that route.
3. Use the **Graphiques** checkboxes to show or hide the two charts.
4. In the prediction section, pick a **departure date** and click **Générer la prédiction**. The model uses the historical monthly means of the selected route for that month and returns an estimated average arrival delay in minutes.

A recorded walkthrough is available in [`assets/demo.gif`](assets/demo.gif) (large file, about 35 MB).

---

## Dataset

- **Source:** SNCF open data, monthly TGV punctuality per route
- **Raw:** 12,070 rows x 26 columns (`project_dataset.csv`, `;` separator)
- **Cleaned:** 10,630 rows x 24 columns (`cleaned_dataset.csv`)
- **Granularity:** one row per route and per month
- **Period:** 2018 to 2025

| Column | Description |
|---|---|
| `Gare de départ` / `Gare d'arrivée` | Departure and arrival station |
| `Service` | National or International |
| `Durée moyenne du trajet` | Average journey duration (minutes) |
| `Nombre de circulations prévues` | Planned trips in the month |
| `Nombre de trains annulés` | Cancelled trains |
| `Retard moyen de tous les trains au départ` | Average departure delay of all trains |
| `Retard moyen de tous les trains à l'arrivée` | **Target**: average arrival delay of all trains (minutes) |
| `Nombre trains en retard > 15min / 30min / 60min` | Trains delayed beyond each threshold |
| `Prct retard pour cause ...` | Share of delays per cause (6 categories) |
| `Month`, `Year` | Extracted from the original `Date` column |

---

## Data cleaning pipeline

The cleaning part of `tardis_eda.ipynb` is documented step by step:

```
Load and inspect raw data
 -> Remove duplicates
 -> Type conversion (dates, numeric columns)
 -> Extract Month and Year
 -> Normalise station names
 -> Drop comment columns
 -> Drop invalid rows (placeholder station names, impossible values, zero duration / trips)
 -> Deep cleaning and logical consistency checks
 -> Handle missing values
 -> Remove negative delay values
 -> Round float columns
 -> Final check and save cleaned_dataset.csv
```

---

## Prediction model

**Target:** `Retard moyen de tous les trains à l'arrivée` (average arrival delay, minutes).

**Features (21):** only information available on the departure side, to avoid leaking arrival data into the prediction:

- Route: departure station, arrival station (label encoded), service, average journey duration, planned trips
- Departure signals: cancelled trains, trains delayed at departure, average departure delays
- Delay cause percentages (6 categories)
- Threshold counts: trains delayed more than 15, 30 and 60 minutes
- Time: month and year

**Training:** 80 / 20 train-test split (`random_state=42`), Random Forest tuned by `GridSearchCV` over `n_estimators` and `max_depth` (best: `max_depth=20`, `n_estimators=100`).

**Results recorded in the notebook (test set):**

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Baseline (training mean) | 3.85 | - | 0.00 |
| Random Forest (tuned) | 1.62 | 1.09 | **0.82** |

In the dashboard, a prediction for a route and a date is built from `historical_means.csv` (feature means for that route and month), encoded with `encode_gare.csv` / `le_service.csv`, with the year taken from the selected date.

---

## Key findings

- **Infrastructure is the leading delay cause** (about 22% on average), closely followed by external causes (about 21.6%) and traffic management (about 20.6%).
- **Summer is the worst period:** the monthly average number of delayed trains peaks in June and July, while May is the calmest month.
- **COVID-19 is visible:** the yearly average arrival delay fell from 7.1 min (2018) to 4.9 min (2021), then rose again to 7.4 min in 2025.
- **International routes are more delayed:** about 8.1 min on average against about 6.0 min for national routes. Routes such as ITALIE - PARIS LYON and MADRID - MARSEILLE ST CHARLES top the ranking.
- **Short Paris-hub routes are the most punctual:** REIMS - PARIS EST, PARIS EST - REIMS and PARIS MONTPARNASSE - LE MANS stay around 3 minutes or less.

---

## Screenshots

### Exploratory analysis

| Delay causes | Year-over-year trend |
|---|---|
| <img src="figures/prct_retard_cause.png" alt="Average share of delays by cause" width="420"/> | <img src="figures/retard_annuel.png" alt="Average arrival delay per year" width="420"/> |

| Monthly delayed trains | Station by month heatmap |
|---|---|
| <img src="figures/moyenne_retard_mensuel.png" alt="Monthly average of delayed trains" width="420"/> | <img src="figures/heatmap_retard_date_gare.png" alt="Station delay heatmap by month" width="420"/> |

**Most delayed and most punctual routes**

<img src="figures/top_routes.png" alt="Top 10 most delayed and most punctual routes" width="850"/>

### Dashboard

**Route filter (PARIS LYON to ANNECY)**

<img src="assets/screenshot_route.jpg" alt="Dashboard filtered on a route" width="800"/>

**Prediction panel**

<img src="assets/screenshot_prediction.jpg" alt="Dashboard prediction panel" width="800"/>

---

## Team

| Contributor | Main contributions (from the commit history) |
|---|---|
| **PornraksaSuksawaeng** | Data cleaning, EDA notebook and figures, documentation |
| **Leo Bellard** | Visualisations, Streamlit dashboard, prediction integration in the dashboard |
| **Mathis Monnin** ([@mathis091](https://github.com/mathis091)) | Prediction model, tuning and export, dashboard utilities |

---

## Context

TARDIS is a school project carried out at **Epitech Montpellier** (Bachelor programme, promo 2028) as part of a data analysis module. It was developed by a team of three over one week in February 2026.
