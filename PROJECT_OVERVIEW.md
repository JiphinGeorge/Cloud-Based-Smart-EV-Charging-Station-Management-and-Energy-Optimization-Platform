# Cloud-Based Smart EV Charging Station Management and Energy Optimization Platform — Living Project Specification

> **Status:** Research & Planning Complete (Ready for Phase 2: System Design)  
> **Last Updated:** 2026-12-11  
> *This is a living document and will be updated incrementally as requirements, architecture, datasets, and experimental results evolve.*

---

## 1. Project Identity

- **Project Title:** Cloud-based Smart EV Charging Station Management and Energy Optimization Platform
- **Project Type:** MCA Main Project (Individual)
- **Domain:** Cloud Computing, Traditional Machine Learning, Energy Optimization, and Enterprise Application Development
- **Primary Research Components:**
  1. **Intelligent Energy Optimization Engine** (Module 7)
  2. **Cloud Storage Optimization Engine** (Module 8)

---

## 2. Project Overview & Problem Statement

the proposed platform is a centralized, cloud-based platform for managing EV charging stations, reservations, charging sessions, billing, fault/maintenance workflows, demand forecasting, intelligent power allocation, and cloud storage tiering. All charging operations are software-based — **no physical EV chargers, IoT devices, sensors, or microcontrollers are required**.

### Key Problems Addressed
- Uncontrolled simultaneous EV charging creates peak electricity demand spikes and high demand charges.
- Static/equal power allocation wastes station capacity and increases charging delays and costs.
- Operators lack traditional ML-based demand forecasts to anticipate future station load.
- EV owners face uncertainty over charger availability and estimated completion time/cost.
- Continuous session, telemetry, and audit logs drive up cloud storage costs if stored unoptimized in hot tiers.

---

## 3. Mandatory Constraints

- **No Deep Learning, Neural Networks, or Deep Reinforcement Learning** (only traditional ML such as XGBoost, Random Forest, LightGBM, Gradient Boosting, Linear Regression, K-Means, and tabular/mathematical/metaheuristic optimization).
- **No IoT devices, physical EV hardware, sensors, microcontrollers, MQTT, or mandatory OCPP hardware integration.**
- **Journal papers only (2022 or later)** for primary academic references (no conference papers, preprints, or unverified manuscripts).
- **Real-world datasets and synthetic simulation data must be kept strictly separated** during training and evaluation.
- **Lossless protection:** Critical billing records, audit logs, security events, and core session records must never be subjected to lossy data reduction.
- **Peak demand reduction, electricity cost reduction, and total energy consumption** must be tracked as distinct metrics.
- **Feasible for an individual MCA student** with budget-conscious AWS cloud deployment.

---

## 4. System Users & Roles

1. **EV Owner:** Register/login, manage vehicles, discover stations on map, check availability, reserve/cancel slots, start/stop software-managed charging sessions, track SOC/cost/ETA, view history, invoices, and notifications.
2. **Charging Station Operator:** Manage assigned stations and virtual chargers, configure station capacity and TOU tariffs, monitor active sessions and optimized power allocation, manage faults/maintenance, and view revenue & energy analytics.
3. **Platform Administrator:** Manage users/operators, approve stations, monitor platform-wide operations, configure policies, monitor energy & storage optimization metrics, and inspect audit logs/reports.
4. **Maintenance Staff:** Dedicated dashboard for assigned stations, fault notifications, ticket acceptance/status updates, preventive maintenance, repair logging, charger restoration requests, and completion reports (no access to tariffs, billing, or optimization policies).

---

## 5. System Modules (Finalized 10-Module Scope — Verified 11/12/2026)

