# Analysis decisions and robustness candidates

Running log of decisions for the sample, features and preprocessing.
Items marked **[pending]** are not yet implemented in code.

## 1. Analysis sample (implemented in `code/01_sample_construction.ipynb`)

- Born 1931–1953, HRS / War Babies / Early Baby Boomer cohorts (`hacohort` 3–5)
- Pension onset (t0) observed after a non-receipt wave
- Pension received in two consecutive waves (t0, t0+1)
- Exactly one pension in receipt at t0
- At least one working wave before t0; the last one is t1
- Not self-employed at t1; pension on the t1 job
- Job-history verification
  - interviewed in every wave between t1 and t0
  - observed not working in every wave between t1 and t0
  - tenure on the t1 job positive and at most (age − 14)
  - no DB plan observed on an earlier employer: walk back from t1 while `r#samemp` = 1 to find the t1-employer spell; a working wave before that spell with a DB or both-type plan (`r#ptyp` 1 or 3) excludes the case (switch `EXCLUDE_PRIOR_DB`)
- DB: single DB plan on the t1 job; DC: all plans on the t1 job are DC (balances summed)
- Positive pension income at t0 and t0+1
- Outcome within the 1st–99th percentile, separately for DB and DC
- Final main sample (2026-12-04, outcome at t0+1, after trimming): 926 DB / 412 DC (946 / 422 before trimming); DC with t0 ≥ wave 5: 334

## 2. Decisions

| # | Topic | Decision |
|---|---|---|
| 1 | Cohort | Keep only HRS, War Babies, Early Baby Boomers (`hacohort` 3–5) |
| 2 | t1–t0 gap | Keep gaps > 3 waves (early retirement with deferred DB benefit is common) |
| 3 | Outcome | Log real **monthly** pension (`r#ipen`, pension only, excl. annuities) at **t0+1** (changed from the mean of t0 and t0+1, see section 5); CPI-U (FRED CPIAUCSL annual average, `reference/CPIAUCSL.csv`), 2022 dollars; income deflated with CPI of (interview year `r#iwendy` − 1) |
| 4 | RAND-imputed outcome | Keep in main sample |
| 5 | Outliers | Drop top and bottom 1% of the outcome, separately for DB and DC |
| 6 | Lump sums / non-annuitized DC | Out of scope (interest is post-retirement cash flow); mention in text only |
| 7 | No pension / no pension info codes | Recode to 0; such cases are not in the sample by construction |
| 8 | Missing values | Structural codes recoded (`.u` → 0 for spouse variables, `.z`/`.s` → 0 for pension variables, `.w` → 0 hours); then the respondent's own value one wave earlier (max. 1 wave); remaining missing → median + missing indicator inside CV folds **[pending: modeling stage]** |
| 9 | Occupation / industry | Current-job codes at t1, version fallback `jcocc → jcoccb → jcoccc` (same for industry); each version mapped to groups from its own labels: occupation 4 groups, industry 5 groups |
| 10 | Categorical variables | One-hot encoding; merge rare categories; aim for ≤ 4–5 categories |
| 11 | Weights | Unweighted |
| 12 | Descriptive tables | Mean with (SD) below, missing-rate column next to the mean; two tables, before and after previous-wave fill |
| 13 | Earlier employer with a DB plan | Exclude from main sample (bridge-job risk: pension at t0 may come from that employer). Earlier DC plans are recorded (`prior_dc`) but not excluded, since DC accounts are usually rolled over at separation. Jobs before HRS entry: flag only, `r#jlten` − `r#jcten` ≥ 10 years (`flag_bridge`) |
| 14 | Claiming age in models | Enters as groups only (`claim_age_grp`: <55, 55–59, 60–61, 62–64, 65+), matching the institutional thresholds and the B0 age dummies; continuous `claim_age` is not a model feature |
| 15 | Plan-specific features | `ln_dc_balance` and `n_plans` enter the DC models only (DB balance undefined, DB plan count constant at 1) |
| 16 | B0 specification | DB: `ln_fas`, `ln_tenure`, `claim_age_grp`; DC: `ln_dc_balance`, `claim_age_grp`; OLS |
| 17 | Tuning | Inner 5-fold CV in every outer fold. LASSO: 30 penalties on a log grid 1e-4 to 1. RF: 300 trees, max features {0.33, sqrt} × min leaf {1, 5, 10, 20, 30}. GB (XGBoost): random search, 40 draws (10 in QUICK), over learning rate {0.01, 0.03, 0.05, 0.1}, depth 2–5, trees {50, 100, 200, 500, 1000}, subsample {0.8, 1}, min child weight {1, 5, 10, 20, 30, 50}, L2 penalty {1, 5} (number of trees searched instead of early stopping). Ranges widened after the QUICK run (2026-12-05): most folds picked the smallest number of GB trees (200; DC 100%, DB 75%) and the largest leaf sizes (GB min child weight 10; RF min leaf 10 in 55% of DC folds). Second QUICK run (2026-12-05): GB min child weight still chose the top value 30 in 45% (DB) / 50% (DC) of folds, so 50 was added; GB trees often 50, but this is not binding because trees × learning rate (0.5 to 100) was chosen in the interior (about 5); draws raised from 25 to 40 because the grid has 1,920 combinations |
| 18 | Evaluation | Outer 5-fold × 10 repetitions (seeds 0–9); G = (RMSE_OLS − RMSE_model) / RMSE_OLS per repetition; Δ = G_DC − G_DB; 95% intervals from a person-level bootstrap (1,000 draws) of squared errors averaged over repetitions |
| 19 | Information effect | G compares models within a feature set, so it can rise because OLS worsens with more variables. The same model is also compared across sets: I = (RMSE_common − RMSE_extended) / RMSE_common, with a person-level bootstrap. In the QUICK run the extended set did not lower RMSE for any model; the higher DC gain in the extended set came from OLS overfitting |

