# Gender Classification and Bias in Machine Learning Hiring Models

IS 308 final project (Package 1: Gender, Classification, and Machine Learning).

**Research question:** Does removing gender from a logistic regression hiring model reduce the gap in predicted hiring rates between male and female applicants, and do potential gender proxies contribute to that gap?

## Files

| File | What it is |
|---|---|
| `analysis.ipynb` | Full analysis: EDA, data preparation, both experiments, error rates, bootstrap confidence intervals, and all figures. Outputs are saved, so it can be read without running it. |
| `recruitment_data.csv` | Synthetic dataset of 1,500 applicants ("Predicting Hiring Decisions in Recruitment Data" by Rabie El Kharoua, Kaggle). |
| `figures/` | Figures 1–7 used in the paper, plus three extra figures from the notebook. |

## Models

| Model | Removed input features |
|---|---|
| A | None |
| B | Gender |
| C | Gender, PreviousCompanies |
| D | Gender, PersonalityScore |
| E | Gender, ExperienceYears |
| F | Gender, PreviousCompanies, PersonalityScore, ExperienceYears |

Experiment 1 compares B to A. Experiment 2 compares C–F to B.

## Running it

Requires Python with pandas, NumPy, scikit-learn and matplotlib. Keep `recruitment_data.csv` in the same folder as the notebook and run all cells. The train/test split and bootstrap both use a fixed seed (42), so the results are reproducible.

Dataset source: https://www.kaggle.com/datasets/rabieelkharoua/predicting-hiring-decisions-in-recruitment-data
