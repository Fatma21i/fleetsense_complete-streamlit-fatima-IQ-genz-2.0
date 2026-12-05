# fleetsense_complete-streamlit-fatima-IQ-genz-2.0
%%writefile README.md
# FleetSense Phase 1 — MetroCab Operations & Demand Analytics (`LV-DS-FLEETSENSE-P1`)

## Overview
FleetSense Phase 1 provides an end-to-end data pipeline, validation and quarantine framework, warehouse analytics tables, and an interactive Streamlit operations dashboard for **MetroCab** using NYC TLC yellow-taxi trip records and zone lookup data.

## Key Features
- **Idempotent Monthly Ingestion & Quarantine Accounting:** Processes monthly trip data cleanly without duplicating rows on re-runs, tracking `rows_in == rows_loaded + rows_quarantined` with explicit reason codes (`INVALID_DROP_BEFORE_PICKUP`, `NEGATIVE_FARE`, `UNKNOWN_ZONE_ID`).
- **Change Request CR-1 Revenue Analysis:** Reports trip revenue **with** and **without** tolls and surcharges alongside the revenue difference per zone.
- **Baseline & Model Diagnostics:** Evaluates a 7-day naive baseline alongside multicollinearity/redundancy checks, cross-validation/regularization, error analysis, and feature importance.
- **Interactive Streamlit Dashboard:** Supports date-range and zone filtering, hourly pickup demand profiles, ranked zone tables, CR-1 per-zone revenue views, and quarantine/run logs.

## Tech Stack
- Python, pandas, NumPy, PyArrow, requests
- DuckDB (with SQLite fallback)
- scikit-learn
- Streamlit

## How to Run Locally
```bash
pip install -r requirements.txt
python fleetsense_complete.py
streamlit run app_dashboard.py
