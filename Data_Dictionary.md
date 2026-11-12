# Data Dictionary

One row per feature in the ABT (`ABT_city_hospital.csv`, one row per patient, indexed by `patient_id`), in the format from the team split: feature name | definition | how it was calculated | owner.

The ABT is built in Part B of `City_Hospital_Final.ipynb` from the merged, cleaned visit table (10,000 visits after the 8 exact duplicates are removed). It has 500 rows and 32 features: 12 from Person 1, 8 from Person 2, 7 from Person 3 and 5 from Person 4, with no missing values. All ranges below come from that merged run.

To read the file, use `pd.read_csv("ABT_city_hospital.csv", index_col="patient_id", keep_default_na=False, na_values=[""])`. With pandas' default settings, the text "None" in `family_history` (99 patients) and `insurance_provider` (90 patients) is read as missing, although it is a real value: no family history of these diseases, and no insurance.

## Person 1

Built by `features_profile(df)` from the visit table after `clean_profile(df)`. See the Person 1 section of [Decision_Log.md](Decision_Log.md) for how each column was cleaned.

| Feature | Definition | How it was calculated | Owner |
|---|---|---|---|
| `age` | Patient's age, in years | The patient's age on their visits, which is the same on every visit after cleaning. Ages above 110 were corrected from the patient's valid visits, or imputed by removing an extra leading 1 when there was none (see `flag_age_imputed`). | Person 1 |
| `age_group` | Patient's age band: 0-17, 18-34, 35-49, 50-64 or 65+ | `pd.cut` of `age` with the shared `AGE_BINS` and `AGE_LABELS` (each band includes its lower bound) | Person 1 |
| `gender` | Patient's gender: Male, Female or Other | The patient's most frequent value across visits | Person 1 |
| `city` | Patient's city of residence | The patient's city, which is the same on every visit | Person 1 |
| `profession` | Patient's profession | The patient's most frequent value across visits. Patients under 18 are always Student (see `flag_profession_corrected`). | Person 1 |
| `family_history` | Diseases in the patient's family history, or "None" | The patient's value, which is the same on every visit. "None" is a real value, not missing. | Person 1 |
| `education` | Patient's highest education level | The patient's most frequent value across visits, which also fills blank visits | Person 1 |
| `marital_status` | Patient's marital status | The patient's most frequent value across visits | Person 1 |
| `income` | Patient's approximate annual income | The median of the patient's income across visits. Blank incomes and incomes above 200,000 were first replaced with the patient's median. 0 means no income. | Person 1 |
| `income_group` | Patient's income band: No income, Low, Lower-middle, Upper-middle or High | No income if `income` is 0. Otherwise the patients with an income are split into 4 equal-sized groups by `income` (`pd.qcut`). Current cutoffs are about 42,240, 44,800 and 47,400. | Person 1 |
| `flag_age_imputed` | True if the patient's age is imputed rather than recorded | True if any of the patient's visits has `flag_age_imputed`, meaning they had no valid age (4 patients) | Person 1 |
| `flag_profession_corrected` | True if the patient's profession was corrected to Student | True if any of the patient's visits has `flag_profession_corrected`, meaning an under-18 listed with an adult job (6 patients) | Person 1 |

## Person 2

Built by `features_visits(df)` from the visit table after `clean_visits(df)`. See the Person 2 section of [Decision_Log.md](Decision_Log.md) for how each column was cleaned. All recency features use the shared reference date, 1 July 2024 (`REFERENCE_DATE`).

| Feature | Definition | How it was calculated | Owner |
|---|---|---|---|
| `visit_count` | Number of visits the patient made between January and June 2024 | The number of the patient's rows in the visit table, after the 8 exact duplicates were removed. The 57 pairs of visits with the same patient, date and department are real repeat visits and are both counted. Ranges from 9 to 39 (mean 20). | Person 2 |
| `visit_n_departments` | Number of different departments the patient visited | The number of unique values of `department` across the patient's visits. Ranges from 5 to 13. | Person 2 |
| `visit_top_department` | The department the patient visited most often | The department with the most visits. 167 patients have a tie, which is broken by the department visited most recently, then alphabetically (only 1 patient needs the alphabetical rule). | Person 2 |
| `visit_top_department_share` | Share of the patient's visits that were in their top department, from 0 to 1 | Visits in `visit_top_department` divided by `visit_count`. Ranges from 0.11 to 0.45 (median 0.20), so most patients spread their visits across many departments. | Person 2 |
| `visit_avg_duration` | Patient's average consultation duration, in minutes | The mean of `duration_min` across the patient's visits. The 10 durations above 120 minutes were set to missing in `clean_visits` and are skipped by the mean, so those patients get the average of their other visits. Ranges from about 48 to 86. | Person 2 |
| `visit_days_since_first` | Days from the patient's first visit to 1 July 2024 | `REFERENCE_DATE` minus the patient's earliest `visit_date`, in days. Ranges from 126 to 182. | Person 2 |
| `visit_days_since_last` | Days from the patient's last visit to 1 July 2024 (recency) | `REFERENCE_DATE` minus the patient's latest `visit_date`, in days. A low value means a recent visit. Ranges from 1 to 53 (median 6.5). | Person 2 |
| `visit_per_month` | Patient's average number of visits per month | `visit_count` divided by the months from the first visit to `REFERENCE_DATE` (`visit_days_since_first` / 30.44, the average month length). This uses each patient's own active period, so the 17 patients who start in February are not undercounted. Almost the same as `visit_count` (correlation 0.97), because 483 patients start in January. | Person 2 |

