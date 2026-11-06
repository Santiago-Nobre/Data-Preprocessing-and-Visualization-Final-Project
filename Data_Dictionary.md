# Data Dictionary

One row per feature in the ABT (`ABT_city_hospital.csv`, one row per patient, indexed by `patient_id`), in the format from the team split: feature name | definition | how it was calculated | owner.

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
