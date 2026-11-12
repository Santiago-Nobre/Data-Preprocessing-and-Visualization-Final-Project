# Decision Log

One row per data problem, in the format from the team split: column | problem | rows affected | decision | reason.

## Person 1

Columns owned: age, gender, city, profession, family_history, education, marital_status, income. All changes are made in `clean_profile(df)`. No rows are removed.

Row counts are from the raw file (10,008 rows). Removing Person 2's 8 exact duplicates doesn't change any of them, except zero incomes, which drop from 2,172 to 2,169 rows.

| Column | Problem | Rows affected | Decision | Reason |
|---|---|---|---|---|
| age | Patient 1198 is 138 on 21 visits and 38 on one | 21 rows, 1 patient | Correct (to 38) and flag (`flag_age_invalid`) | 138 is impossible and 38 is the patient's only valid age. The error is an extra leading 1. |
| age | Impossible ages (118, 142, 158, 195) with no valid age on any visit | 82 rows, 4 patients | Impute (remove the leading 1: 18, 42, 58, 95) and flag (`flag_age_invalid`, `flag_age_imputed`) | Patient 1198 shows that the extra leading 1 is a real error in this data. Of all the ages that removing one digit could give, only these fit each patient's education and marital status. No visit confirms them, so they are flagged. Patients are kept because the rest of their data is useful. |
| age | Blank | 56 rows, 53 patients | Impute (from the patient's other visits) | Every patient has a valid age on another visit, and age never changes between visits. |
| age | Age 0 | 142 rows, 6 patients | No change | All 6 are in Pre-school, Single and have no income, so they are plausibly babies. |
| gender | Different values on different visits | 10 rows, 5 patients | Correct (to the patient's most frequent value) and flag (`flag_profile_conflict`) | The values flip back and forth rather than changing once, so they are entry errors. There are no ties. |
| marital_status | Different values on different visits | 5 rows, 4 patients | Correct (to the patient's most frequent value) and flag (`flag_profile_conflict`) | All 4 patients are aged 2–11 and Single on almost every visit, with 1–2 stray Married or Widowed visits that flip back. |
| profession | Under-18s listed with an adult job (Retired, Lawyer, Doctor, Teacher), including 2 who switch between Student and Retired | 109 rows, 6 patients | Correct (to Student) and flag (`flag_profession_corrected`; the 2 who switch also get `flag_profile_conflict`) | They are aged 1–11, have no income and have child-level education, and every other patient under 18 is a Student. Keeping the most frequent value instead would make patient 1496, aged 4, Retired. |
| education | Blank | 29 rows, 2 patients (1450, 1451) | Impute (from the patient's other visits) | Both patients have one education level on their other visits. |
| income | Blank | 154 rows, 133 patients | Impute (the patient's median income) | Income changes between visits, every patient has at least 9 visits with an income, and the median isn't pulled up by one extreme value. |
| income | Extreme values, from about 1.1 million to 12 million | 21 rows, 10 patients | Correct (to the patient's median income) and flag (`flag_income_extreme`) | Every other income is at most 113,120 and nothing lies in between, so the cutoff is 200,000. Removing the extra digits would give incomes higher than any other in the data, so we don't guess them. |
| income | Income of 0 | 2,172 rows, 110 patients | No change | After the profession fix, all are Students aged 0–18, so the zeros are real. Before it, the 6 children with adult jobs made 109 of these rows look like errors. |
| city, family_history | Checked for conflicts and inconsistent labels | 0 | No change | No conflicts and no labels that differ only by capitals or spaces. "None" in family_history is a real value, not missing. |
| profession | 12 patients aged 19–21 with professional jobs (Lawyer, Engineer and similar) | 12 patients | No change | Young but possible: all have an undergraduate degree and normal incomes. All other cross-checks pass: Retired patients are 65+, Students are 0–18, education fits age, and nobody under 19 is married, divorced or widowed. |

### Flag columns added

These are on the visit table, one value per visit.

| Flag | Rows | Patients | True when |
|---|---|---|---|
| `flag_age_invalid` | 103 | 5 | The recorded age was above 110. |
| `flag_age_imputed` | 82 | 4 | The age was imputed because the patient had no valid age. |
| `flag_profile_conflict` | 227 | 11 | The patient had different gender, marital status or profession values across visits (all of their visits are flagged). |
| `flag_profession_corrected` | 109 | 6 | An under-18's adult job was changed to Student. |
| `flag_income_extreme` | 21 | 10 | The recorded income was above 200,000 and was replaced with the patient's median. |

## Person 2

Columns owned: patient_id, visit_date, department, duration_min. All changes are made in `clean_visits(df)`, which runs first in the final merge. It is the only function that removes rows.

Row counts are from the raw file (10,008 rows), except where a row says it is counted after removing the exact duplicates.

| Column | Problem | Rows affected | Decision | Reason |
|---|---|---|---|---|
| All 16 columns | Exact duplicates: rows identical in every column | 8 rows, 8 patients | Remove (the extra copy; the original is kept) | All 16 columns match, including duration, price, coverage and satisfaction, so each one is a second copy of the same visit and not a separate visit. Keeping them would count those visits twice. The same 8 rows are found whether the check uses only patient_id, visit_date, department and duration_min or all 16 columns. No patient is lost: there are still 500. |
| patient_id, visit_date, department | Same patient, date and department on 2 rows, but other values differ | 114 rows (57 pairs), 54 patients, counted after removing the exact duplicates | No change (kept as real repeat visits) | Duration and price differ in all 57 pairs, satisfaction in 46 and coverage in 50, while the patient's details never differ. A double entry would repeat the values. Several visits on one day are also normal in this data: 571 rows are a patient's second visit on the same day, in any department. |
| duration_min | Durations far above the normal range (228 to 600 minutes) | 10 rows, 10 patients | Set to missing and flag (`flag_duration_invalid`) | Every department runs from 15 to 120 minutes, and nothing lies between 120 and 228, so 120 is a natural cutoff. The visits themselves are real (normal prices of £155–£308 and normal ratings), so only the duration is removed and the row is kept. The durations are not imputed: `visit_avg_duration` skips missing values, so these patients get the average of their other visits instead of a guessed value. |
| patient_id, visit_date, department, duration_min | Checked for missing values | 0 | No change | None of the 4 columns has a blank. |
| department | Checked for inconsistent labels | 0 | No change | 13 labels, and still 13 when capitals and spaces are ignored. |
| visit_date | Checked for dates outside the study period | 0 | No change | Every date is between 1 January and 30 June 2024, the period the brief describes. |

### Flag columns added

These are on the visit table, one value per visit.

| Flag | Rows | Patients | True when |
|---|---|---|---|
| `flag_duration_invalid` | 10 | 10 | The recorded duration was above 120 minutes and was set to missing. |

## Person 3

Columns owned: price, coverage, insurance_provider. All changes are made in `clean_money(df)`. No rows are removed.

Row counts are from the raw file (10,008 rows). After Person 2 removes the 8 exact duplicates, blank coverage drops from 50 to 49 rows. Nothing else changes.

All decisions use one rule found in the data: on every visit, coverage = price × the provider's rate (Provider A 80%, B 90%, C 70%, D 100%, None 0%). It holds to the penny on all visits except the 8 errors below.

| Column | Problem | Rows affected | Decision | Reason |
|---|---|---|---|---|
| insurance_provider | Blank, for patients with a provider on another visit | 62 rows, 45 patients | Impute (from the patient's other visits) and flag (`flag_provider_imputed`) | Blank means "not recorded", not "no insurance": 92 of the 104 blank visits have a coverage above 0. The blanks look MAR: they are concentrated in ENT (2.9%) and General Practice (2.2%), against less than 0.4% elsewhere, so they are filled from related information rather than a global value. A patient never has two different providers, and on all 62 rows the coverage matches the provider from the patient's other visits. |
| insurance_provider | Blank on every visit | 42 rows, 2 patients (1013, 1014) | Impute (Provider C and Provider B) and flag (`flag_provider_imputed`) | Their coverage is exactly 70% of the price on all 18 visits of patient 1013 and exactly 90% on all 24 visits of patient 1014, which are the rates of Provider C and B. The patients are kept because the rest of their data is complete. |
| insurance_provider | "None" | 1,806 rows, 90 patients | No change | "None" is a real value (no insurance), confirmed by coverage being 0 on every one of these visits that has a coverage recorded. load_data keeps it as text. |
| price | Extreme prices, from about 25,300 to 40,000 | 7 rows, 7 patients | Correct (remove the two extra digits) and flag (`flag_price_corrected`) | The IQR rule on the whole column flags 241 visits, almost all normal Emergency visits, because each department has its own price band (£50–100 up to £200–400). Inside each department it flags only these 7, and every other price is at most 398.74. Each is a normal price with two extra digits ("99" or "00") typed after the third digit (399.18 → 39,999.18). For the 2 insured visits, removing them gives exactly the price their coverage implies, while dividing by 100 does not. The other 5 follow the same pattern and fall inside their department's band. Removing the rows would lose 7 real visits, and capping at the upper fence (about £366–£514) would give prices above every real price of their department. |
| coverage | Blank, patient without insurance | 21 rows | Impute (0) and flag (`flag_coverage_imputed`) | Patients without insurance never have a coverage above 0. |
| coverage | Blank, insured patient (Provider B and D) | 29 rows | Impute (price × the provider's rate) and flag (`flag_coverage_imputed`) | The blanks look MCAR (spread over providers and uncorrelated with price, age, satisfaction or duration). The rule gives the exact value on every other visit, so it is used instead of a mean or median. |
| coverage | Coverage £100, £10 or £4 above the rule, and higher than the price | 6 rows, 6 patients | Correct (to price × the provider's rate) and flag (`flag_coverage_corrected`) | An insurer can't pay more than the consultation price, and the round differences show typing errors. |
| price, coverage | Checked for blanks in price and negative values | 0 | No change | Price has no blanks, and no price or coverage is negative. |

### Flag columns added

These are on the visit table, one value per visit.

| Flag | Rows | Patients | True when |
|---|---|---|---|
| `flag_provider_imputed` | 104 | 47 | The provider was blank and was filled from the patient's other visits or from their coverage rate. |
| `flag_price_corrected` | 7 | 7 | The price was outside its department's IQR fences and two extra digits were removed. |
| `flag_coverage_imputed` | 50 | 33 | The coverage was blank and was filled with price × the provider's rate. |
| `flag_coverage_corrected` | 6 | 6 | The coverage broke the provider rule and was recalculated as price × the provider's rate. |

## Person 4

Columns owned: satisfaction. All changes are made in `clean_satisfaction(df)`. No rows are removed.

Row counts are from the raw file (10,008 rows). None of Person 2's 8 exact duplicates has a rating of 6, so the counts are the same in the merged run.

| Column | Problem | Rows affected | Decision | Reason |
|---|---|---|---|---|
| satisfaction | Rating of 6 on a 1-5 scale | 719 rows, 372 patients (472 in General Practice, 243 in ENT, 4 elsewhere) | Set to missing and flag (`flag_satisfaction_invalid`) | 6 is impossible on the scale. Ratings 1-5 are spread almost evenly in every department, and the 6s sit on top of that, so they are not a hidden 5. Capping to 5 or keeping them would make General Practice and ENT the two best departments (3.6-4.1) only because of the bad values. With them set to missing, General Practice becomes the lowest (2.85) and ENT is average (3.02). We can't know the real rating, so we don't guess one. |
| satisfaction | Checked for blanks and values below 1 | 0 | No change | No blanks, and the minimum is 1. |

### Flag columns added

| Flag | Rows | Patients | True when |
|---|---|---|---|
| `flag_satisfaction_invalid` | 719 | 372 | The recorded rating was outside 1-5 (all were 6) and was set to missing. |
