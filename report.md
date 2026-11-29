# Replicating and Extending Keswani, Puri & Jha (2024) on Indian Macroeconomic and Equity Data

## 1. Overview and Scope
This study replicates and extends Keswani, Puri & Jha (2024), *"Relationship among macroeconomic factors and stock prices: cointegration approach from the Indian stock market"* (*Cogent Economics & Finance*, 12(1), 2355017). Using the verified public monthly dataset `India_Macro_Dataset_Corrected_2009-2025.csv` (192 consecutive monthly observations from April 2009 to March 2025, SHA-256 `a20108ba...`), we first reconstruct the paper's exact 120-month sample window (April 2009 to March 2019) across eight logged variables: NIFTY 50 month-end close (`LNSE`), USD/INR exchange rate (`LER`), call money rate (`LITR`), CPI-IW inflation (`LINR`), gross FII equity purchases (`LFII`), interpolated real GDP (`LGDP`), allocated household disposable income (`LDI`), and statutory corporate income tax rate (`LGP`). We then extend the analysis through March 2025 with rolling-window cointegration, COVID-19 sensitivity checks, observed monthly robustness (`LIIP` and `LREPO`), stationary returns regressions, two-way Granger tests, out-of-sample forecasting, and a full-sample re-run of all nine original paper tests (`Stage 06`).

## 2. Main Findings (2009–2019 Replication Window, n = 120)
* **Unit Root Tests (ADF & KPSS):** `LNSE`, `LER`, `LGP`, and `LINR` behave as $I(1)$ non-stationary processes in log levels and become stationary in first differences. By contrast, `LITR` and `LFII` display mean-reverting tendencies in levels, while `LGDP` and `LDI` are ultra-smooth due to annual linear interpolation.
* **Multicollinearity (VIF):** Level VIFs reveal severe collinearity: `LDI` (486.25), `LGDP` (315.24), `LINR` (108.38), `LER` (17.02), `LGP` (7.66), `LITR` (6.99), and `LFII` (3.38). Pairwise level correlations among `LGDP`, `LDI`, and `LINR` exceed 0.98.
* **VAR Lag Selection:** Across lags 0 to 8, BIC and HQIC select **lag 2**, whereas AIC and FPE select **lag 8**.
* **Johansen Cointegration & VECM:** At BIC lag 2 (`k_ar_diff = 1`, `det_order = 0`), the maximum-eigenvalue test identifies **rank = 2** ($r=0: 84.73 > 52.36$; $r=1: 53.93 > 46.23$; $r=2: 29.06 < 40.08$), while the trace test indicates **rank = 4**. In Cointegrating Vector 1 (`LNSE` base; `LDI` constrained to 0 by rank-2 triangular identification), `LGDP` has a positive long-run elasticity (+6.17, $p = 0.0000$), while `LER` (-3.78, $p = 0.0171$) and `LGP` (-9.23, $p = 0.0012$) are negative and statistically significant.
* **Granger Predictive Precedence & FEVD:** In `VECM(k_ar_diff=1, rank=2)`, **0 of 7** individual macro regressors—and the joint test ($F = 1.23, p = 0.2443$)—are statistically significant at the 5% level. At horizon 10, NIFTY's own shocks explain **88.21%** of variance under `NIFTY_First` ordering, dropping to **58.08%** under `NIFTY_Last` ordering (where `LER` rises to 23.30% and `LFII` to 11.28%).
* **Residual & Stability Diagnostics:** On the single-equation `LNSE` ECM, Breusch-Godfrey serial correlation **fails** at 5% ($\text{stat} = 10.13, p = 0.0063$), while Jarque-Bera normality **passes** ($p = 0.6530$), ARCH-LM heteroskedasticity **passes** ($p = 0.7819$), and Ramsey RESET **passes** ($p = 0.4199$). CUSUM stays within 5% bounds, while CUSUMSQ briefly touches the lower 5% band mid-sample.

## 3. Comparison with Keswani, Puri & Jha (2024)
Across 46 audited items in `results/comparison_to_paper.csv`, **25/46** reach the same qualitative conclusion:
* **Reproduced Conclusions:** Max-eigenvalue rank ($r = 2$), directional long-run signs for `LGDP` ($+$), `LER` ($-$), `LGP` ($-$), `LITR` ($-$), and `LINR` ($-$), normality/ARCH/RESET pass results, and own-shock dominance in `NIFTY_First` 10-month FEVD.
* **Non-Reproducible Claims & Discrepancies:** (1) Paper VIFs below 2.1 cannot be reproduced on trending logged levels; (2) paper text claims AIC chose lag 1 despite Table 6 showing minimum AIC at lag 8; (3) universal short-run Granger significance disappears (`0/7` significant) once `k_ar_diff = 1` is estimated properly; (4) single-equation ECM residuals fail Breusch-Godfrey serial correlation ($p = 0.0063$); and (5) paper prose contradicts its own VECM signs and swaps GDP (6.92%) and FII (2.06%) FEVD shares.

