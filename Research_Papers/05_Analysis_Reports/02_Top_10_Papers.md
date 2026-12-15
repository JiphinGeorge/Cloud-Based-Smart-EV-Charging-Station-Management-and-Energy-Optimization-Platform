# Report B: Top Shortlisted Papers & Overall Merit Ranking

> **Important Category B Shortage Disclosure:** The evaluation requires 3 Energy Optimization papers, 3 Cloud Storage Optimization papers, and 4 Overall Project papers (10 total). After inspecting all **45 unique papers**, **only 1 eligible paper** (`#36`) belongs to **Category B: Cloud Storage Optimization** (a **2-paper shortage**). Rather than misclassifying unrelated papers (`#31` Cloud Task Scheduling SLR or `#33` IoT Edge Server Placement), **8 eligible, verified, non-DL/non-IoT journal papers** are shortlisted below.

---

## 1. Category-Wise Shortlisted Papers (Ranks 1–8)

### Category A: Energy Optimization (3 of 3)
| Rank | Paper Title | Year | Journal | Main Algorithm | Key Findings | Score /100 | Reason for Selection | DOI | Original PDF Filename |
|---:|---|---:|---|---|---|---|---:|---|---|---|
| **1** | Data-Driven Model Predictive Control for Hybrid Charging Stations Using Ensemble Learning | 2024 | *IEEE Trans. Artif. Intell.* | Adaptive Random Forest (ARF) + Affine Convex MPC | **ARF R²=0.82 (1-step)**; **$3,497** 7-day cost vs. **$3,645** physics-MPC (−4.1% cost, −60% missed services); **−12%** cost vs. FCFS; **3.6 s/step** on 8 GB RAM CPU | **89** | Combines traditional ML (ARF) + convex MPC on real Caltech ACN data with zero DL/IoT | `10.1109/TAI.2024.3404913` | `Data-Driven_Model_Predictive_Control_for_Hybrid_Charging_Stations_Using_Ensemble_Learning.pdf` |
| **2** | Minimum-time MILP-based EV charging scheduling for prosumers | 2025 | *Int. J. Electr. Power Energy Syst.* | Chained MC-LP + Minimum-Time MILP (MT-MILP) | **−42% annual cost** (€385 vs. €663.50 No HEMS) while cutting daily charging time from **5.02 h → 2.79 h** in **<0.82 s/day**; 1-yr open Mendeley dataset | **86** | Fast exact LP+MILP with tunable Eco-vs-Fast user trade-off and open real data | `10.1016/j.ijepes.2025.111293` | `1-s2.0-S0142061525008415-main.pdf` |
| **3** | EV Charging Scheduling Under Demand Charge: A Block Model Predictive Control Approach | 2024 | *IEEE Trans. Autom. Sci. Eng.* | Block Model Predictive Control (BMPC) | **+8%** reward over 2nd-best & **+12%** over MPC-w/o and LLF-LD even at **80% forecast accuracy** on real ACN data; **0.66–0.86 s** solve time | **84** | Directly solves commercial peak demand charge minimization on real ACN traces | `10.1109/TASE.2023.3260804` | `EV_Charging_Scheduling_Under_Demand_Charge_A_Block_Model_Predictive_Control_Approach.pdf` |

### Category B: Cloud Storage Optimization (1 of 3 — 2-Paper Shortage)
| Rank | Paper Title | Year | Journal | Main Algorithm | Key Findings | Score /100 | Reason for Selection | DOI | Original PDF Filename |
|---:|---|---:|---|---|---|---|---:|---|---|---|
| **4** | Cloud storage tier optimization through storage object classification | 2024 | *Computing* | Rule-Based (RB) + Bayesian Game Theory (GT) 4-Tier Classification | **~32% (RB)** and **~33% (GT)** cloud storage cost savings vs. Premium tier across 4 tiers (Premium/Hot/Cold/Archive) using real GCP pricing; ms-level RB runtime | **88** | **Only eligible Category B paper**; lightweight, zero-DL, directly adaptable to PostgreSQL + AWS S3 | `10.1007/s00607-024-01281-2` | `s00607-024-01281-2.pdf` |
| *5–6* | *Shortage (2 papers)* | — | — | — | *No other downloaded paper addresses Cloud Storage Optimization.* | — | *Download 2+ additional 2022+ journal papers on S3/time-series compression, deduplication, or ML-based tiering.* | — | — |

