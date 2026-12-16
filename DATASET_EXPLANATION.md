# Dataset Documentation — Cloud-Based Smart EV Charging Station Management and Energy Optimization Platform

This document explains the datasets used in the project, their exact schemas and attributes, and how each dataset supports the platform's Machine Learning, Energy Optimization, Cloud Storage Optimization, and Billing modules.

> **Data Separation Policy:** Real-world EV charging datasets (Datasets 1 and 2) are kept strictly separate from synthetic simulation/stress-test data (Dataset 3) during model training and experimental evaluation.

---

## Quick Overview

| # | Dataset Name | Source | File Size / Shape | Role in Project |
|---|---|---|---|---|
| **1** | **High-Resolution EV Charging Dataset (China, 2025)** | Figshare / *Scientific Data* (`10.6084/m9.figshare.28182251.v3`) | `441,077 × 24` (+ `7 × 2` tariff, `2,232 × 5` weather) | **Primary Training & Core Dataset:** ML demand forecasting, Time-of-Use billing, cloud storage compression/archival benchmarks, fault/status labels |
| **2** | **Municipal Public Charging Data (Boulder, CO)** | City of Boulder Open Data | `148,136 × 17` | **External Testing Dataset:** Testing Dynamic Programming scheduling (parking slack `Total_Duration` vs. `Charging_Time`) and storage benchmarks |
| **3** | **Synthetic Stress-Test Dataset** | Kaggle (`dataset-3/ev_charging_dataset.csv`) | `8,354 × 27` | **Synthetic Testing Dataset (Strictly Separated):** Stress-testing the Dynamic Programming optimizer under SOC, queue, and priority constraints |

---

## 1. High-Resolution EV Charging Dataset (China, 2025) — Primary Dataset

- **Local Path:** `Datasets/high-resolution ev chanrging/High-Resolution EV Charging Dataset.zip`
- **Archive Contents:**
  1. `Dataset/Charging_Data.csv` — **441,077 rows × 24 columns** (encoding: `gb18030`, missing values: `0`)
  2. `Dataset/Time-of-use_Price.csv` — **7 rows × 2 columns** (encoding: `utf-8`, missing values: `0`)
  3. `Dataset/Weather_Data.csv` — **2,232 rows × 5 columns** (encoding: `gb18030`, missing values: `0`)

### 1.1 Attributes — `Charging_Data.csv` (`441,077 × 24`)

| Attribute | Description & Role |
|---|---|
| `UserID` | Anonymized EV user identifier |
| `Charging Post ID` | Unique charger/post identifier |
| `Location Information` | Station site category (e.g., `Tourist Attraction`) |
| `District Name` | Urban district name (e.g., `Nanhu`) |
| `Order creation time` | Timestamp when the charging order was created |
| `Transaction power/kwh` | Total electrical energy delivered in kWh (**primary regression target**) |
| `Electricity cost/Yuan` | Raw electricity energy charge in Yuan |
| `Service charge/Yuan` | Station operator service fee in Yuan |
| `Transaction Amount/Yuan` | Total billed transaction amount |
| `Actual Payment/Yuan` | Final settled payment amount |
| `Start Time` | Charging session start timestamp |
| `End Time` | Charging session end timestamp |
| `Payment time` | Payment settlement timestamp |
| `Temperature(℃)` | Ambient temperature during the session |
| `Relative Humidity(%)` | Relative humidity percentage |
| `Precipitation(mm)` | Rainfall/precipitation in millimeters |
| `end_cause` | Textual reason for session termination (e.g., `User stops charging`) |
| `is_full_charge` | Binary label (`0`/`1`): session ended at full charge |
| `is_user_stop` | Binary label (`0`/`1`): user manually stopped charging |
| `is_nonsystem_fault` | Binary label (`0`/`1`): non-system fault occurred |
| `is_system_issue` | Binary label (`0`/`1`): platform/system issue occurred |
| `is_EV_fault` | Binary label (`0`/`1`): vehicle-side fault occurred |
| `is_other_fault` | Binary label (`0`/`1`): other fault category |
| `is_abnormal` | Binary label (`0`/`1`): overall abnormal session indicator |

### 1.2 Attributes — `Time-of-use_Price.csv` (`7 × 2`) & `Weather_Data.csv` (`2,232 × 5`)

- **`Time-of-use_Price.csv`:**
  - `Time Period`: Daily tariff interval (e.g., `00:00-08:00`, `08:00-11:00`)
  - `Electricity Price(Yuan/kWh)`: Electricity unit price for that period
- **`Weather_Data.csv`:**
  - `District Name`, `Date`, `Relative Humidity(%)`, `Precipitation(mm)`, `Temperature(℃)`