The visit-level flag `flag_duration_invalid` (True for the 10 visits whose recorded duration was above 120 minutes) stays on the visit table and is not an ABT feature. Its effect on the ABT is only through `visit_avg_duration`.

## Person 3

Built by `features_money(df)` from the visit table after `clean_money(df)`. See the Person 3 section of [Decision_Log.md](Decision_Log.md) for how each column was cleaned. Every visit's coverage follows the provider rule: coverage = price × the provider's rate (Provider A 80%, B 90%, C 70%, D 100%, None 0%). Out-of-pocket is price − coverage on each visit (the team's shared definition). Amounts are in pounds (£), over January to June 2024.

| Feature | Definition | How it was calculated | Owner |
|---|---|---|---|
| `insurance_provider` | Patient's insurance provider: Provider A, B, C, D, or None (no insurance) | The patient's provider, which is the same on every visit. Blank providers were filled from the patient's other visits, or, for 2 patients with none on any visit, from the rate their coverage matches. 90 patients have no insurance. | Person 3 |
| `fin_total_price` | Total price of the patient's consultations | Sum of `price` across the patient's visits, after the 7 corrected prices. Ranges from about 1,530 to 6,230 (median 3,253). | Person 3 |
| `fin_avg_price` | Average price of one of the patient's consultations | Mean of `price` across the patient's visits. Ranges from about 126 to 245. | Person 3 |
| `fin_total_coverage` | Total amount paid by the patient's insurer | Sum of `coverage` across the patient's visits. 0 for patients without insurance. | Person 3 |
| `fin_avg_coverage` | Average amount paid by the insurer per consultation | Mean of `coverage` across the patient's visits | Person 3 |
| `fin_total_out_of_pocket` | Total amount the patient paid themselves | Sum of `price − coverage` across the patient's visits. 0 for Provider D patients, up to about 5,656 for patients without insurance (median 611). | Person 3 |
| `fin_avg_out_of_pocket` | Average amount the patient paid themselves per consultation | Mean of `price − coverage` across the patient's visits | Person 3 |

A "share of the cost covered by insurance" feature is left out on purpose: because coverage is always price × the provider's rate, it would only repeat `insurance_provider` as a number. The visit-level flags `flag_provider_imputed`, `flag_price_corrected`, `flag_coverage_imputed` and `flag_coverage_corrected` stay on the visit table and are not ABT features, because every corrected value is exact or follows the provider rule.

## Person 4

Built by `features_satisfaction(df)` from the visit table after `clean_satisfaction(df)`. Ratings of 6 are missing at this point, so they are left out of every feature below.

| Feature | Definition | How it was calculated | Owner |
|---|---|---|---|
| `sat_avg` | Patient's average satisfaction rating (1-5) | Mean of the patient's valid ratings. Ranges from 1.92 to 4.07 (median 3.00). | Person 4 |
| `sat_min` | Patient's lowest satisfaction rating | Minimum of the patient's valid ratings. It is 1 for 487 of the 500 patients and 2 for the other 13, so it varies very little. | Person 4 |
| `sat_low_share` | Share of the patient's ratings that are low, from 0 to 1 | Number of valid ratings of 2 or below (the team's definition of a low rating) divided by the number of valid ratings. Ranges from 0.07 to 0.73 (median 0.40). | Person 4 |
| `sat_n_ratings` | Number of valid ratings the patient gave | Count of the patient's non-missing ratings. Ranges from 9 to 34, so every patient has a satisfaction score. | Person 4 |
| `sat_n_invalid` | Number of the patient's ratings that were out of range | Sum of `flag_satisfaction_invalid` across the patient's visits, meaning ratings of 6 that were set to missing. 372 patients have at least one, and at most 6. | Person 4 |

The visit-level flag `flag_satisfaction_invalid` stays on the visit table and is not an ABT feature. Its effect on the ABT is through `sat_n_invalid`.