### Category C: Overall Project Relevance (4 of 4)
| Rank | Paper Title | Year | Journal | Main Algorithm | Key Findings | Score /100 | Reason for Selection | DOI | Original PDF Filename |
|---:|---|---:|---|---|---|---|---:|---|---|---|
| **5** *(slot 7)* | Electrical Vehicle Smart Charging Using the Open Charge Point Interface (OCPI) Protocol | 2024 | *Energies* | OCPI SCSP–CPO Decoupled Architecture + Digital Twin EMS | Validated on **10,000+ real sessions** across 2 CPOs; **56% avg (up to 95%)** PV self-production ratio | **83** | Provides VoltGrid's exact cloud EMS/SCSP architecture, electrical constraint graph, and user-preference API | `10.3390/en17122873` | `energies-17-02873.pdf` |
| **6** *(slot 8)* | Two-layer optimization approach for Electric Vehicle Charging Station with dynamic reconfiguration of charging points | 2024 | *Sustain. Energy Grids Netw.* | Two-Layer MINLP-MPC + Dynamic CP Reconfiguration | **+22.25% profit** (low error) / **+20.94%** (high error) vs. Rule-Based; **86.13%** EVs satisfied; **79.77%** CP occupation | **83** | Models station-level + per-charging-point dynamic power switching under PV/demand forecast errors | `10.1016/j.segan.2024.101531` | `1-s2.0-S2352467724002601-main.pdf` |
| **7** *(slot 9)* | Real-time management of deviations in the demand of electric vehicle charging stations by utilizing EV flexibility | 2024 | *J. Energy Storage* | Flexibility Priority Index ($\psi_{t,v}$) + Portfolio Procurement | **11.2% cost savings** (Market+Real-time vs. Zero-Risk retailer) and **8.6%** from EV flexibility on **ElaadNL + Indian IEX** data | **81** | Fast real-time deviation handling + Indian electricity market (IEX) tariff context with zero DL | `10.1016/j.est.2024.112719` | `1-s2.0-S2352152X24023053-main.pdf` |
| **8** *(slot 10)* | An Electric Vehicle Optimization Scheduling Strategy Based on TSM-NSGA-III Algorithm | 2026 | *JACIII* | TSM-NSGA-III (Tent + SSA + Manhattan NSGA-III) | **42.0 kCNY** revenue (+12% vs. TOU), **62%** owner satisfaction, **0.81** peak-valley rate; **26% faster** convergence than NSGA-III on **2,931 real sessions** | **80** | Directly supports VoltGrid's dynamic pricing, operator revenue, and EV owner satisfaction analytics | `10.20965/jaciii.2026.p1209` | `30_1209.pdf` |

---

## 2. Overall Merit Ranking (Regardless of Category)

| Merit Rank | Shortlist Rank | Paper Title | Category | Total Score (/100) |
|---:|---|---|---|---:|
| **1** | Rank 1 | Data-Driven Model Predictive Control for Hybrid Charging Stations Using Ensemble Learning | A: Energy Opt. | **89** |
| **2** | Rank 4 | Cloud storage tier optimization through storage object classification | B: Cloud Storage Opt. | **88** |
| **3** | Rank 2 | Minimum-time MILP-based EV charging scheduling for prosumers | A: Energy Opt. | **86** |
| **4** | Rank 3 | EV Charging Scheduling Under Demand Charge: A Block Model Predictive Control Approach | A: Energy Opt. | **84** |
| **5** *(tie)* | Rank 5 | Electrical Vehicle Smart Charging Using the Open Charge Point Interface (OCPI) Protocol | C: Overall Project | **83** |
| **5** *(tie)* | Rank 6 | Two-layer optimization approach for Electric Vehicle Charging Station with dynamic reconfiguration of charging points | C: Overall Project | **83** |
| **7** | Rank 7 | Real-time management of deviations in the demand of electric vehicle charging stations by utilizing EV flexibility | C: Overall Project | **81** |
| **8** | Rank 8 | An Electric Vehicle Optimization Scheduling Strategy Based on TSM-NSGA-III Algorithm | C: Overall Project | **80** |

