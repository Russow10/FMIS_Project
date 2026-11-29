# Replication and Extension of Keswani, Puri & Jha (2024) on Indian Macroeconomic and Equity Data

An open, reproducible empirical replication and 2009–2025 extension of **Keswani, Puri & Jha (2024)**, *"Relationship among macroeconomic factors and stock prices: cointegration approach from the Indian stock market"* (*Cogent Economics & Finance*, 12(1), 2355017).

## Project Overview

This project reconstructs the original paper's **April 2009 – March 2019** (`n = 120`) monthly Indian macroeconomic dataset from verified public sources, audits all 46 printed benchmarks honestly, and extends the analysis through **March 2025** (`n = 192`, including a 72-month out-of-sample holdout). Beyond replicating the original 9-step econometric pipeline on both `2009–2019` and the full `2009–2025` sample, the study adds COVID-19 dummy sensitivity checks, 96-month rolling-window cointegration stability, observed monthly robustness (`LIIP` and `LREPO`), Newey-West HAC returns regressions, bidirectional Granger causality tests, and out-of-sample return forecasting.

## Key Findings at a Glance

| Analysis | Window | Verified Result |
| :--- | :--- | :--- |
| **Multicollinearity (VIF)** | 2009–2019 (`n = 120`) | Severe level collinearity (`LDI = 486.25`, `LGDP = 315.24`, `LINR = 108.38`, `LER = 17.02`); paper's VIFs `< 2.1` are not reproducible on logged levels. |
| **VAR Lag Selection** | 2009–2019 (`n = 120`) | `BIC` / `HQIC` select **lag 2**; `AIC` / `FPE` select **lag 8** (contradicting the paper's prose claim that AIC chose lag 1). |
| **Johansen Cointegration** | 2009–2019 (`n = 118`) | At BIC lag 2 (`det_order = 0`), sequential **Max-Eigenvalue rank = 2** (`84.73`, `53.93`, `29.06`) and **Trace rank = 4**. |
| **VECM Elasticities (Vec 1)** | 2009–2019 (`n = 118`) | `LGDP` = **+6.17** (`p < 0.0001`), `LER` = **−3.78** (`p = 0.0171`), `LGP` = **−9.23** (`p = 0.0012`); `LDI` fixed at `0` by rank-2 triangular ID. |
| **Short-Run Granger (VECM)** | 2009–2019 (`n = 118`) | **0 / 7** individual macro regressors significant at 5%; joint test `F = 1.23`, `p = 0.2443`. |
| **Residual Diagnostics** | 2009–2019 (`n = 118`) | Single-eq ECM passes JB (`0.653`), ARCH (`0.782`), RESET (`0.420`), but **fails Breusch-Godfrey** (`stat = 10.13`, `p = 0.0063`). |
| **FEVD (10-Month Horizon)** | 2009–2019 (`n = 118`) | NIFTY own-shock share = **88.21%** (`NIFTY_First`) vs. **58.08%** (`NIFTY_Last`, where `LER` rises to `23.30%` and `LFII` to `11.28%`). |
| **Paper Benchmark Audit** | 2009–2019 | **25 / 46** (54.3%) audited items match qualitatively (`results/comparison_to_paper.csv`). |
| **What Changed After 2019 (Stage 06)** | 2009–2025 (`n = 192`) | All three significant 2009–2019 VECM elasticities collapse (`LGDP +0.12, p = 0.577`; `LER +0.41, p = 0.338`; `LGP −0.23, p = 0.532`), Jarque-Bera normality fails (`p = 0.0000`), `LDI` VIF jumps to `649.65`, and NIFTY Period-10 FEVD drops to **72.92%** (`NIFTY_First`) / **38.89%** (`NIFTY_Last`). |
| **Full-Sample & COVID-19** | 2009–2025 (`n = 192`) | Raw Johansen rank `3 / 2` drops to **1 / 1** with `2020-03`/`2020-04` COVID dummies; post-2019 4-var holdout rank = **0 / 0**. |
| **HAC Returns Regression** | 2009–2025 (`n = 191`) | `Adj. R² = 0.4139`: `fii_net_pct_mcap` is strongly significant (`t = 6.22`, `p < 0.0001`), while `d_LER` is not (`t = −0.55`, `p = 0.5795`). |
| **Two-Way Granger (Lags 1–3)** | 2009–2025 (`n = 191`) | Macro → NIFTY: **0 / 9** significant vs. NIFTY → Macro: **7 / 9** significant (return-chasing / forward-looking markets). |
| **Out-of-Sample Forecast** | 2019–2025 (`n = 72`) | Lagged macro OLS (`MAE = 0.0379`, `RMSE = 0.0547`) does **not** beat the naive training-mean benchmark (`MAE = 0.0364`, `RMSE = 0.0526`). |

## Repository Structure

```text
FMIS_Project/
├── data/
│   └── India_Macro_Dataset_Corrected_2009-2025.csv         # 192 monthly rows x 66 columns (SHA-256 verified)
├── files/
│   ├── India_Macro_Dataset_Corrected_Explanation.pdf       # Data sources & provenance guide
│   └── Relationship among macroeconomic factors...pdf      # Original Keswani, Puri & Jha (2024) paper
├── notebooks/
│   ├── 01_Data_Loading_and_Audit.ipynb                     # Checksum, split assertions, variable mapping & paper benchmarks
│   ├── 02_Descriptive_Statistics_and_Plots.ipynb           # Summary stats, Fig 1 (8 log series), Fig 2 (correlation heatmaps)
│   ├── 03_Original_Paper_Econometric_Tests.ipynb           # 2009–2019 ADF/KPSS, VIF, VAR lags, Johansen, VECM, Granger, diagnostics, IRF/FEVD
│   ├── 04_Paper_Replication_Summary_and_Comparison.ipynb   # 46-item audit table & Fig 10 comparison chart
│   ├── 05_Full_Dataset_Extension_and_Robustness.ipynb      # COVID dummies, rolling Johansen, IIP/Repo, HAC OLS, 2-way Granger, forecasting
│   ├── 06_Full_Sample_2009_2025_Original_Tests.ipynb       # All 9 original paper tests on 2009–2025 (n=192) & Before vs. After 2019 comparison
│   └── 07_Final_Project_Summary_and_Report.ipynb           # Complete artifact verification (28 CSVs, 15 figures) & dynamic report.md export
├── results/                                                # 28 CSV result tables + environment.txt
├── figures/                                                # 15 publication-grade PNG charts (200 DPI, fig01–fig15)
├── report.md                                               # Dynamically generated executive report
├── requirements.txt                                        # Python dependencies
└── README.md
```

## Quick Start (Local or Google Colab)

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/Russow10/FMIS_Project.git
   cd FMIS_Project
   pip install -r requirements.txt
   ```
2. **Run the notebooks in order (`01` → `07`):**
   Open `notebooks/01_Data_Loading_and_Audit.ipynb` through `07_Final_Project_Summary_and_Report.ipynb` in JupyterLab, VS Code, or Google Colab and execute each notebook top-to-bottom (**Restart & Run All**). Path resolution works automatically from `notebooks/`, the repository root, or Google Colab.

## Data Sources & Key Limitations

* **Sources:** NSE official index history (`LNSE`), Federal Reserve H.10 `DEXINUS` (`LER`), RBI Handbook call money & repo rates (`LITR`, `LREPO`), Labour Bureau linked CPI-IW (`LINR`), Moneycontrol cash-segment FII flows (`LFII`, `fii_net_pct_mcap`), World Bank WDI annual GDP (`LGDP`), MoSPI annual household GDI (`LDI`) and monthly IIP (`LIIP`), and Finance Bill corporate tax memoranda (`LGP`).
* **Known Limits:** `LGDP` and `LDI` are linearly interpolated from annual series (causing high lag-1 autocorrelation and severe level VIFs); `LGP` is a discrete step proxy (5 changes in 16 years); `LFII` uses gross equity purchases because net FII flows are non-positive in 94 of 192 months; national accounts reflect revised vintages rather than real-time releases; and raw source snapshots exist only for the 26 legacy columns.

## License

Code and write-up are released under the MIT License (see `LICENSE`). Data remain subject to the terms of their original sources (NSE, Federal Reserve, RBI, Labour Bureau, World Bank, MoSPI, Moneycontrol and others).

## Scope of Inference

These results support long-run co-trending between Indian equity prices and macroeconomic aggregates during tranquil regimes (2009–2019) alongside strong contemporaneous net FII flow linkages. They **do not** establish structural causality (Granger tests measure predictive precedence only), stable time-invariant equilibrium parameters across crisis regimes (elasticities collapse once 2019–2025 is included), or out-of-sample monthly return predictability from lagged macro releases.

## Reference

Keswani, S., Puri, V., & Jha, R. (2024). Relationship among macroeconomic factors and stock prices: cointegration approach from the Indian stock market. *Cogent Economics & Finance*, 12(1), 2355017.
