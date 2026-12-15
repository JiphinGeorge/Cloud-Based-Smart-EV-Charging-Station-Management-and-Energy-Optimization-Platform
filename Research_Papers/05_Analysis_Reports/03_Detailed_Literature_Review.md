# Report C: Detailed Literature Review of Shortlisted Papers

> This report provides a detailed technical review of the **8 eligible shortlisted papers** (3 Category A, 1 Category B [noting the 2-paper dataset shortage], and 4 Category C), written for MCA project guide discussions and literature review presentations.

---

## Rank 1 (Cat A): Data-Driven Model Predictive Control for Hybrid Charging Stations Using Ensemble Learning

- **Bibliographic Information:** G. S. Asha Rani, P. S. Lal Priya (2024). *IEEE Transactions on Artificial Intelligence*, Vol. 5, No. 10, pp. 5304–5313. Publisher: IEEE. DOI: `10.1109/TAI.2024.3404913`. Original file: `Data-Driven_Model_Predictive_Control_for_Hybrid_Charging_Stations_Using_Ensemble_Learning.pdf`.
- **Research Summary:** Proposes a Data-Driven Model Predictive Control (DMPC) framework for a hybrid PV + Battery + Hydrogen + Grid EV charging station using **Adaptive Random Forest (ARF)** ensemble learning with affine linear leaf models and convex quadratic MPC, achieving lower operating costs and fewer missed charging deadlines than physics-based MPC, ANN-MPC, and FCFS without any Deep Learning.
- **Problem Addressed:** Physics-based MPC requires exact mathematical models of station dynamics and degrades when PV generation or EV arrival demand shifts unexpectedly (concept drift).
- **Proposed Methodology:** Splits state/input features into non-manipulated disturbances (EV demand, PV, TOU tariff) and manipulated controls (grid power, battery/FC power). Trains Random Forest regression trees offline, fitting an affine linear model in every leaf node. At runtime (every 30 min), active leaves are queried and averaged to form a convex QP MPC problem solved with a slack variable for recursive feasibility. An Adaptive Variance Threshold (AVT) monitors prediction error variance and triggers forgetful-weighted retraining on drift.
- **Algorithm Explanation (for MCA Defense):** Instead of a neural network black box, a Random Forest partitions operating conditions into regions (leaves), and inside each region a simple linear equation predicts next-step station state as a function of control power. Because the leaf model is linear, the online scheduler becomes a fast **convex quadratic program** guaranteed to find a global optimum in seconds.
- **Dataset & Experimental Setup:** Real **Caltech ACN** EV charging dataset (67 case-study requests; 300 24-h runs for training, 65 days for testing at 30-min steps) + PV forecast data; TOU tariff ($0.10–$0.23/kWh). Hardware: Intel i7 (4.40 GHz), **8 GB RAM** CPU.
- **Evaluation Metrics:** Forecasting: RMSE, $R^2$. Scheduling: Total operating cost ($), Missing service count (unmet EV demand), CPU execution time.
- **Key Results (Tables III–VI, pp. 7–9):**
  - 1-step forecasting: ARF **RMSE 0.27, $R^2$ 0.82** vs. RF (0.32, 0.69), LSBoost (0.38, 0.62), RT (0.48, 0.53).
  - 7-day operation: DMPC **$3,497 (2 missed)** vs. physics MPC **$3,645 (5 missed)** (−4.1% cost, −60% missed).
  - Cloudy week: DMPC **$1,902** vs. ANN-MPC **$1,978** (−4%) vs. FCFS **$2,161** (−12%).
  - Online inference: **≤3.6 s/step** for >50 EVs (~25 s for 7-day sim).