---

## 3. Original-to-Organized Filename Mapping

| Original Relative Path | Organized Path (`Research_Papers/...`) |
|---|---|
| `Papers from Google Scholar/Data-Driven_Model_Predictive_Control_for_Hybrid_Charging_Stations_Using_Ensemble_Learning.pdf` | `01_Energy_Optimization/01_Rank_01_Data_Driven_MPC_Ensemble_Learning_Hybrid_EVCS.pdf` |
| `Papers from Google Scholar/1-s2.0-S0142061525008415-main.pdf` | `01_Energy_Optimization/02_Rank_02_Minimum_Time_MILP_EV_Charging_Scheduling.pdf` |
| `Papers from Google Scholar/EV_Charging_Scheduling_Under_Demand_Charge_A_Block_Model_Predictive_Control_Approach.pdf` | `01_Energy_Optimization/03_Rank_03_Block_MPC_EV_Charging_Under_Demand_Charge.pdf` |
| `Papers from Google Scholar/s00607-024-01281-2.pdf` | `02_Cloud_Storage_Optimization/04_Rank_04_Cloud_Storage_Tier_Optimization_Object_Classification.pdf` |
| `Papers from Google Scholar/energies-17-02873.pdf` | `03_Overall_Project/05_Rank_05_EV_Smart_Charging_OCPI_Architecture.pdf` |
| `papers from gpt/1-s2.0-S2352467724002601-main.pdf` | `03_Overall_Project/06_Rank_06_Two_Layer_EVCS_Optimization_Dynamic_Reconfiguration.pdf` |
| `papers from gpt/1-s2.0-S2352152X24023053-main.pdf` | `03_Overall_Project/07_Rank_07_Real_Time_EV_Flexibility_Deviation_Management.pdf` |
| `Papers from Google Scholar/30_1209.pdf` | `03_Overall_Project/08_Rank_08_TSM_NSGA_III_Dynamic_Pricing_EV_Scheduling.pdf` |

---

## 4. Newly Added Selected Papers: EV Charging Demand Prediction & Dataset (`Research_Papers/06_predication/`)

| Rank | Paper Title | Year | Journal | Main Algorithm / Contribution | Key Findings | Score /100 | DOI | File in `06_predication/` |
|---:|---|---:|---|---|---|---|---:|---|---|
| **Pred #1** | A comprehensive benchmark of machine learning-based algorithms for medium-term electric vehicle charging demand prediction | 2025 | *The Journal of Supercomputing* | **ANOVA + XGBoost** (winning model) | Best accuracy (**$R^2$ = 96.83%**) and lowest errors in **2.08 s** on 486-station PlugShare/EMRA data, beating SARIMAX, LSTM, Bi-LSTM, GRU, and CNN | **87** | `10.1007/s11227-025-06975-8` | `s11227-025-06975-8.pdf` |
| **Pred #2** | Probabilistic forecast of electric vehicle charging demand: analysis of different aggregation levels and energy procurement | 2024 | *Energy Informatics* | **Random Forest, AdaBoost, Bagging, Gradient Boosting** | Tree ensembles outperformed LSTM/CNN/NN across aggregation levels (**RF $R^2$ = 0.954, MASE = 0.411**; **AdaBoost nRMSE = 0.355**) and cut balancing energy by **20%** with 15-min intraday updates | **85** | `10.1186/s42162-024-00319-1` | `s42162-024-00319-1.pdf` |
| **Pred #3** | A high-resolution electric vehicle charging transaction dataset with multidimensional features in China | 2025 | *Scientific Data* | **Open 441,077-session dataset** + K-Means + fault/TOU analysis | 2 years of real transactions (13 stations) with **TOU pricing, weather, and GB/T fault/termination codes** (`10.6084/m9.figshare.28182251.v3`) | **84** | `10.1038/s41597-025-04982-1` | `s41597-025-04982-1.pdf` |
