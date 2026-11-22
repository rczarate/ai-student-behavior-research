# AI Use, Academic Integrity, and Student Engagement

## Project Overview
This repository demonstrates selected data preparation and statistical analysis methods from my research on student academic integrity, engagement, and AI use in high schools.

The original research involved multiple schools, survey years, and student-level measures. This public portfolio uses synthetic student responses while retaining representative survey variable names, constructed measures, and analytical approaches from the original research.

## Repository Structure
- `01_Data_Preparation.Rmd` — Data cleaning, recoding, merging school-year datasets, and constructing composite measures.
- `02_Survey_Comparisons_and_Scales.Rmd` — Comparisons across schools and years, reliability analysis, and correlations.
- `03_AI_and_Cheating_Regression.Rmd` — Linear regression, logistic regression, sensitivity analyses, and exploratory multilevel modeling.
- `04_Model_Comparisons_and_Sensitivity.Rmd` — Nested specifications, VIF/GVIF, school-specific models, six-task comparisons, and model limitations.
- `DATA_DICTIONARY.md` — Survey variable descriptions, coding, and constructed measures.
- `data/` — Synthetic survey datasets used for the demonstration.

## Data and Research Transparency
All student-level responses in this repository are synthetic. The original research included additional schools, survey years, observations, and variables not represented in this demonstration.

Original survey variable names are retained where applicable, but the exact questionnaire wording is not reproduced because permission to redistribute the research instruments has not been established.

The statistical results generated from these synthetic data are illustrative and should not be interpreted as findings from the original research.
## Recommended order and analytical steps

1. **01 Data Preparation:** Import nine synthetic school-year exports, remove export metadata, filter/convert responses, derive composite measures, and save the combined analysis file.
2. **02 Survey Comparisons and Scales:** Compare schools and years, evaluate internal consistency, visualize distributions, examine correlations, and explore engagement factors and AI-task attitudes.
3. **03 AI and Cheating Regression:** Estimate cheating-composite models, compare binary AI-task outcomes, and examine demographic controls and an optional school-level illustration.
4. **04 Model Comparisons and Sensitivity:** Compare nested specifications, check predictor overlap and VIF, fit school-specific models, and assess adjusted versus unadjusted associations.

All data and coefficients are synthetic. This portfolio illustrates methods from the author's original exploratory scripts and does not reproduce the original empirical results. Run notebooks in order from the project root.