| # | Module | Status | Core Responsibility |
|---:|---|---|---|
| **1** | **Authentication and User Management** | Finalized | Registration, login, JWT auth, role-based access control (Administrator, Station Operator, EV Owner, Maintenance Staff), profile management, and audit logging |
| **2** | **Charging Station Management** | Finalized | Station registration, location, charger/connector setup, capacity limits, TOU tariffs, status |
| **3** | **Station Discovery and Reservation** | Finalized | Map discovery, search/filter, availability check, slot booking/cancellation, ETA, conflict prevention |
| **4** | **Charging Session Management** | Finalized | Session lifecycle (init, auth, start/stop, pause/resume), dynamic power updates, SOC/kWh/ETA, history |
| **5** | **Machine Learning Based Demand Forecasting** | Finalized | Traditional ML (XGBoost, Random Forest, LightGBM, Gradient Boosting, Linear Regression baseline); MAE, RMSE, $R^2$, MAPE |
| **6** | **Energy Optimization** *(Mathematical Optimization)* | **Research #1** | Mathematical optimization-based power scheduling (evaluating Dynamic Programming, LP, and MILP) respecting station capacity; benchmarked vs. FCFS, Equal, Proportional, and Priority baselines |
| **7** | **Cloud Storage Optimization** | **Research #2** | Parquet + Zstandard compression, safe data reduction, ML access prediction, 4-tier placement (PostgreSQL + AWS S3) |
| **8** | **Billing and Payment Management** | Finalized | Energy/TOU billing, cost estimation, invoice generation, simulated payments, transaction & revenue reports |
| **9** | **Analytics and Monitoring** | Finalized | Dashboards for sessions, energy, peak demand, utilization, revenue, forecasts, optimized vs. baseline, storage savings |
| **10** | **Notification Management** | Finalized | Alerts for reservations, session start/stop, availability changes, and billing updates |

---

## 6. Research Foundation & Selected Algorithms

All papers below are verified **2022–2026 peer-reviewed journal papers** organized in `Research_Papers/`:

### A. Energy Optimization (`01_Energy_Optimization/` — 3 Papers)
1. **Adaptive Random Forest + Convex MPC** (*IEEE TAI*, 2024, `10.1109/TAI.2024.3404913`) — Learns station dynamics via tree ensembles with linear leaf models and solves convex QP MPC on 8 GB RAM CPU.
2. **Chained MC-LP + Minimum-Time MILP** (*IJEPES*, 2025, `10.1016/j.ijepes.2025.111293`) — Fast (<1 s/day) exact scheduling offering a tunable cost-vs-charging-time ("Eco vs. Fast") trade-off.
3. **Block Model Predictive Control (BMPC)** (*IEEE TASE*, 2024, `10.1109/TASE.2023.3260804`) — Tracks running peak demand over measurement blocks to minimize commercial monthly demand charges.

### B. Cloud Storage Optimization (`02_Cloud_Storage_Optimization/` — 1 Paper; 2-Paper Gap Noted)
4. **4-Tier Rule-Based & Bayesian Game Theory Classification** (*Computing*, Springer, 2024, `10.1007/s00607-024-01281-2`) — Maps objects to 4 tiers (**Premium, Hot, Cold, Archive**) with 32%–33% cost reduction.
   - **the proposed platform Extension:** Resolve the paper's open gaps by adding **AWS S3 migration & early-deletion penalties**, **Apache Parquet + Zstandard lossless compression**, **Random Forest/XGBoost access prediction**, and **immutable protection for billing/audit records**.
   - *Note:* 2 additional 2022+ Cloud Storage Optimization journal papers should be added to complete the 3-paper Category B quota.

### C. Demand Prediction & Open Dataset (`06_predication/` — 3 Papers)
5. **ANOVA + XGBoost Benchmark** (*J. Supercomputing*, Springer, 2025, `10.1007/s11227-025-06975-8`) — Proves **ANOVA + XGBoost** ($R^2 = 96.83\%$, 2.08 s training) outperforms LSTM, Bi-LSTM, GRU, CNN, and SARIMAX.
6. **Tree Ensembles Probabilistic Forecasting** (*Energy Informatics*, Springer, 2024, `10.1186/s42162-024-00319-1`) — Proves **Random Forest, AdaBoost, Bagging, and Gradient Boosting** beat deep learning across site-to-grid aggregation levels.
7. **High-Resolution 441k-Session Dataset** (*Scientific Data*, Nature Portfolio, 2025, `10.1038/s41597-025-04982-1`) — Open 2-year dataset with TOU prices, weather, and fault codes.