## 4. Extended Timeline (2009–2025), Robustness & Forecasting (Stage 05)
* **Full Sample & COVID-19 Sensitivity:** On the raw 192-month sample, Johansen yields Trace rank = 3 and Max-Eigenvalue rank = 2. Controlling for `2020-03` and `2020-04` impulse dummies (via OLS residualization, an approximate sensitivity check) reduces both to **rank = 1 / 1**. On the 72-month holdout reduced 4-variable system `[LNSE, LER, LITR, LFII]`, both tests find **rank = 0 / 0**. Rolling 96-month trace statistics confirm regime shifts across 2020 and 2024–2025.
* **Observed Activity & Policy Robustness (`LIIP` & `LREPO`):** Replacing `LGDP`/`LDI`/`LGP` with observed monthly `LIIP` and `LREPO` yields Trace/Max-Eigenvalue ranks of **3/2** (6-variable) and **3/1** (5-variable), showing that multi-vector cointegration persists even without annual interpolations, though rank inflation narrows slightly relative to the 8-variable trace rank of 4.
* **Returns Regression & Two-Way Granger:** Full-sample Newey-West HAC returns regressions ($\text{Adj. } R^2 = 0.4139$) show strong contemporaneous association with net FII flows (`fii_net_pct_mcap`: $\beta = 0.2483, t = 6.22, p = 0.0000$), whereas exchange-rate changes (`d_LER`: $\beta = -0.1198, t = -0.55, p = 0.5795$) are not statistically significant once FII flows are controlled for. Two-way Granger tests (lags 1–3) find **0/9** significant macro $\to$ NIFTY links versus **7/9** significant NIFTY $\to$ macro links, pointing to return-chasing dynamics.
* **Out-of-Sample Holdout Forecast (`2019-04` to `2025-03`, n = 72):** The 1-month lagged macro OLS model records MAE = 0.0379 and RMSE = 0.0547, failing to beat the naive training-mean benchmark (MAE = 0.0364, RMSE = 0.0526).

## 5. What Changed After 2019? Full-Sample Original Tests (Stage 06)
Re-running all nine original paper tests across the full 192-month dataset (`2009-04` to `2025-03`) confirms how post-2019 shocks altered collinearity (`LDI` VIF = 649.65, `LGDP` = 269.76, `LINR` = 178.35), cointegration, VECM elasticities, residual stability, and FEVD shares:

| Metric | Original Window (2009–2019, n = 120) | Full Extended Window (2009–2025, n = 192) |
| :--- | :--- | :--- |
| BIC Selected Lag | 2 | 2 |
| Johansen Trace Rank (5%, det=0) | 4 | 3 |
| Johansen Max-Eig Rank (5%, det=0) | 2 | 2 |
| VECM Elasticity: LGDP | +6.171 (p=0.0000) | +0.116 (p=0.5767) |
| VECM Elasticity: LER | -3.777 (p=0.0171) | +0.409 (p=0.3383) |
| VECM Elasticity: LGP | -9.231 (p=0.0012) | -0.233 (p=0.5315) |
| VECM Granger Significant (of 7) | 0/7 (joint p=0.2443) | 2/7 (joint p=0.0108) |
| ECM Breusch-Godfrey Serial Corr. | p=0.0063 | p=0.0390 |
| ECM Jarque-Bera Normality | p=0.6530 | p=0.0000 |
| ECM ARCH-LM Heteroskedasticity | p=0.7819 | p=0.9691 |
| FEVD P10 LNSE Own Share (NIFTY First) | 88.21% | 72.92% |
| FEVD P10 LNSE Own Share (NIFTY Last) | 58.08% | 38.89% |

## 6. Data Limitations and Scope of Inference
* **Proxies, Interpolation & Provenance:** Annual World Bank GDP and MoSPI disposable income are linearly interpolated to monthly frequency (lag-1 autocorrelation $> 0.75$ and extreme level VIFs). Corporate tax (`LGP`) changes only five times in 16 years, and gross FII purchases (`LFII`) substitute for net FII because net flows are non-positive in 94 of 192 months. National accounts reflect revised vintages rather than point-in-time releases, and raw source snapshots exist only for the 26 legacy columns.
* **What These Results Support and Cannot Support:** These findings support long-run co-trending among Indian equity prices and macro aggregates plus strong contemporaneous net FII flow co-movement. They **cannot** establish structural causality (Granger tests measure predictive precedence only), time-invariant equilibrium parameters across crisis regimes, or profitable out-of-sample monthly return forecasting from lagged macro releases.
