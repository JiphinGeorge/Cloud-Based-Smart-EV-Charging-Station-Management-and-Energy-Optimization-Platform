# Report F: Research Gaps and Proposed Methodology

> This report clearly distinguishes **findings directly observed in the reviewed papers** from **newly proposed VoltGrid design ideas**. No unverified novelty claims are made.

---

## 1. Common Limitations & Research Gaps Identified in Reviewed Literature

### A. Common Limitations Across Reviewed Papers
1. **Heavy Deep Learning / DRL Reliance in Recent Literature:** 8 of 45 unique papers (`#04, #05, #06, #12, #26, #38, #42, #44`) depend on LSTM/BiLSTM/CNN/DRL, requiring GPUs, large hyperparameter tuning, and black-box inference unsuitable for lightweight, explainable MCA cloud deployment.
2. **Disconnected Research Silos:** Energy optimization papers (`#03, #18, #25, #43, #45`) ignore the cloud storage cost of continuous telemetry/session logs, while cloud storage optimization (`#36`) ignores domain-specific EV operational semantics (immutable billing/audit records vs. compressible telemetry).
3. **Solver & Infrastructure Assumptions:** Several papers rely on commercial solvers like Gurobi/CPLEX/MATLAB (`#02, #07, #27, #41`) or proprietary tools like HOMER Pro / Excel Evolver (`#14, #20`), rather than open-source Python stacks (`CVXPY`/`PuLP`/`HiGHS`/`scipy`).

### B. Gaps in EV Charging Energy Optimization
- **Forecast-to-Optimization Integration Without DL:** Few papers pair **traditional ML forecasting (XGBoost/LightGBM/ARF)** directly with **demand-charge-aware MPC (#25)** and **tunable cost-vs-time MILP (#03)** inside one modular benchmark.
- **Unmet Demand & Fairness Trade-offs:** Many schedulers (`#01, #10`) assume deterministic arrivals or homogeneous EVs, whereas real stations face tight capacity limits where fairness, completion rate, and unmet energy must be tracked explicitly.

### C. Gaps in Cloud Storage Optimization
- **Omitted Migration & Early-Deletion Costs:** Paper `#36` (Sec. 6, p. 24) explicitly omits data migration and minimum-duration early-deletion penalties from its experiments.
- **No Compression / Columnar Pipeline:** Paper `#36` (Sec. 8, p. 27) leaves combining tiering with compression/deduplication as future work.
- **No Traditional ML Access Predictor Comparison:** Paper `#36` benchmarks only against static single-tier placement, not against Random Forest / XGBoost access predictors or LRU/LFU baselines.

---

## 2. Opportunities for Integrating Both Optimization Engines in VoltGrid

While **Energy Optimization** and **Cloud Storage Optimization** remain **independent, modular Python services**, VoltGrid connects them cleanly through the **Virtual EV Charging Simulator + Spring Boot Backend**:
1. The **Simulator + Energy Optimizer** generate realistic operational data (session events, 5-min/15-min power telemetry, optimization audit logs, invoices).
2. The **Cloud Storage Optimizer** consumes these real/simulated records, applies **lossless Parquet+Zstandard compression** to non-active telemetry, and runs **cost-aware 4-tier placement** across PostgreSQL + AWS S3 classes.
3. Both engines expose standardized **benchmarking endpoints** so the React dashboard displays side-by-side experimental metrics (Energy: peak kW, cost, completion rate; Storage: GB saved, compression ratio, projected AWS $/mo, retrieval latency).

---

## 3. Feasible Research Contributions for an MCA Main Project

1. **Modular Non-DL Energy Optimization Benchmark:** Compare **Adaptive Random Forest + Convex MPC** (adapted from `#18`), **Demand-Charge Block MPC** (`#25`), and **Eco/Fast MT-MILP** (`#03`) against **4 standard baselines** on **real Caltech ACN data** and **synthetic simulator stress scenarios** (keeping real vs. synthetic evaluations strictly separated).
2. **Extended 4-Tier Cloud Storage Engine:** Implement Khan et al.'s (`#36`) RB & Bayesian GT tiering in Python **augmented with (a) AWS S3 migration + early-deletion penalties, (b) Parquet + Zstandard lossless compression, and (c) Random Forest/XGBoost access-frequency prediction**, benchmarked against all-Hot PostgreSQL/S3-Standard, LRU/LFU, and raw RB/GT.
3. **Unified Cloud Platform Integration:** End-to-end Spring Boot + FastAPI + React + Android + AWS deployment demonstrating that intelligent energy and storage optimization can coexist in a single cost-effective cloud architecture.

---

## 4. Recommended Baselines, Metrics, Datasets & Experimental Scenarios

- **Demand Forecasting (Traditional ML only):**
  - *Models:* Linear Regression (baseline), Random Forest, Gradient Boosting, XGBoost, LightGBM.
  - *Metrics:* MAE, RMSE, $R^2$, MAPE (where non-zero).
- **Energy Optimization:**
  - *Baselines:* FCFS, Equal Power Allocation, Proportional Power Allocation, Priority-Based (`ψ` flexibility index from `#43`).
  - *Metrics:* Peak demand (kW), Peak reduction (%), Total electricity cost ($), Avg completion time (h), Charging completion rate (%), Unmet energy (kWh), Capacity violations (must be 0), Execution time (s).
- **Cloud Storage Optimization:**
  - *Baselines:* All-Hot (PostgreSQL / S3 Standard), Static Lifecycle (30/90-day age rule), LRU/LFU, Base RB & GT (`#36`).
  - *Metrics:* Storage size (GB), Reduction (%), Compression ratio, Projected AWS cost ($/mo), Retrieval latency (ms), Migration overhead ($), Data integrity (checksum/row-count 100%).
- **Datasets (Strictly Separated):**
  - *Real-World:* Caltech **ACN-Data** (sessions/kWh), **Mendeley Prosumer EV dataset** (`10.17632/b9njb3zkx4.1`), public TOU tariffs.
  - *Synthetic (Simulator):* High-congestion scenarios (e.g., 100 kW station cap vs. 150 kW requested), simulated charger faults, and multi-month simulated storage access logs.