## 3. Robustness check candidates

- [ ] Restrict t1–t0 gap to ≤ 3 waves
- [x] (done 2026-12-20, 05_robustness; results in research note section 10) Outcome = mean of t0 and t0+1 (`ln_pen_avg`; requires positive income at both waves)
- [x] (done 2026-12-20, 05_robustness; results in research note section 10) Exclude respondents whose outcome is RAND-imputed (flag `r#ifpen` at the outcome wave t0+1, exported as `ifpen_t0n`; 97 DB / 43 DC had some imputation at t0)
- [ ] Multiple DB plans allowed (DB)
- [ ] Single DC plan only (DC)
- [ ] Exclude the respondent flagged by the new-employer tenure check
- [ ] Sample without job-history verification
- [ ] Keep cases with a DB plan on an earlier employer (`EXCLUDE_PRIOR_DB = False`)
- [x] (done 2026-12-20, 05_robustness; results in research note section 10) Exclude cases flagged by the longest-job tenure check (`flag_bridge`)
- [ ] Exclude SSDI / disability recipients (reference code drops them)
- [x] (done 2026-12-20, 05_robustness; results in research note section 10) RF number of trees: plot out-of-bag error against the number of trees (50, 100, ..., 1000) for DB and DC to show it flattens before 300, supporting the fixed B = 300 (more trees only make RF converge, not overfit; cf. Probst and Boulesteix, 2018, JMLR)

## 4. Variable notes (checked against the RAND codebook)

- Occupation/industry: current-job codes `r#jcocc` (1980 census, waves 1–16), `r#jcoccb` (2000, waves 7–16), `r#jcoccc` (2010, waves 10–16); industry `r#jcind` / `r#jcindb` (2002) / `r#jcindc` (2007). The reference code uses `r#jlocc` (longest job); we use the current job at t1.
- Cognition: `r#cog27` (27-point, mode-adjusted, waves 3–15) instead of `r#cogtot` (waves 3–13 only).
- `h#atotb` is labelled "Total of all assets" in the codebook.

## 5. Changes made and what did not work

- **Outcome timing (2026-12-04).** The first version averaged `r#ipen` over t0 and t0+1 and required positive income at both waves. `r#peninc` reports receipt at the interview, but `r#ipen` covers the previous calendar year, so at t0 receipt had often started after that year. Of the 227 cases dropped by the positive-income step, 222 (DB 154, DC 68) had zero income at t0 and positive income at t0+1; among the cases kept, the median t0/t0+1 ratio was 0.89 and 38% were below 0.75. The outcome now uses t0+1 only, which raises the sample before trimming from 792 to 946 DB and from 354 to 422 DC.
