# Report D: Energy Optimization Comparative Analysis

## 1. Side-by-Side Comparison of Top 3 Energy Optimization Papers

| Dimension | Rank 1: Rani & Lal Priya (2024) — **ARF + Convex DMPC** | Rank 2: Gómez-Quiles et al. (2025) — **MC-LP + MT-MILP** | Rank 3: Yang et al. (2024) — **Block MPC (BMPC)** |
|---|---|---|---|
| **Algorithms** | Adaptive Random Forest (ARF) with affine leaf models + Convex QP MPC | Chained Linear Programming (MC-LP) + Minimum-Time MILP (MT-MILP) | Block Model Predictive Control (MILP/LP over $\ell$-step blocks) |
| **Optimization Objectives** | Minimize total operating cost (grid import − PV export + unmet demand penalty) & maximize PV self-consumption | (1) Minimize net electricity cost; (2) Minimize contiguous EV connection/charging time within cost cap $X$ | Maximize net operator profit (charging revenue − energy cost − monthly peak demand charge − non-completion penalty) |
| **Computational Complexity** | Offline RF training ~3 h; **Online ≤3.6 s/step** (>50 EVs) on 8 GB RAM CPU | **0.65–0.82 s/day** (1-h res) / ~10.7 s (15-min res); exact global optimum | **0.66 s** ($\ell=1$) to **0.86 s** ($\ell=3$) per block solve |
| **Dynamic Adaptability** | **High** — Adaptive Variance Threshold (AVT) detects concept drift & retrains trees | **Moderate** — Deterministic day-ahead; adaptable via rolling re-solve | **High** — Rolling block updates; tested under 10%–20% reservation errors |
| **Charging Constraints** | Battery SOC bounds, grid limit (300 kW), charger limit (7.2 kW), departure energy | EV energy requirement, charger max power, BESS/grid limits, contiguous window | Charger power limits, station transformer cap, departure deadlines, measurement window |
| **Peak Load Reduction** | Enforces 300 kW grid limit; shifts load to PV & off-peak TOU | Enforces 6 kW import limit; note shorter window ($X>1$) can slightly raise peak if uncapped | **Primary focus:** Explicitly caps/penalizes peak 15-min demand charge ($\phi_t$) |
| **Electricity Cost Reduction** | **−4.1%** vs. physics MPC; **−12%** vs. FCFS; **−4%** vs. ANN-MPC | **−42%** vs. No HEMS (€385 vs. €663.5/yr) | **+8%** reward vs. 2nd-best; **+12%** vs. MPC-w/o & LLF-LD (even at 80% accuracy) |
| **Charging Efficiency / QoS** | **−60% missed services** vs. physics MPC (2 vs. 5) | Cuts daily charging time **5.02 h → 2.79 h** (~44% faster than pure min-cost) | Minimizes non-completion penalties; near-optimal reward gap (2.09%–5.07% at 10% error) |
| **Convergence Performance** | Convex QP at every step guarantees global optimum within leaf model | Exact LP/MILP branch-and-cut; 100% matched exhaustive search | Exact MILP/LP per block; optimality proven for clustered/sparse arrivals |
| **Implementation Feasibility** | **High** — `scikit-learn`/`River` + `CVXPY` in Python on 8 GB RAM | **Very High** — `PuLP` / `scipy.optimize.milp` (open-source, <150 LOC) | **High** — `Pyomo` / `CVXPY` + `HiGHS`/`CBC` in Python |
| **Research Extensions** | Replace H₂ subsystem with multi-station coordination; add peak demand charge | Extend from 1-EV prosumer to multi-EV station (Sec. 4) with station peak cap | Integrate ML-predicted initial peak threshold $\psi^*_\xi$ + PV/BESS |

---

## 2. Recommended Energy Optimization Methodology for VoltGrid

**Recommended Core Architecture: Hybrid Ensemble-ML + Rolling Convex/MILP Optimization** (synthesizing **Rank 1 [ARF + Convex MPC]** with **Rank 2 [MT-MILP Eco/Fast mode]** and **Rank 3 [BMPC Demand-Charge Peak State]**):

1. **Demand Forecasting Layer (Traditional ML):** Use **XGBoost / LightGBM / Random Forest (ARF)** to predict upcoming station charging demand and arrival load (zero Deep Learning).
2. **Core Power Allocation Engine (Modular Interface):**
   - **Primary Recommended Solver:** **Data-Driven Convex MPC / MILP** (adapted from Paper #18 without the hydrogen subsystem, augmented with Paper #25's running peak-demand state $\phi_t$ and Paper #03's optional "Fast vs. Eco" time-minimization trade-off $X$).
   - **Required Baselines for Benchmarking:** `FCFS`, `Equal Power Allocation`, `Proportional Power Allocation`, and `Priority-Based (Flexibility Index ψ)` (Paper #43).

### Why This Is Preferable to Pure Metaheuristics (e.g., GA / PSO / NSGA-III)
- **Guaranteed Feasibility & Speed:** Convex QP / MILP (`HiGHS` / `OSQP` via `CVXPY`/`PuLP`) solves in **<1–3.6 seconds** per tick with **zero capacity violations**, whereas metaheuristics (e.g., Paper #24's 66 min or Paper #37's 537 s) can violate constraints or stall on real-time API calls.
- **Direct Synergy with ML Forecasting:** Paper #18 proves traditional tree ensembles feed directly into convex MPC on real **Caltech ACN** data on an 8 GB RAM CPU.
- **Clear Multi-Objective Separation:** Separately measures **peak demand (kW)**, **electricity cost ($)**, **unmet energy (kWh)**, and **average completion time (h)**.
