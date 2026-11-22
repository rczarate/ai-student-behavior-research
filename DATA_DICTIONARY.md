# Data dictionary — synthetic portfolio dataset

This dictionary documents the **variables in this reconstructed portfolio**, not a verified codebook for the original Challenge Success surveys. Original-style item names are retained because they appear in the research scripts. **Exact question wording, anchors, and comparability across original survey waves have not been verified** and should not be inferred from these labels. All observations and values in this repository are synthetic.

## Why the full survey questions are not included

This public portfolio focuses on demonstrating my analytical workflow rather than republishing the original survey instruments. The surveys were administered through a research project involving participating schools, and I have not established permission to redistribute the full questionnaire text. To respect potential instrument-use and redistribution restrictions, and to avoid disclosing materials associated with participating schools, I have omitted the exact question wording. This does **not** mean that every question is confidential or copyrighted, or that sharing is necessarily prohibited; permissions would need to be confirmed separately. The item labels below are representative of those used in my original scripts, while **all student responses are synthetic**. Descriptions summarize broad constructs rather than quote or invent question wording.

**Question wording status for every original-style item below:** not reproduced; see the general construct description instead.

## File structure and availability

- `data/school_year_exports/Site_[A-C]_[2013|2019|2023].csv`: nine fictional school-year files, each with two fabricated export-metadata rows before the student records.
- `data/synthetic_combined_clean.csv`: 1,047 fictional student records after removal of metadata rows and exclusions. Notebook 01 regenerates it.
- `school`: fictional site label (`Site_A`, `Site_B`, `Site_C`), added during cleaning.
- `year`: fictional survey wave (2013, 2019, 2023), added during cleaning.
- `StartDate`: fabricated export field; **not a real student timestamp**.
- Historical files contain non-AI survey items. `AIUse`, `TasksAI_1`–`TasksAI_6`, and `AllowAI_1`–`AllowAI_6` are populated **only in fictional 2023 files**; earlier combined-file entries are missing.

## Original-style survey item columns

| Column(s) | General domain represented | Interpretation / caution |
|---|---|---|
| `cheat33`, `cheat34`, `cheat35`, `cheat36`, `cheat37`, `cheat39`, `cheat40`, `cheat41`, `cheat42`, `cheat44`, `cheat45`, `cheathwk` | Academic-integrity/cheating-frequency items | Synthetic responses coded 1–4; the reconstruction treats 1 as the reference/never category and 2–4 as any reported occurrence. Verify exact original wording before describing individual items. |
| `tch21`, `tch22`, `tch23`, `tch24`, `tch26`, `tch27`, `tch28`, `tch29` | Teacher-support items | Synthetic 1–5 scale; `tch24` is reversed for the illustrative composite. Original reverse-coding instructions are not independently verified. |
| `worry77`, `worry78`, `worry79`, `worry80`, `worry82`, `worry84`, `worry85` | Academic-worry items | Item-level synthetic responses; the portfolio uses these seven named columns. The original scripts also refer to the wider range `worry77:worry85`, which should not be assumed equivalent to this subset. |
| `eng71`, `eng72`, `eng73`, `engn1` | Behavioral engagement | Four item-level inputs to `beh_mn`. |
| `eng74`, `engn2`, `engn3` | Affective engagement | Three item-level inputs to `aff_mn`. |
| `engn4`, `engn5`, `engn6`, `engn7` | Cognitive engagement | Four item-level inputs to `cog_mn`. |
| `phth131b`, `phth131c`, `phth131d`, `phth131e`, `phth131f`, `phth131g`, `phth131h` | Physical-health/symptom items | Synthetic item responses summed in the analysis; verify original item coding before substantive interpretation. |
| `hwkweek1`, `hwkuse`, `hwkbusy` | Homework/workload-related items | Synthetic response values; treated as separate predictors, not one scale. |
| `gender16`, `eth159` | Demographic survey items | Synthetic categorical codes. Regression notebook treats them as factors; original category definitions and codebook are not reproduced. |
| `AIUse` | AI-use survey item | Synthetic 2023 only. Exact original response categories not verified. |
| `TasksAI_1`–`TasksAI_6` | Frequency of AI use for six school-related tasks | Synthetic 2023 only. Codes are illustrative; 1 is treated as the reference/never category for binary recoding. |
| `AllowAI_1`–`AllowAI_6` | Perceived acceptability of AI use for six tasks | Synthetic 2023 only. Binary recoding in this demo distinguishes code 1 from other observed codes; **do not interpret this as an empirically verified acceptable/unacceptable split**. |

## Variables constructed in notebook 01

These variables are **derived in analysis from survey items**, following the structure of the original R scripts. This does not claim that the author developed or validated the underlying questionnaire instruments.

| Constructed variable | Calculation in this portfolio |
|---|---|
| `cheat39bin` | 0 if `cheat39 == 1`; 1 if `cheat39` is 2, 3, or 4. |
| `cheathwkbin` | 0 if `cheathwk == 1`; 1 if `cheathwk` is 2, 3, or 4. |
| `tch24_r` | `6 - tch24` (illustrative reverse coding for a 1–5 scale). |
| `mean_values_cht` | Row mean of the 12 cheating items listed above. |
| `mean_values_tchsup` | Row mean of `tch21`, `tch22`, `tch23`, `tch26`, `tch27`, `tch28`, `tch29`, and `tch24_r`. |
| `mean_values_wor` | Row mean of `worry77`, `worry78`, `worry79`, `worry80`, `worry82`, `worry84`, and `worry85`. |
| `mean_values_phth` | Row sum of `phth131b` through `phth131h`. |
| `beh_mn` | Row mean of `eng71`, `eng72`, `eng73`, `engn1`. |
| `aff_mn` | Row mean of `eng74`, `engn2`, `engn3`. |
| `cog_mn` | Row mean of `engn4`, `engn5`, `engn6`, `engn7`. |
| `TasksAI_1_bin`–`TasksAI_6_bin` | For each task: 0 when original item equals 1; 1 for other nonmissing values; NA if missing. |
| `AllowAI_1_bin`–`AllowAI_6_bin` | For each item: 0 when original item equals 1; 1 for other nonmissing values; NA if missing. |

The source scripts also constructed `tasksai_mean`, `allowai_mean`, and additional alternative recodes/model specifications. These are **not** included as columns in this smaller portfolio reconstruction; their omission should not be interpreted as an omission from the original research.

## Data cleaning and interpretation notes

1. Each fictional school-year export includes two non-response metadata rows. Notebook 01 removes them using `slice(-1:-2)`, matching the original code style.
2. Notebook 01 separately excludes rows with `cheat39` outside 1–4. This is an **illustrative** inclusion rule, not a full recreation of original consent, eligibility, or complete-case criteria.
3. Responses are converted to numeric after metadata rows are removed, and school-year files are combined with `bind_rows()`.
4. This dataset consists of independent fictional cross-sections, **not linked student longitudinal records**.
5. Missing AI responses in 2013 and 2019 reflect survey-instrument availability, not student nonresponse.
6. All regression coefficients, statistical tests, correlations, reliability estimates, and descriptive differences generated from these data are **fictional**. They do not reproduce or estimate the original research findings.