- **Advantages & Limitations:** *Advantages:* Zero DL, runs on 8 GB RAM CPU, uses real ACN data, handles concept drift. *Limitations:* Offline training takes ~3 h; includes hydrogen fuel cell subsystem unnecessary for standard EVCS; single-station scope.
- **Research Gaps:** Multi-station cloud coordination, storage cost of telemetry logs, and open-source Python benchmarking.
- **Relevance & Adaptation to VoltGrid:** **Core candidate for VoltGrid's ML + Energy Optimization pipeline.** Drop the hydrogen subsystem (keep Grid + Optional PV/BESS + EV ports) and expose ARF+Convex MPC via FastAPI.
- **Justification for Ranking (#1, 89/100):** Highest combined alignment with VoltGrid's mandatory constraints (no DL, traditional ML + optimization, real ACN data, low compute).

---

## Rank 2 (Cat A): Minimum-time MILP-based EV charging scheduling for prosumers

- **Bibliographic Information:** C. Gómez-Quiles, P. Paramo-Balsa, J. Riquelme-Santos, A. Gómez-Expósito (2025). *International Journal of Electrical Power and Energy Systems*, Vol. 172, 111293. Publisher: Elsevier. DOI: `10.1016/j.ijepes.2025.111293`. Original file: `1-s2.0-S0142061525008415-main.pdf`.
- **Research Summary:** Chains a Minimum-Cost Linear Program (MC-LP) with a Minimum-Time Mixed-Integer Linear Program (MT-MILP) so users can trade a small, bounded cost increase ($X$) for dramatically shorter EV charging/plug-in times.
- **Problem Addressed:** Pure cost-minimization schedulers stretch EV charging across all low-tariff hours, keeping the vehicle/charger occupied far longer than necessary.
- **Proposed Methodology:** Step 1 solves **MC-LP** (binary-free LP) to find the absolute minimum daily electricity cost $Cost_{opt}$. Step 2 solves **MT-MILP** using two monotonic binary vectors $c, d \in \{0,1\}^n$ to minimize the contiguous connection window length subject to $\text{Cost} \le X \cdot Cost_{opt}$.
- **Algorithm Explanation:** Rather than letting an optimizer charge at 1 kW for 6 hours, MT-MILP lets the operator or EV owner pick a budget factor (e.g., $X=1.10$, meaning "at most 10% above minimum cost") and packs charging into the shortest contiguous window.
- **Dataset & Experimental Setup:** Full **1-year real-world dataset** (openly available on Mendeley Data `10.17632/b9njb3zkx4.1`): real 4-person household smart meter, PVGIS Seville 7 kWp PV, 2024 Spanish PVPC hourly prices, Weibull EV distances (50 kWh battery, 7.4 kW charger). Verified against exhaustive brute-force search.
- **Evaluation Metrics:** Annual electricity cost (€), annual savings (€), average daily EV charging time (h), solve time (s/day).
- **Key Results (Tables 8–11, pp. 9–11):**
  - 09–17 h window (BESS+PV): No HEMS **€663.5 / 2.87 h**; MC-LP **€371.8 / 5.02 h**; MT-MILP ($X=1.50$) **€385.0 / 2.79 h** (−42% cost vs. No HEMS, ~half the charging time of MC-LP).
  - Solve time: **0.65–0.82 s/day** (1-h resolution); matched brute-force optimal solution 100%.
- **Advantages & Limitations:** *Advantages:* Open real 1-year dataset, exact global optimum, sub-second solve time, Section 4 explicitly shows multi-EV public station extension. *Limitations:* Primary model is single-EV residential; assumes perfect day-ahead PV/load forecasts; no V2G.
- **Research Gaps:** Multi-EV station capacity contention under forecast errors.
- **Relevance & Adaptation to VoltGrid:** Ideal for VoltGrid's **"Eco vs. Fast" charging mode** in the Energy Optimization engine using Python `PuLP`/`scipy.optimize.milp`.
- **Justification for Ranking (#2, 86/100):** Most mathematically clean, fast, and reproducible exact LP/MILP formulation in the collection.

---

## Rank 3 (Cat A): EV Charging Scheduling Under Demand Charge: A Block Model Predictive Control Approach

- **Bibliographic Information:** L. Yang, X. Geng, X. Guan, L. Tong (2024). *IEEE Transactions on Automation Science and Engineering*, Vol. 21, No. 2, pp. 2125–2138. Publisher: IEEE. DOI: `10.1109/TASE.2023.3260804`. Original file: `EV_Charging_Scheduling_Under_Demand_Charge_A_Block_Model_Predictive_Control_Approach.pdf`.
- **Research Summary:** Proposes Block Model Predictive Control (BMPC) to schedule stochastic EV arrivals at commercial stations billed under monthly peak **demand charges**, decomposing the terminal peak penalty into block-level stage costs.
- **Problem Addressed:** Commercial stations pay a heavy monthly demand charge based on the single highest 15-minute average power draw, creating a timescale mismatch between 5-minute control decisions and end-of-month billing.
- **Proposed Methodology:** Tracks a running peak state $\phi_t$ across $\ell$-interval measurement windows and executes rolling-horizon optimization over blocks of $\ell$ steps, solving an integer/linear program at each block boundary.
- **Algorithm Explanation:** Standard MPC only looks ahead a few hours and either ignores the monthly peak or acts too conservatively. BMPC tracks the highest peak seen so far in the billing cycle and schedules EVs around that ceiling without starving urgent deadlines.
- **Dataset & Experimental Setup:** Real **Caltech ACN** testbed traces (30 trajectories, 5-min control / 15-min demand-charge window). Baselines: MPC-scaled, EMPC, MPC-w/o demand charge, LLF-LD. Tested under perfect forecasts and 10%–20% reservation errors.
- **Evaluation Metrics:** Total operator reward gap to offline optimum (%), demand charge gap (%), solve time (s).
- **Key Results (Sec. I & IV.C–D, pp. 3, 8–10):**
  - Achieves **+8%** total reward over 2nd-best method under stochastic arrivals and **+12%** over MPC-w/o and LLF-LD even at **80% forecast accuracy** (20% error).
  - Under 10% forecast error: **2.09%–5.07%** reward gap to offline optimum.
  - Solve time: **0.66 s** ($\ell=1$) and **0.86 s** ($\ell=3$).
- **Advantages & Limitations:** *Advantages:* Directly targets peak demand charges (a core VoltGrid objective), sub-second runtime, real ACN data, handles reservation inaccuracies. *Limitations:* Ignores on-site PV/BESS; relies on initial peak threshold estimate $\psi^*_\xi$.
- **Research Gaps:** Integrating BMPC with ML-predicted initial peak thresholds $\psi^*_\xi$ and PV/BESS.
- **Relevance & Adaptation to VoltGrid:** Directly powers VoltGrid's **peak-demand-charge-aware station scheduler** in Python.
- **Justification for Ranking (#3, 84/100):** Strongest dedicated peak-demand-charge optimization paper on real ACN data.

---

## Rank 4 (Cat B — Only Eligible Paper): Cloud storage tier optimization through storage object classification

- **Bibliographic Information:** A. Q. Khan, M. Matskin, R. Prodan, C. Bussler, D. Roman, A. Soylu (2024). *Computing*, Vol. 106, pp. 3389–3418. Publisher: Springer. DOI: `10.1007/s00607-024-01281-2`. Original file: `s00607-024-01281-2.pdf`.
- **Research Summary:** Proposes two lightweight, platform-independent algorithms—**Rule-Based (RB)** weighted logarithmic scoring and **Bayesian Game Theory (GT)** iterative expected-cost minimization—to classify cloud storage objects across 4 real tiers (Premium, Hot, Cold, Archive).
- **Problem Addressed:** Storing all application/telemetry data in a single hot cloud tier wastes budget, while blindly moving active files to archive tiers triggers high retrieval and GET/PUT fees.
- **Proposed Methodology:** Models total object cost $C(i)_x = CS_x + CNW_x + CT_x + CR_x$ (storage + network egress + GET/PUT ops + retrieval).
  - **RB:** Computes $\lambda = W_z\log_{10}(Z) + W_f\log_{10}(F) + W_a\cdot A'$ and thresholds into 4 tiers.
  - **GT:** Maintains an $N\times 4$ Cost Matrix and Probability Matrix, iteratively updating tier beliefs via $P(i,j) = \exp(-\sum|CM(i,j)-ETC(j)|)$ to assign each object to its minimum expected-cost tier.
- **Algorithm Explanation:** Every EV session log or telemetry bundle is scored by its size, access frequency, and age. RB classifies in milliseconds using tunable weights; GT automatically learns tier probabilities from cost feedback without manual weight tuning.
- **Dataset & Experimental Setup:** Real **Google Cloud Storage** pricing (May 2023, `europe-central2`). Exp 1: 14,321 objects (871 days, 2.9M GETs, 1–67 TB variants). Exp 2: 149,603 objects (6.14 TB, 90-day train / 90-day test dynamic access). Baselines: all-Premium, all-Hot, all-Cold, all-Archive.
- **Evaluation Metrics:** Total storage cost ($), cost reduction (%) vs. Premium tier, execution time (ms / s).
- **Key Results (Sec. 4.1.4–5, pp. 19–23):**
  - Exp 1 (Var 1): Premium **$694.35** → RB **$473.39 (−32%)**, GT **$469.00 (−33%)**; overall **30%–35%** savings across evaluations.
  - RB runs in **milliseconds**; GT scales modestly in seconds for tens of thousands of objects.
- **Advantages & Limitations:** *Advantages:* Zero DL/IoT, 4 real cloud tiers, ms-level compute, platform-independent. *Limitations (Sec. 6 & 8, pp. 24–27):* **Excludes data migration & early-deletion fees** (Eq. 9 omitted in experiments), **no compression/deduplication**, no real cloud API integration, no ML/LRU/LFU baselines.
- **Research Gaps:** Adding migration/early-deletion penalties, Parquet/Zstandard compression, and AWS S3 (Standard / Standard-IA / Glacier) integration.
- **Relevance & Adaptation to VoltGrid:** **Foundation for VoltGrid's Cloud Storage Optimization Engine**, directly resolving the paper's stated limitations as our MCA research contribution.
- **Justification for Ranking (#4, 88/100):** Only eligible Category B paper in workspace; exceptionally clean, practical, and extensible.

---

## Rank 5 (Cat C): Electrical Vehicle Smart Charging Using the Open Charge Point Interface (OCPI) Protocol

- **Bibliographic Information:** S. Guillemin, R. Choulet, G. Guyot, S. Hing (2024). *Energies*, Vol. 17, 2873. Publisher: MDPI. DOI: `10.3390/en17122873`. Original file: `energies-17-02873.pdf`.
- **Research Summary:** Separates the **Smart Charging Service Provider (SCSP / EMS)** from the **Charge Point Operator (CPO)** using the **OCPI** protocol, building a software digital twin of electrical constraints, user preferences, and energy forecasts.
- **Problem Addressed:** Tightly coupling optimization logic inside closed CPO/OCPP backends prevents modular testing and deployment of smart charging algorithms.
- **Proposed Methodology:** Implements an OCPI-based SCSP backend with: (1) electrical topology/breaker constraint graph, (2) session/user-preference UI (arrival SOC, departure time), (3) PV/tariff forecast ingestion, and (4) event-triggered optimization on session start/stop.
- **Dataset & Experimental Setup:** Two real deployments: CEA-INES office (12 connectors, PV) and Barcelona municipal car park (5 × 3.7 kW CPs); **>10,000 smart charging sessions** over 12 months.
- **Evaluation Metrics:** PV self-production ratio (%), operational session completion.
- **Key Results (Sec. 3.2, p. 12 & Conclusion, p. 14):** Increased PV self-production ratio to **56% on average** and up to **95%** on high-PV days across >10,000 sessions.
- **Advantages & Limitations:** *Advantages:* Proven cloud/backend separation of concerns, zero DL, matches VoltGrid's Spring Boot + Python FastAPI split. *Limitations:* Optimization internals not detailed; no algorithmic benchmark table.
- **Relevance & Adaptation to VoltGrid:** Directly guides VoltGrid's **system architecture, REST event triggers, and electrical constraint graph**.
- **Justification for Ranking (#5, 83/100):** Best architectural blueprint for a decoupled cloud EVCS management platform.

---

## Rank 6 (Cat C): Two-layer optimization approach for Electric Vehicle Charging Station with dynamic reconfiguration of charging points

- **Bibliographic Information:** R. Ramaschi, S. Polimeni, A. Cabrera-Tobar, S. Leva (2024). *Sustainable Energy, Grids and Networks*, Vol. 40, 101531. Publisher: Elsevier. DOI: `10.1016/j.segan.2024.101531`. Original file: `1-s2.0-S2352467724002601-main.pdf`.
- **Research Summary:** Combines a day-ahead (DA) 30-min scheduling layer for Grid + PV + BESS with a real-time MPC layer that dynamically reconfigures converter power across Charging Points (CPs) per Charging Column (CC).
- **Problem Addressed:** Static charger power ratings waste converter capacity when some ports are idle or near full SOC while others need fast charging.
- **Proposed Methodology:** Layer 1 schedules BESS SOC and grid exchange from forecasts; Layer 2 (MPC) adjusts BESS/grid dispatch in real time and switches DC/DC converter modules between paired CPs based on remaining charging time.
- **Dataset & Experimental Setup:** Fast CS (200 kWp PV, 300 kW grid, 466 kWh BESS, 4 CCs × 2 CPs = 8 × 50/100 kW CPs) tested on sunny/cloudy days under low/high EV & PV forecast errors. Baselines: Rule-Based (RB), DA+RB.
- **Evaluation Metrics:** Profit variation vs. RB (%), EVs satisfied (%), CP occupation rate (%), shifted demand (kWh).
- **Key Results (Table 5, p. 15; Sec. 6.6, p. 17):** **DA+MPC** achieved **+22.25% profit** (low error) and **+20.94%** (high error) vs. RB, **86.13% EVs satisfied** (vs. 79.56% RB), and **79.77% CP occupation** (vs. 64.93% RB); +15% profit on cloudy days vs. static CCs.
- **Advantages & Limitations:** *Advantages:* Zero DL/IoT, strong station-to-port power allocation modeling, tested under forecast errors. *Limitations:* Assumes ideal switching times and simulation-only validation.
- **Relevance & Adaptation to VoltGrid:** Guides VoltGrid's **Virtual EV Charging Simulator** and **multi-port charger power-sharing logic**.
- **Justification for Ranking (#6, 83/100):** Strongest multi-layer station + charger-port utilization model.

---

## Rank 7 (Cat C): Real-time management of deviations in the demand of electric vehicle charging stations by utilizing EV flexibility

- **Bibliographic Information:** S. Lokhande, Y. Bichpuriya, V. Sarangan (2024). *Journal of Energy Storage*, Vol. 97, 112719. Publisher: Elsevier. DOI: `10.1016/j.est.2024.112719`. Original file: `1-s2.0-S2352152X24023053-main.pdf`.
- **Research Summary:** Uses an EV flexibility priority index ($\psi_{t,v} = \tau^{chg}_{t,v}/\tau^{park}_{t,v}$) and optional V2V energy sharing to absorb real-time forecast deviations under day-ahead market + flat-retailer power procurement.
- **Problem Addressed:** Real-time EV arrivals deviate from day-ahead forecasts, causing expensive imbalance penalties or missed charging deadlines.
- **Proposed Methodology:** Classifies EVs into already-scheduled ($V^{Sch}_t$), unscheduled ($V^{nonSch}_t$, prioritized by $\psi_{t,v}$), and energy-sharing pool ($V^{pool}_t$), greedily matching aggregate load to procured power $p^{opti}_t$. Compares Zero-Risk (ZR, retailer only), Optimized-Risk (OR, Markowitz portfolio), and Market-Risk (MR).
- **Dataset & Experimental Setup:** 12 months **ElaadNL** EV arrivals bootstrapped to 500 EVs + real **Indian Energy Exchange (IEX)** day-ahead market prices + metro-city retailer tariff (60-day simulation).
- **Evaluation Metrics:** 60-day procurement cost ($), % savings vs. ZR/OR/no-flexibility.
- **Key Results (Tables 1–2, pp. 8–9):** MR achieved **$25,070** vs. ZR **$28,231** (**−11.2%**) and OR **$26,528** (**−5.4%**); EV flexibility alone saved **8.6%** ($27,453 → $25,070).
- **Advantages & Limitations:** *Advantages:* Very fast greedy priority scheduling, zero DL/IoT, uses real **Indian IEX** prices + ElaadNL data. *Limitations:* Assumes fixed subscribed fleet; omits network charges.
- **Relevance & Adaptation to VoltGrid:** Directly usable for **VoltGrid's real-time reservation/deviation fallback** and **Indian TOU/market tariff billing scenarios**.
- **Justification for Ranking (#7, 81/100):** Practical, lightweight, Indian-context-relevant real-time scheduler.

---

## Rank 8 (Cat C): An Electric Vehicle Optimization Scheduling Strategy Based on TSM-NSGA-III Algorithm

- **Bibliographic Information:** Y. Wu, Z. Wang, Y. Du, J. Yang, K. Yang (2026). *Journal of Advanced Computational Intelligence and Intelligent Informatics*, Vol. 30, No. 4, pp. 1209–1217. Publisher: Fuji Technology Press. DOI: `10.20965/jaciii.2026.p1209`. Original file: `30_1209.pdf`.
- **Research Summary:** Optimizes dynamic station electricity pricing $C(t)$ using **TSM-NSGA-III** (Tent chaotic map + Sparrow Search Algorithm operators + Manhattan distance elite selection) to balance station profit, EV owner satisfaction, and grid peak-valley rate.
- **Problem Addressed:** Fixed TOU tariffs fail to simultaneously satisfy station operators, EV drivers, and distribution grid load smoothing.
- **Proposed Methodology:** Encodes 24-h dynamic prices as chromosomes and solves a 3-objective problem (max station income $F_1$, max owner satisfaction $F_2$ including battery conversion loss, min peak-valley difference rate $F_3$).
- **Dataset & Experimental Setup:** **2,931 real EV charging records** from northern China + TOU grid prices (0.365–0.869 CNY/kWh). Baselines: NSGA-III, R-NSGA-III, U-NSGA-III; Uncontrolled vs. TOU vs. Dynamic pricing.
- **Evaluation Metrics:** Convergence iterations, generation value, owner satisfaction (%), station revenue (kCNY), peak-valley rate.
- **Key Results (Tables 2–3, pp. 5–7):** TSM-NSGA-III converged in **52 iterations** (26% faster than NSGA-III's 70) with **0.78** generation value; Dynamic pricing achieved **42.0 kCNY** revenue (+12% vs. TOU 37.5), **62%** satisfaction, and **0.81** peak-valley rate (vs. TOU 1.22).
- **Advantages & Limitations:** *Advantages:* Real 2,931-session dataset, explicit operator-vs-driver-vs-grid Pareto balance, zero DL. *Limitations:* No grid voltage flow; population/run counts not fully listed; smaller journal.
- **Relevance & Adaptation to VoltGrid:** Supports VoltGrid's **dynamic tariff optimization & operator revenue analytics** (Module 9 & Module 11).
- **Justification for Ranking (#8, 80/100):** Adds multi-objective dynamic pricing and Pareto analytics to complement Category A's MPC/MILP schedulers.

---

## Pred #1 (Module 6 — Selected): A comprehensive benchmark of machine learning-based algorithms for medium-term electric vehicle charging demand prediction

- **Bibliographic Information:** Ö. C. Tolun, K. Zor, Ö. Tutsoy (2025). *The Journal of Supercomputing*, Vol. 81, 475. Publisher: Springer. DOI: `10.1007/s11227-025-06975-8`. File: `Research_Papers/06_predication/s11227-025-06975-8.pdf`.
- **Research Summary & Key Findings:** Benchmarks **ANOVA and Pearson Correlation (PC)** feature selection paired with **XGBoost**, SARIMAX, and deep neural networks on real PlugShare + EMRA Turkey data (486 stations across 17 cities). **ANOVA + XGBoost*** achieved the **highest overall accuracy ($R^2 = 96.83\%$)** and lowest errors while training in **2.08 seconds** (vs. 169.92 s for Bi-LSTM and 148.11 s for GRU), proving traditional gradient-boosted trees outperform heavy neural networks for structured EV demand forecasting.
- **Relevance & Adaptation to VoltGrid:** Directly justifies using **ANOVA feature selection + XGBoost** in Module 6 (ML-Based Demand Forecasting) on modest CPU hardware without Deep Learning.

---

## Pred #2 (Module 6 — Selected): Probabilistic forecast of electric vehicle charging demand: analysis of different aggregation levels and energy procurement

- **Bibliographic Information:** A. Ostermann, T. Haug (2024). *Energy Informatics*, Vol. 7, 13. Publisher: Springer. DOI: `10.1186/s42162-024-00319-1`. File: `Research_Papers/06_predication/s42162-024-00319-1.pdf`.
- **Research Summary & Key Findings:** Evaluates 24-hour probabilistic EV charging load forecasting across single stations, zip codes, TSO zones, and full portfolios using walk-forward validation. **Traditional tree ensembles (Random Forest, AdaBoost, Bagging, Gradient Boosting) outperformed all Deep Learning models (LSTM, CNN, NN)**, achieving **RF $R^2 = 0.954$, MASE = 0.411** and **AdaBoost nRMSE = 0.355**, while 15-minute intraday updates cut balancing energy by **20%**.
- **Relevance & Adaptation to VoltGrid:** Directly supports Module 6's **Random Forest & Gradient Boosting** candidates and shows how to generate prediction intervals (uncertainty bounds) for VoltGrid's energy optimizer.

---

## Pred #3 (Open Dataset — Selected): A high-resolution electric vehicle charging transaction dataset with multidimensional features in China

- **Bibliographic Information:** Y. Zhang et al. (2025). *Scientific Data*, Vol. 12, 643. Publisher: Nature Portfolio. DOI: `10.1038/s41597-025-04982-1`. File: `Research_Papers/06_predication/s41597-025-04982-1.pdf`.
- **Research Summary & Key Findings:** Publishes an open 2-year dataset of **441,077 real EV charging transactions** across 13 urban, suburban, and expressway stations in Jiaxing, China (`10.6084/m9.figshare.28182251.v3`), including TOU prices, weather variables, and GB/T fault/termination codes. Shows clear TOU price demand shifts and higher charger failure rates during warm, rainy months (September).
- **Relevance & Adaptation to VoltGrid:** Provides a rich, real-world open dataset for **Module 6 (Demand Forecasting)**, **Module 9 (TOU Billing)**, **Module 10 (Fault Analytics)**, and **Module 8 (441k-record Cloud Storage Optimization benchmarks)**.
