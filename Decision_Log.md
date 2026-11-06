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
