# Do Markets See Failure Coming? Market-Based vs Accounting-Based Default Prediction for U.S. Firms

Code for our FA636 Advanced Risk Analytics final paper (Stevens Institute of Technology, Prof. Majeed Simaan, December 2026). Rajesh Kumar and James Tenreiro.

The project compares the naive Merton distance to default (Bharath and Shumway, 2008) with the Altman (1968) Z-score as predictors of corporate failure for U.S. listed nonfinancial firms, using a quarterly CRSP-Compustat panel of 421,858 firm-quarters from 1990 to 2023.

## Data access

The data come from WRDS and are licensed, so they are **not included** in this repository. You need a WRDS account with access to:

- CRSP monthly and daily stock files (`crsp.msf`, `crsp.dsf`), names (`crsp.msenames`) and delistings (`crsp.msedelist`)
- Compustat Fundamentals Quarterly (`comp.fundq`) and the company file (`comp.company`)
- WRDS Financial Ratios Suite (`wrdsapps_finratio.firm_ratio`), used to link PERMNO and GVKEY because our subscription does not include the CCM link table

## How to run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Then run the notebooks in order:

| Notebook | What it does | WRDS connection |
|---|---|---|
| `01_build_panel.ipynb` | Pulls CRSP and Compustat, applies the timing rule (reports used only after their release date), computes the Z-score, Z'', naive DD and failure flags, and saves `panel_quarterly.parquet` | Yes |
| `02_analysis.ipynb` | All tests in the paper: AUC and DeLong tests, logit models, out-of-sample splits, crisis periods, economic value, robustness checks, firm bootstrap, figures | No (reads the parquet file) |
| `03_extra_checks.ipynb` | Extra checks run separately: one row per firm per year, the strict (bankruptcy or liquidation) failure definition, alternative train/test splits, case studies | One small query |

The first WRDS connection asks for your username and password (and Duo approval). Notebook 1 pulls several million rows and can take a while outside the WRDS cloud.

Each notebook writes its tables (`table_*.csv`) and figures (`fig_*.png`) to the folder it runs in. The `results/` folder holds the outputs from our run, which match the tables and figures in the paper.

## Where the numbers in the paper come from

| Paper | File |
|---|---|
| Table 1 (medians) | `table1_medians.csv` |
| Table 2 (AUC, H1 to H4) | `table_summary.csv`, `table_robustness.csv` (3-year row), `table_gap_tests.csv`, `table_h4_stress.csv` |
| Table 3 (economic value) | `table_economic.csv` |
| Table 4 (logit) | `table_logit_full.csv`, `table_logit_oos.csv` |
| Table 5 (robustness) | `table_robustness.csv` |
| Table A1 (sample) | printed in notebook 1 |
| Table A2 (out-of-sample splits) | `table_oos_splits.csv` |
| Figures 1, 2, A1 | `fig_roc_1y.png`, `fig_auc_by_year.png`, `fig_famous_failures.png` |

The firm bootstrap uses 200 draws with random seed 636, so the confidence intervals reproduce exactly.
