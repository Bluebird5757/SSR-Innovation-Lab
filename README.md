# SSR-Innovation-Lab
# 🚗 Fuel Efficiency Analysis and Optimization App
## Technical Handover Document

**Project:** Fuel Efficiency Analysis and Optimization App
**Author:** Nikhil Garg (Roll No. 102203275)
**Organization:** SSR Innovation Lab, Bathinda
**Institution:** Thapar Institute of Engineering & Technology, Patiala
**Internship Period:** 4 Feb 2026 – 30 Jun 2026
**Document Version:** 1.0 | June 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Directory Structure](#3-directory-structure)
4. [Module & File Reference](#4-module--file-reference)
5. [Data Pipeline](#5-data-pipeline)
6. [Analysis Functions Reference](#6-analysis-functions-reference)
7. [SQL Query Catalog](#7-sql-query-catalog)
8. [KPI Definitions](#8-kpi-definitions)
9. [Configuration & Environment](#9-configuration--environment)
10. [Known Limitations & Future Work](#10-known-limitations--future-work)
11. [Contacts](#11-contacts)

---

## 1. Project Overview

The **Fuel Efficiency Analysis and Optimization App** is a data science–driven analytical system designed to ingest raw operational fuel-consumption datasets, clean and transform them, and surface actionable insights through KPI monitoring and exploratory analysis. The system is not a user-facing web application; it is an **analytical pipeline** whose outputs feed a broader Fuel Efficiency App (FUELabc Map ecosystem at SSR Innovation Lab).

### Goals
- Clean and standardize raw fleet/vehicle operational data
- Identify anomalies in fuel consumption behavior
- Compute KPIs for efficiency benchmarking
- Produce optimization-oriented recommendations for fleet operators

### Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Data Manipulation | Pandas 2.x, NumPy 1.x |
| Data Storage & Querying | SQLite / PostgreSQL via SQL |
| Scripting / Automation | Python scripts (.py) |
| Reporting | Jupyter Notebooks (.ipynb) |
| Version Control | Git |

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        DATA SOURCES                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  Fleet CSV   │  │  Sensor Logs │  │  Fuel Price APIs (ext.)  │  │
│  │  Exports     │  │  (.csv/.xlsx)│  │  SSR FUELabc Map Data    │  │
│  └──────┬───────┘  └──────┬───────┘  └────────────┬─────────────┘  │
└─────────┼─────────────────┼───────────────────────┼────────────────┘
          │                 │                         │
          └─────────────────▼─────────────────────────┘
                            │
               ┌────────────▼────────────┐
               │   INGESTION LAYER        │
               │   data_loader.py         │
               │   - load_csv()           │
               │   - load_from_db()       │
               └────────────┬────────────┘
                            │
               ┌────────────▼────────────┐
               │  PREPROCESSING LAYER     │
               │  preprocessor.py         │
               │  - handle_nulls()        │
               │  - remove_duplicates()   │
               │  - standardize_formats() │
               │  - validate_schema()     │
               └────────────┬────────────┘
                            │
               ┌────────────▼────────────┐
               │  TRANSFORMATION LAYER   │
               │  transformer.py          │
               │  - compute_efficiency()  │
               │  - normalize_units()     │
               │  - derive_features()     │
               └────────────┬────────────┘
                            │
               ┌────────────▼─────────────────────────────────┐
               │            ANALYSIS LAYER                      │
               │  ┌─────────────────┐  ┌────────────────────┐  │
               │  │  eda.py          │  │  sql_analysis.py   │  │
               │  │  EDA functions   │  │  SQL query runner  │  │
               │  └─────────────────┘  └────────────────────┘  │
               │  ┌──────────────────────────────────────────┐  │
               │  │  kpi_engine.py                            │  │
               │  │  KPI computation & benchmarking           │  │
               │  └──────────────────────────────────────────┘  │
               └────────────┬─────────────────────────────────┘
                            │
               ┌────────────▼────────────┐
               │  OPTIMIZATION LAYER      │
               │  optimizer.py            │
               │  - flag_inefficiencies() │
               │  - recommend_actions()   │
               │  - score_trips()         │
               └────────────┬────────────┘
                            │
               ┌────────────▼────────────┐
               │  OUTPUT LAYER            │
               │  report_generator.py     │
               │  - export_csv()          │
               │  - export_json()         │
               │  - generate_summary()    │
               └─────────────────────────┘
```

### 2.2 Data Flow Diagram

```
Raw Data
   │
   ▼
[Ingest] ──► Validate Schema ──► Load into Pandas DataFrame
                                          │
                                          ▼
                              [Preprocess] Clean → Deduplicate → Standardize
                                          │
                                          ▼
                              [Transform] Derive Features → Normalize Units
                                          │
                          ┌───────────────┼───────────────┐
                          ▼               ▼               ▼
                       [EDA]          [SQL Queries]   [KPI Engine]
                    Trend plots     Aggregations     Efficiency Ratios
                    Anomalies       Grouping         Benchmarks
                          │               │               │
                          └───────────────┴───────────────┘
                                          │
                                          ▼
                              [Optimization Engine]
                              Flag inefficiencies
                              Score & rank trips
                              Produce recommendations
                                          │
                                          ▼
                              [Reports / Outputs]
                              CSV summaries, JSON payloads
                              KPI dashboards, Alert lists
```

---

## 3. Directory Structure

```
fuel-efficiency-app/
│
├── data/
│   ├── raw/                    # Original, unmodified source files (DO NOT EDIT)
│   │   ├── fleet_operations.csv
│   │   ├── vehicle_metadata.csv
│   │   └── fuel_prices.csv
│   ├── processed/              # Output of preprocessing stage
│   │   ├── cleaned_fleet.csv
│   │   └── normalized_fleet.csv
│   └── db/
│       └── fuel_analysis.db    # SQLite database (analytical queries)
│
├── src/
│   ├── ingestion/
│   │   └── data_loader.py      # Load raw files into DataFrames
│   ├── preprocessing/
│   │   └── preprocessor.py     # Cleaning, null handling, deduplication
│   ├── transformation/
│   │   └── transformer.py      # Feature engineering, unit normalization
│   ├── analysis/
│   │   ├── eda.py              # Exploratory Data Analysis functions
│   │   ├── sql_analysis.py     # SQL query execution wrapper
│   │   └── kpi_engine.py       # KPI computation logic
│   ├── optimization/
│   │   └── optimizer.py        # Inefficiency detection, recommendations
│   └── output/
│       └── report_generator.py # Export and summary generation
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing_validation.ipynb
│   ├── 03_eda_analysis.ipynb
│   ├── 04_kpi_evaluation.ipynb
│   └── 05_optimization_assessment.ipynb
│
├── sql/
│   ├── schema.sql              # Table definitions
│   ├── aggregations.sql        # Summary queries
│   ├── kpi_queries.sql         # KPI-specific SQL
│   └── anomaly_detection.sql   # Outlier/anomaly queries
│
├── config/
│   └── config.yaml             # Paths, thresholds, column mappings
│
├── tests/
│   ├── test_preprocessor.py
│   ├── test_kpi_engine.py
│   └── test_optimizer.py
│
├── requirements.txt
├── README.md
└── HANDOVER.md                 # This document
```

---

## 4. Module & File Reference

### `src/ingestion/data_loader.py`

Responsible for reading raw data from CSV files or the SQLite database into Pandas DataFrames.

| Function | Signature | Description |
|---|---|---|
| `load_csv` | `load_csv(filepath: str) -> pd.DataFrame` | Reads a CSV file with error handling for encoding issues |
| `load_from_db` | `load_from_db(query: str, db_path: str) -> pd.DataFrame` | Executes a SQL query and returns results as a DataFrame |
| `validate_schema` | `validate_schema(df: pd.DataFrame, expected_cols: list) -> bool` | Asserts required columns are present before processing |

---

### `src/preprocessing/preprocessor.py`

Core data quality module. All transformations here are **non-destructive** — originals in `data/raw/` are never modified.

| Function | Signature | Description |
|---|---|---|
| `handle_nulls` | `handle_nulls(df, strategy='median')` | Fills or drops nulls per column strategy defined in `config.yaml` |
| `remove_duplicates` | `remove_duplicates(df, subset=None)` | Drops duplicate rows; subset defines key columns |
| `standardize_formats` | `standardize_formats(df)` | Normalizes date formats, strips whitespace, lowercases categoricals |
| `clip_outliers` | `clip_outliers(df, col, lower_pct=1, upper_pct=99)` | Clips values at configurable percentile thresholds |
| `run_preprocessing_pipeline` | `run_preprocessing_pipeline(df)` | Orchestrates all steps above in sequence |

---

### `src/transformation/transformer.py`

Derives analytical features from cleaned data.

| Function | Signature | Description |
|---|---|---|
| `compute_efficiency` | `compute_efficiency(df)` | Computes km-per-litre (KPL) from distance and fuel columns |
| `normalize_units` | `normalize_units(df, unit_system='metric')` | Converts to consistent metric units (km, litres, kg) |
| `derive_features` | `derive_features(df)` | Adds derived columns: trip_duration, load_factor, idle_ratio |
| `segment_trips` | `segment_trips(df, segment_col='vehicle_id')` | Groups records into logical trip segments per vehicle |
| `encode_categoricals` | `encode_categoricals(df, cols)` | Label-encodes or one-hot-encodes categorical fields for analysis |

---

### `src/analysis/eda.py`

Exploratory analysis helpers used interactively in notebooks.

| Function | Signature | Description |
|---|---|---|
| `summarize_dataset` | `summarize_dataset(df)` | Prints shape, dtypes, null counts, and basic stats |
| `plot_consumption_trend` | `plot_consumption_trend(df, time_col, fuel_col)` | Time-series line plot of fuel usage |
| `plot_efficiency_distribution` | `plot_efficiency_distribution(df, efficiency_col)` | Histogram + KDE of KPL distribution |
| `correlation_heatmap` | `correlation_heatmap(df, cols)` | Seaborn heatmap of selected numeric columns |
| `detect_anomalies` | `detect_anomalies(df, col, z_thresh=3.0)` | Flags rows where z-score exceeds threshold |
| `compare_vehicle_classes` | `compare_vehicle_classes(df, group_col, metric_col)` | Boxplot comparison across vehicle/route groups |

---

### `src/analysis/sql_analysis.py`

Thin wrapper around SQLite for running analytical SQL against the processed database.

| Function | Signature | Description |
|---|---|---|
| `connect_db` | `connect_db(db_path: str) -> sqlite3.Connection` | Returns an open DB connection |
| `run_query` | `run_query(conn, sql: str) -> pd.DataFrame` | Executes a SQL string and returns results as DataFrame |
| `load_to_db` | `load_to_db(df, table_name, db_path, if_exists='replace')` | Writes a DataFrame to the SQLite database |
| `close_db` | `close_db(conn)` | Closes the database connection cleanly |

---

### `src/analysis/kpi_engine.py`

Computes all fuel efficiency KPIs defined in Section 8.

| Function | Signature | Description |
|---|---|---|
| `compute_avg_kpl` | `compute_avg_kpl(df)` | Fleet-wide and per-vehicle average km-per-litre |
| `compute_fuel_cost_per_km` | `compute_fuel_cost_per_km(df)` | Cost efficiency metric per kilometre |
| `compute_idle_ratio` | `compute_idle_ratio(df)` | Ratio of idle time to total operating time |
| `compute_overConsumption_rate` | `compute_overConsumption_rate(df, threshold)` | % of trips exceeding the consumption threshold |
| `benchmark_vs_baseline` | `benchmark_vs_baseline(df, baseline_kpl)` | Delta comparison against a known baseline |
| `generate_kpi_report` | `generate_kpi_report(df)` | Returns a dict of all KPIs for a given DataFrame |

---

### `src/optimization/optimizer.py`

Post-analysis layer that converts KPI findings into actionable flags.

| Function | Signature | Description |
|---|---|---|
| `flag_inefficiencies` | `flag_inefficiencies(df, kpi_thresholds: dict)` | Tags rows/trips that breach KPI thresholds |
| `score_trips` | `score_trips(df)` | Assigns an efficiency score (0–100) per trip |
| `recommend_actions` | `recommend_actions(df)` | Returns a human-readable list of recommended actions |
| `rank_vehicles` | `rank_vehicles(df)` | Ranks vehicles by overall efficiency score |
| `estimate_savings` | `estimate_savings(df, fuel_price_per_litre)` | Estimates potential fuel cost savings if inefficiencies resolved |

---

### `src/output/report_generator.py`

| Function | Signature | Description |
|---|---|---|
| `export_csv` | `export_csv(df, output_path)` | Saves processed DataFrame to CSV |
| `export_json` | `export_json(data: dict, output_path)` | Saves KPI report dict to JSON |
| `generate_summary` | `generate_summary(kpi_report: dict)` | Prints a formatted console summary |
| `generate_html_report` | `generate_html_report(kpi_report, output_path)` | (Planned) Renders KPI report as HTML |

---

## 5. Data Pipeline

### Stage-by-Stage Execution

```
Step 1 — Ingest
  data_loader.load_csv("data/raw/fleet_operations.csv")
  data_loader.validate_schema(df, expected_cols=[...])

Step 2 — Preprocess
  preprocessor.run_preprocessing_pipeline(df)
  → Output saved to: data/processed/cleaned_fleet.csv

Step 3 — Transform
  transformer.compute_efficiency(df)
  transformer.normalize_units(df)
  transformer.derive_features(df)
  → Output saved to: data/processed/normalized_fleet.csv

Step 4 — Load to DB
  sql_analysis.load_to_db(df, table_name="fleet_clean", db_path="data/db/fuel_analysis.db")

Step 5 — Analyse
  eda.summarize_dataset(df)
  eda.plot_consumption_trend(df, ...)
  eda.detect_anomalies(df, col="fuel_consumed_litres")
  sql_analysis.run_query(conn, open("sql/kpi_queries.sql").read())

Step 6 — Compute KPIs
  kpi_engine.generate_kpi_report(df)

Step 7 — Optimize
  optimizer.flag_inefficiencies(df, kpi_thresholds)
  optimizer.score_trips(df)
  optimizer.recommend_actions(df)

Step 8 — Export
  report_generator.export_csv(df_flagged, "outputs/flagged_trips.csv")
  report_generator.export_json(kpi_report, "outputs/kpi_report.json")
```

---

## 6. Analysis Functions Reference

### Key Analytical Patterns Used

**Consumption Trend Analysis**
Examines fuel_consumed_litres over time grouped by vehicle_id or route_id. Identifies seasonal variation, sustained high-consumption periods, and gradual degradation trends.

**Anomaly Detection**
Z-score based flagging on fuel_consumed_litres and kpl columns. Trips with |z| > 3.0 are flagged for manual review. Separate logic handles negative KPL values (data entry errors).

**Comparative Performance Evaluation**
Boxplot distributions and mean/median comparisons across vehicle_class, driver_id, and route_type expose systematic inefficiencies attributable to specific segments.

**Idle Ratio Analysis**
`idle_time_mins / total_operating_time_mins` is computed per trip. High idle ratios (> 0.20) are a primary optimization target in urban fleet operations.

**Load Factor Correlation**
Pearson correlation between load_factor (cargo weight / max capacity) and KPL determines whether load is a statistically significant predictor of inefficiency for the fleet.

---

## 7. SQL Query Catalog

### `sql/schema.sql` — Core Tables

```sql
CREATE TABLE fleet_clean (
    trip_id         TEXT PRIMARY KEY,
    vehicle_id      TEXT NOT NULL,
    vehicle_class   TEXT,
    route_id        TEXT,
    driver_id       TEXT,
    trip_date       DATE,
    distance_km     REAL,
    fuel_consumed_l REAL,
    kpl             REAL,
    idle_time_mins  REAL,
    load_factor     REAL,
    fuel_cost       REAL
);

CREATE TABLE kpi_summary (
    report_date     DATE,
    vehicle_id      TEXT,
    avg_kpl         REAL,
    cost_per_km     REAL,
    idle_ratio      REAL,
    efficiency_score INTEGER
);
```

### `sql/aggregations.sql` — Summary Queries

```sql
-- Average KPL by vehicle
SELECT vehicle_id, AVG(kpl) AS avg_kpl, COUNT(*) AS trips
FROM fleet_clean
GROUP BY vehicle_id
ORDER BY avg_kpl DESC;

-- Monthly fuel consumption trend
SELECT strftime('%Y-%m', trip_date) AS month,
       SUM(fuel_consumed_l) AS total_fuel,
       AVG(kpl) AS avg_kpl
FROM fleet_clean
GROUP BY month
ORDER BY month;

-- Top 10 least efficient trips
SELECT trip_id, vehicle_id, trip_date, kpl, fuel_consumed_l
FROM fleet_clean
ORDER BY kpl ASC
LIMIT 10;
```

### `sql/kpi_queries.sql` — KPI Computation

```sql
-- Fleet-wide KPI snapshot
SELECT
    AVG(kpl)                                        AS fleet_avg_kpl,
    AVG(fuel_cost / NULLIF(distance_km, 0))         AS avg_cost_per_km,
    AVG(idle_time_mins / NULLIF(
        idle_time_mins + distance_km, 0))            AS avg_idle_ratio,
    SUM(CASE WHEN kpl < 8.0 THEN 1 ELSE 0 END) * 1.0
        / COUNT(*)                                   AS over_consumption_rate
FROM fleet_clean;
```

### `sql/anomaly_detection.sql`

```sql
-- Z-score anomaly detection (SQLite approximation)
WITH stats AS (
    SELECT AVG(kpl) AS mean_kpl,
           AVG((kpl - (SELECT AVG(kpl) FROM fleet_clean)) *
               (kpl - (SELECT AVG(kpl) FROM fleet_clean))) AS var_kpl
    FROM fleet_clean
)
SELECT f.trip_id, f.vehicle_id, f.kpl,
       ABS(f.kpl - s.mean_kpl) / SQRT(s.var_kpl) AS z_score
FROM fleet_clean f, stats s
WHERE ABS(f.kpl - s.mean_kpl) / SQRT(s.var_kpl) > 3.0;
```

---

## 8. KPI Definitions

| KPI | Formula | Target / Threshold | Notes |
|---|---|---|---|
| **Average KPL** | `distance_km / fuel_consumed_l` | ≥ 12.0 KPL | Primary efficiency metric |
| **Fuel Cost per KM** | `fuel_cost / distance_km` | ≤ ₹6.50 / km | Varies by fuel price |
| **Idle Ratio** | `idle_time / total_time` | ≤ 0.15 (15%) | High idle = urban congestion or driver behavior |
| **Over-Consumption Rate** | `trips below threshold / total trips` | ≤ 10% | Threshold: 8.0 KPL |
| **Efficiency Score** | Weighted composite (0–100) | ≥ 70 | See `kpi_engine.score_trips()` |
| **KPL vs Baseline Delta** | `avg_kpl - baseline_kpl` | Positive | Baseline set per vehicle class |
| **Maintenance Efficiency Flag** | Sudden KPL drop > 20% vs rolling avg | Trigger alert | May indicate mechanical issue |

---

## 9. Configuration & Environment

### `config/config.yaml`

```yaml
data:
  raw_fleet_path: "data/raw/fleet_operations.csv"
  processed_path: "data/processed/"
  db_path: "data/db/fuel_analysis.db"

preprocessing:
  null_strategy:
    fuel_consumed_l: "median"
    distance_km: "drop"
    load_factor: "mean"
  outlier_clip_pct: [1, 99]

kpi:
  min_kpl_threshold: 8.0
  idle_ratio_threshold: 0.15
  cost_per_km_threshold: 6.50
  baseline_kpl_by_class:
    light: 14.0
    medium: 11.0
    heavy: 8.5

optimization:
  efficiency_score_weights:
    kpl_score: 0.50
    idle_score: 0.25
    cost_score: 0.25
```

### `requirements.txt`

```
pandas>=2.0.0
numpy>=1.24.0
scipy>=1.11.0
matplotlib>=3.7.0
seaborn>=0.12.0
sqlalchemy>=2.0.0
pyyaml>=6.0
jupyter>=1.0.0
```

### Environment Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate       # Linux/macOS
venv\Scripts\activate          # Windows

# Install dependencies
pip install -r requirements.txt

# Run preprocessing pipeline
python src/preprocessing/preprocessor.py

# Launch notebooks
jupyter notebook notebooks/
```

---

## 10. Known Limitations & Future Work

### Current Limitations

| Area | Limitation |
|---|---|
| **Data Confidentiality** | Source datasets cannot be included in the repo. Synthetic data required for testing. |
| **Real-Time Processing** | Pipeline is batch-only; no streaming or live ingestion capability. |
| **Predictive Modeling** | No ML forecasting implemented; analysis is descriptive and diagnostic. |
| **Optimization Assessment** | Optimization engine (~85–90% complete); recommendation logic needs final validation. |
| **Visualization** | No interactive dashboard; outputs are static plots and CSV/JSON exports. |

### Recommended Future Enhancements

- Integrate a machine learning forecasting module (e.g. XGBoost or Prophet) to predict future consumption trends
- Build a real-time streaming pipeline using Apache Kafka or a lightweight alternative
- Develop a web dashboard (Flask / Streamlit) to expose KPIs and optimization scores
- Connect to the SSR FUELabc Map Fuel Efficient Route API to cross-reference route efficiency with actual consumption data
- Implement automated alerting (email/SMS) when KPI thresholds are breached
- Expand the optimization engine's `recommend_actions()` to cover driver behavior scoring

---

## 11. Contacts

| Role | Name | Organization | Contact |
|---|---|---|---|
| Student / Developer | Nikhil Garg | TIET Patiala | Roll No. 102203275 |
| Faculty Mentor | Dr. Jaspinder Kaur | TIET Patiala — CSE Dept. | Associate Professor |
| Industry Mentor | Mr. Asif Khan | SSR Innovation Lab, Bathinda | Technical Head |

---

*This document is intended as a technical handover reference for the incoming team or next internship cohort continuing work on this project. All sensitive dataset details have been omitted in compliance with SSR Innovation Lab's confidentiality policies.*

*Generated: June 2026*
