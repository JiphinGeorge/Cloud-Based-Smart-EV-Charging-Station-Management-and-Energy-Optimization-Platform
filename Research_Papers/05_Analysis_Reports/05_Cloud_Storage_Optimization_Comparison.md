# Report E: Cloud Storage Optimization Comparative Analysis

> **Explicit Shortage Disclosure (Category B):** Out of all **45 unique downloaded papers**, **only 1 eligible paper** (`#36`, Khan et al., 2024, *Computing*) addresses **Cloud Storage Optimization** (a **2-paper shortage** against the 3-paper target). Two superficially similar papers in the workspace were **explicitly rejected**:
> - **Paper #31** (*IEEE Access*, 2025): Systematic review of **cloud task/VM scheduling** (CloudSim CPU/makespan), with **0** cloud storage optimization content.
> - **Paper #33** (*IEEE IoT Journal*, 2025): **Edge server placement** (`nPGSAO`), which optimizes physical edge server locations rather than cloud data storage.

---

## 1. Evaluation of the Eligible Cloud Storage Optimization Paper

| Dimension | Rank 4: Khan et al. (2024) — *Computing* (`10.1007/s00607-024-01281-2`) |
|---|---|
| **Algorithms** | **1. Rule-Based (RB)** weighted logarithmic classifier ($\lambda = W_z\log_{10} Z + W_f\log_{10} F + W_a A'$)<br>**2. Bayesian Game Theory (GT)** iterative expected-cost minimizer over $N\times 4$ cost/probability matrices |
| **Storage Objectives** | Minimize total cloud storage expenditure across 4 tiers (**Premium/Standard, Hot/Nearline, Cold/Coldline, Archive**) |
| **Storage Cost Reduction** | **~32% (RB)** and **~33% (GT)** vs. all-Premium tier in Exp 1; **30%–35%** overall across static & dynamic workloads |
| **Data Placement Strategy** | Classifies each storage object into one of 4 tiers using size ($Z$), access frequency ($F$), and age ($A$) |
| **Access Prediction** | Uses historical rolling access windows (19 windows in RB) and Bayesian probability updates $P(i,j)$ (in GT); no ML/DL predictor yet |
| **Retrieval Latency** | Not directly benchmarked in real cloud; implicitly bounded by tier selection (Hot/Premium for frequent reads, Cold/Archive for rare reads) |
| **Migration Overhead** | **Major Gap:** Eq. (9) defines migration & early-deletion fees, **but both are excluded from experiments** (Sec. 6, p. 24) |
| **Storage Size Reduction** | **Not implemented** — no compression (Zstandard/Gzip), Parquet columnar encoding, or deduplication (listed as Future Work #2, p. 27) |
| **Scalability** | RB runs in **milliseconds** per object; GT scales in seconds for ~14k–150k objects |
| **AWS Compatibility** | **High** — Evaluated on GCP (`Standard/Nearline/Coldline/Archive`), which maps 1:1 to **AWS S3 Standard / S3 Standard-IA / S3 Glacier Instant / S3 Glacier Deep Archive** + PostgreSQL hot operational tier |
| **Implementation Feasibility** | **Very High** — ~150–250 lines of Python (`NumPy`/`Pandas`) + `boto3` (AWS S3) + `psycopg2` (PostgreSQL) |
| **Research Extensions** | Add (1) migration & early-deletion penalties, (2) Parquet + Zstandard compression, (3) Random Forest / XGBoost access-frequency prediction, (4) lossy-protection flags for billing/audit records |

---

## 2. Recommended Cloud Storage Optimization Methodology for VoltGrid

**Recommended Methodology: Cost-Aware 4-Tier Storage Engine (Extended RB/GT + Traditional ML Access Predictor + Lossless Compression/Parquet)**

To address the **2-paper shortage** and the explicit limitations left open by Khan et al. (2024), VoltGrid's **Cloud Storage Optimization Engine** should combine:

1. **Data-Category Governance Guard (Hard Integrity Rule):**
   - Critical **billing records, invoices, security/audit logs, and active charging sessions** are tagged `IMMUTABLE_LOSSLESS` — never subjected to lossy downsampling/deduplication.
2. **Data Reduction & Compression Stage (before tiering):**
   - Convert aged high-frequency telemetry / simulator time-series into **Apache Parquet + Zstandard (`zstd`)** bundles (lossless compression) and apply configurable time-series downsampling only on non-critical historical telemetry.
3. **Traditional ML Access Prediction + Cost-Aware Tiering:**
   - Use **Random Forest / XGBoost** (traditional ML, zero DL) to predict next-period access frequency $\hat{F}$ from age, category, and access history, feeding into **Khan et al.'s Bayesian Game Theory (GT) / Rule-Based (RB) 4-tier classifier** — **extended to include real AWS S3 migration/PUT fees and 30/90/180-day early-deletion penalties** (resolving Khan et al.'s Sec. 6 gap).
4. **Target AWS Architecture:**
   - **Hot:** PostgreSQL (active sessions, reservations, billing) + S3 Standard (recent logs).
   - **Warm:** S3 Standard-IA (30–90 day analytics/session archives).
   - **Cold:** S3 Glacier Flexible / Deep Archive (>90 day historical telemetry & audit archives).

### Required Action to Resolve Literature Shortage
Before finalizing the thesis literature review chapter, download **at least 2 additional 2022+ peer-reviewed journal papers** specifically covering:
- **ML-based cloud storage access prediction / intelligent tiering** (e.g., Random Forest / XGBoost / K-Means for hot-warm-cold data placement), and
- **Lossless time-series compression & columnar storage** (e.g., Parquet/Zstandard/delta encoding in cloud/IoT-style telemetry repositories).
