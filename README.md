# Anurag Nepal

**M.S. Statistical Data Science (SFSU, May 2026, 4.0 GPA, Distinguished Graduate). Biostatistics, High-Dimensional Inference, Product Experimentation & ML Systems.**

Research Collaborator, Dept. of Mathematics, SFSU (Jun 2026 – Present) — extending my M.S. thesis work on permutation-assisted group lasso to TCGA-BRCA real data for publication.

[Portfolio](https://anurag-nepal-portfolio.vercel.app) · [LinkedIn](https://linkedin.com/in/anurag-nepal-1587a4191) · [Email](mailto:nepalanurag72@gmail.com)

## Featured Projects

### Biostatistics & Clinical ML

| Project | What it does | Live demo |
|---|---|---|
| [thesis-findings](https://github.com/nepalanurag/thesis-findings) (+ [permgrouplasso](https://github.com/nepalanurag/thesis-findings/tree/main/permgrouplasso)) | Permutation-assisted group lasso for multi-omic feature selection on TCGA-BRCA (n=737): held-out AUC **0.948**, 120.8 features selected on average, Jaccard stability **0.707**. First-author manuscript in preparation: "Stable Multi-Omic Feature Selection via Permutation-Assisted Group Lasso" (with Dr. Tao He). | [Results site](https://anurag-thesis.vercel.app) |
| [tcga-survival-service](https://github.com/nepalanurag/tcga-survival-service) | TCGA-BRCA survival prediction service (FastAPI + R): Cox PH on clinical covariates, held-out C-index **0.791**, served with conditional-IPCW conformal lower predictive bounds. Honest null: the gene signature adds nothing over clinical covariates (Delta C-index **-0.0051**). | [Live service](https://tcga-survival-service.vercel.app) |
| [ppict](https://github.com/nepalanurag/ppict) | Prediction-powered covariate adjustment for randomized clinical trials: tuned estimator held Type I error at alpha = 0.05 across 8 scenarios (400 Monte Carlo replicates each), with **28.3% variance reduction** in the good-score scenario. | [Live demo](https://nepalanurag.github.io/ppict/) |

### Data Systems, Product DS & AI Evaluation

| Project | What it does | Live demo |
|---|---|---|
| [olist-warehouse-retention](https://github.com/nepalanurag/olist-warehouse-retention) | dbt + DuckDB star-schema warehouse over **99,441** Olist orders (36 data tests, enforced contracts, CI): cohort retention in SQL found only 3.12% of 96,096 customers ever reordered; month-1 retention 0.48%. | [Tableau dashboard](https://public.tableau.com/app/profile/anurag.nepal/viz/OlistCustomersAlmostNeverComeBackCohortRetentiondbtDuckDBwarehouse/Dashboard1) |
| [causal-email-marketing](https://github.com/nepalanurag/causal-email-marketing) | Cross-fitted double ML on the Hillstrom randomized email experiment (64,000 customers), validated against the ITT benchmark: **+0.50pp conversion** (95% CI 0.35 to 0.64), **+$0.60 spend**; +4.96 conversions and +$597 revenue per 1,000 emailed. | — |
| [kalshi-backtest-lab](https://github.com/nepalanurag/kalshi-backtest-lab) | Market data pipeline and statistically rigorous backtesting of Kalshi BTC prediction-market strategies: **130M trades across 6,400 markets**, exported to BigQuery; DSR-validated signals with zero lookahead bias. | — |

## Publication

Nalini, N., Nepal, A., Rijal, A., Dhakal, B., Kandel, S. (2024). Detection of Malaria in Blood Cells Using Convolution Neural Network. ERCICA 2023, Lecture Notes in Electrical Engineering, vol 1104. Springer. DOI: [10.1007/978-981-99-7622-5_19](https://doi.org/10.1007/978-981-99-7622-5_19) (corresponding author).

## Stack

Python (PyTorch, TensorFlow, scikit-learn, FastAPI) · R (ggplot2) · SQL, dbt, DuckDB · Causal inference (double ML, AIPW) · Conformal prediction · Prediction-powered inference · LLM evaluation · Survival analysis (Cox PH)
