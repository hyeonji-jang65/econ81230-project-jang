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

## 3. Robustness check candidates

- [ ] Restrict t1–t0 gap to ≤ 3 waves
- [ ] Outcome = mean of t0 and t0+1 (`ln_pen_avg`; requires positive income at both waves)
- [ ] Exclude respondents whose outcome is RAND-imputed (flag `r#ifpen` at the outcome wave t0+1, exported as `ifpen_t0n`; 97 DB / 43 DC had some imputation at t0)
- [ ] Multiple DB plans allowed (DB)
- [ ] Single DC plan only (DC)
- [ ] Exclude the respondent flagged by the new-employer tenure check
- [ ] Sample without job-history verification
- [ ] Keep cases with a DB plan on an earlier employer (`EXCLUDE_PRIOR_DB = False`)
- [ ] Exclude cases flagged by the longest-job tenure check (`flag_bridge`)
- [ ] Exclude SSDI / disability recipients (reference code drops them)

## 4. Variable notes (checked against the RAND codebook)

- Occupation/industry: current-job codes `r#jcocc` (1980 census, waves 1–16), `r#jcoccb` (2000, waves 7–16), `r#jcoccc` (2010, waves 10–16); industry `r#jcind` / `r#jcindb` (2002) / `r#jcindc` (2007). The reference code uses `r#jlocc` (longest job); we use the current job at t1.
- Cognition: `r#cog27` (27-point, mode-adjusted, waves 3–15) instead of `r#cogtot` (waves 3–13 only).
- `h#atotb` is labelled "Total of all assets" in the codebook.

## 5. Changes made and what did not work

- **Outcome timing (2026-12-04).** The first version averaged `r#ipen` over t0 and t0+1 and required positive income at both waves. `r#peninc` reports receipt at the interview, but `r#ipen` covers the previous calendar year, so at t0 receipt had often started after that year. Of the 227 cases dropped by the positive-income step, 222 (DB 154, DC 68) had zero income at t0 and positive income at t0+1; among the cases kept, the median t0/t0+1 ratio was 0.89 and 38% were below 0.75. The outcome now uses t0+1 only, which raises the sample before trimming from 792 to 946 DB and from 354 to 422 DC.