### 1.3 How Dataset 1 Is Used
- **ML-Based Demand Forecasting (Module 7):** Trains and benchmarks XGBoost, Random Forest, LightGBM, Gradient Boosting, and Linear Regression to predict `Transaction power/kwh` using temporal features (`Start Time`, `Order creation time`), station/district metadata, and weather features.
- **Energy Optimization using Dynamic Programming (Module 5):** Supplies realistic Time-of-Use tariff schedules (`Time-of-use_Price.csv`) and session energy requirements to evaluate peak demand reduction and electricity cost savings.
- **Cloud Storage Optimization (Module 6):** Provides 441,077 real operational records to benchmark **Apache Parquet + Zstandard** lossless compression, ML-based access prediction, and hot (PostgreSQL) vs. archive (free-tier AWS S3 Standard) placement while keeping billing/payment columns lossless.
- **Billing & Fault Analytics (Modules 8 & 9):** Supports Time-of-Use cost validation and abnormal/fault session reporting (`is_EV_fault`, `is_system_issue`, `is_abnormal`).

---

## 2. Municipal Public Charging Data (Boulder, CO) — External Testing Dataset

- **Local Path:** `Datasets/City of Palo Alto Open Data Portal/City of Palo Alto Open Data Portal.csv` *(contains City of Boulder, CO public EV charging records)*
- **Shape:** **148,136 rows × 17 columns** (encoding: `utf-8`, missing values: `4` in `End_Date___Time`)

### 2.1 Attributes (`148,136 × 17`)

| Attribute | Description & Role |
|---|---|
| `Station_Name` | Public station name (e.g., `BOULDER / JUNCTION ST1`) |
| `Address`, `City`, `State_Province`, `Zip_Postal_Code` | Station physical address and location metadata |
| `Start_Date___Time`, `Start_Time_Zone` | Session start date/time and local timezone (e.g., `MDT`) |
| `End_Date___Time`, `End_Time_Zone` | Session end date/time and local timezone |
| `Total_Duration__hh_mm_ss_` | Total time vehicle remained plugged in (`hh:mm:ss`) |
| `Charging_Time__hh_mm_ss_` | Active charging duration (`hh:mm:ss`) |
| `Energy__kWh_` | Total energy delivered in kWh (**demand target**) |
| `GHG_Savings__kg_` | Estimated greenhouse gas savings in kg |
| `Gasoline_Savings__gallons_` | Estimated gasoline equivalent saved in gallons |
| `Port_Type` | Charger level/port type (e.g., `Level 2`) |
| `ObjectID`, `ObjectId2` | Record identifiers |

### 2.2 How Dataset 2 Is Used
- **Energy Optimization using Dynamic Programming (Module 5):** The difference between `Total_Duration__hh_mm_ss_` and `Charging_Time__hh_mm_ss_` reveals **parking slack** (idle time while plugged in). This allows the Dynamic Programming scheduler to shift charging power within a vehicle's stay window without delaying departure.
- **ML Demand Forecasting & Storage Benchmarks (Modules 6 & 7):** Used as an external real-world testing dataset to validate `Energy__kWh_` predictions and Parquet + Zstandard compression ratios.

---

## 3. Synthetic Stress-Test Dataset (Kaggle) — Strictly Separated

- **Local Path:** `Datasets/kaggle/dataset-3/ev_charging_dataset.csv`
- **Shape:** **8,354 rows × 27 columns** (encoding: `utf-8`, missing values: `0`)

### 3.1 Attributes (`8,354 × 27`)

| Group | Attributes |
|---|---|
| **Session & Vehicle** | `timestamp`, `station_id`, `location_type`, `vehicle_id`, `vehicle_type`, `arrival_time`, `charging_start_time`, `charging_end_time`, `waiting_time` |
| **Battery & Power** | `battery_capacity_kWh`, `initial_soc`, `final_soc`, `energy_consumed_kWh`, `charging_power_kW`, `charging_duration` |
| **Station & Grid Context** | `queue_length`, `station_load`, `electricity_price`, `renewable_energy_ratio`, `traffic_density`, `weather_condition`, `day_of_week`, `time_slot` |
| **Targets & Scheduling** | `charging_demand`, `assigned_charger_id`, `charging_priority` (`Low`, `Medium`, `High`), `optimization_reward` |

### 3.2 How Dataset 3 Is Used
- **Optimizer Stress Testing Only (Module 5):** Real-world public datasets rarely include per-vehicle `battery_capacity_kWh`, `initial_soc`, `final_soc`, `queue_length`, and `charging_priority`. This synthetic dataset is used **exclusively** to stress-test the Dynamic Programming scheduler and baselines (FCFS, Equal, Proportional, Priority) under congested multi-vehicle queue scenarios.
- **Strict Isolation:** Excluded from real-world ML forecasting accuracy claims.

---

## 4. Other Local Exploratory Datasets (Not Selected for Final Proposal)

Two additional Kaggle datasets exist locally in `Datasets/kaggle/` from initial exploratory analysis and were **not selected** for the final proposal:
- `Datasets/kaggle/dataset-1/ev_charging_patterns.csv` (`1,320 × 20`, 66 missing values in 3 columns) — excluded because 1,320 rows is too small compared to Datasets 1 and 2.
- `Datasets/kaggle/dataset-2/ev_charging_dataset.csv` (`64,945 × 28`) + `location_dataset.csv` (`31 × 4`) — excluded because it represents synthetic routing/fleet trajectories rather than station-level public charging logs.