### D. Overall Platform Architecture & Operations (`03_Overall_Project/` — 4 Papers)
8. **Decoupled SCSP–CPO Architecture via OCPI** (*Energies*, 2024, `10.3390/en17122873`)
9. **Two-Layer MPC + Dynamic Charging Point Reconfiguration** (*SEGAN*, 2024, `10.1016/j.segan.2024.101531`)
10. **Real-Time Deviation Management via EV Flexibility & IEX Market** (*J. Energy Storage*, 2024, `10.1016/j.est.2024.112719`)
11. **TSM-NSGA-III Dynamic Pricing & Multi-Stakeholder Scheduling** (*JACIII*, 2026, `10.20965/jaciii.2026.p1209`)

---

## 7. Selected Datasets (`Datasets/`)

| Priority | Dataset | Source | Rows × Cols | Type | the proposed platform Usage |
|---:|---|---|---|---|---|
| **1** | `High-Resolution EV Charging Dataset.zip` | Figshare / *Scientific Data* (2025) | **441,077 × 24** (+ TOU & Weather) | **Real** | Demand Forecasting, Cloud Storage (441k rows), TOU Billing, Fault Analytics |
| **2** | `City of Palo Alto Open Data Portal.csv` | City of Boulder Open Data (CO, USA) | **148,136 × 17** | **Real** | Demand Forecasting, Energy Opt. (plug-in vs. charge slack), Cloud Storage |
| **3** | `kaggle/dataset-3/ev_charging_dataset.csv` | Kaggle | **8,354 × 27** | **Synthetic** | Synthetic Energy Opt. queue/priority/renewable stress tests only |
| **4** | `kaggle/dataset-2/ev_charging_dataset.csv` | Kaggle | **64,945 × 28** | **Synthetic** | Optional 65k-row storage compression/tiering volume test |
| **5** | `kaggle/dataset-1/ev_charging_patterns.csv` | Kaggle | 1,320 × 20 | Synthetic | **Excluded** (<5,000 rows & physical inconsistencies) |

---

## 8. Technology Stack & Architecture

- **Mobile App (EV Owners):** Android Studio, Kotlin (Jetpack Compose / XML), Retrofit, OpenStreetMap / Google Maps
- **Web Dashboard (Operators, Admins, Maintenance):** React, TypeScript, Tailwind CSS, Recharts / Chart.js
- **Backend API (Modular Monolith):** Java, Spring Boot, Spring Security (JWT + 4-role RBAC), Spring Data JPA, WebSocket/SSE
- **ML & Optimization Microservice:** Python, FastAPI, Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, SciPy, PuLP / Pyomo / CVXPY (`HiGHS`/`OSQP`), PyArrow, Zstandard
- **Data & Cloud (AWS):** PostgreSQL (Hot operational tier), Amazon S3 Standard / Standard-IA / Glacier (Warm & Cold tiers), AWS EC2, IAM, CloudWatch, Docker & Docker Compose, GitHub Actions

---

## 9. Change Log

- **2026-12-11:** Completed 49-paper literature screening, removed conference/irrelevant/bottom-20 papers, selected 11 eligible journal papers (including 3 Demand Prediction/Dataset papers), profiled 5 datasets in `Datasets/`, and marked **Module 4 (Virtual EV Charging Station Simulator)** as **Optional**.
- **2026-12-11 (Finalized Modules):** Updated project scope to the **10 finalized modules** (removing the Virtual Simulator and standalone Maintenance/Fault module from the main list, and updating Module 6 to **Energy Optimization** *(Mathematical Optimization)*).
