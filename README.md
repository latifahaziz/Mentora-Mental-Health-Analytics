<p align="center"><img src="assets/mentora_logo.png" alt="Mentora logo" width="320"></p>

# Mentora: Predicting Workplace Mental-Health Treatment-Seeking

Mentora is a data science project that predicts whether an employee in the technology industry will seek mental-health treatment, and identifies the workplace and personal factors that drive that decision. The aim is to help employers move from general awareness to targeted, data-driven support.

## Problem

Workplace mental-health support is usually reactive. Without insight into which factors lead employees to seek help, organisations cannot design support that reaches the people who need it most.

**Research question:** Which demographic, workplace and personal factors influence an employee's decision to seek mental-health treatment?

## Dataset

- **Source:** [Mental Health in Tech Survey](https://www.kaggle.com/datasets/thedevastator/mental-health-in-tech-survey) (Kaggle)
- **Size:** 1,259 responses, 28 features
- **Target:** `treatment` (Yes / No), with balanced classes (50.5% / 49.5%)

The dataset is not included in this repository. Download `survey.csv` from Kaggle and place it next to the notebook.

## Approach

1. **Data cleaning:** standardised more than 40 inconsistent gender entries into four categories, removed implausible ages (outside 18 to 70), dropped sparse and free-text columns, and handled missing categorical values.
2. **Exploratory analysis:** examined treatment-seeking against family history, employer benefits and the degree to which mental health interferes with work.
3. **Hypothesis testing:** validated each relationship with chi-square tests of independence.
4. **Modelling:** one-hot encoded 19 candidate features, used a stratified 80/20 train-test split with standard scaling, and compared Logistic Regression with Random Forest.
5. **Segmentation:** applied K-Means clustering to support and risk features to identify employee groups with similar profiles.

## Results

| Model | Accuracy | F1 (seeks treatment) |
|---|---|---|
| Logistic Regression | 0.84 | 0.85 |
| Random Forest | 0.81 | 0.82 |

Logistic Regression was selected for its stronger performance and its interpretability.

**Key findings**

- **Work interference is the strongest predictor.** Treatment-seeking rises from 14% among employees whose mental health never interferes with work to 85% among those for whom it often does.
- **Family history is the second strongest predictor.** 74% of employees with a family history of mental illness sought treatment, compared with 35% of those without (chi-square p < 0.001).
- **Employer benefits enable help-seeking.** 43% of employees whose employer offers mental-health benefits seek help, compared with about 6% of those without, or who do not know.
- **A vulnerable segment exists.** Clustering identified a group combining high risk (family history, frequent work interference) with low support, which should be the priority for intervention.

**Limitation:** about 79% of respondents are male, so results are most reliable for that group.

## Tools

Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn, Jupyter Notebook

## Repository contents

- `Mentora.ipynb`: full pipeline, covering data loading, cleaning, exploratory analysis, hypothesis tests, modelling, clustering and conclusions

## Team and contributions

Data Science course project, Bachelor of Computer Science, King Faisal University (2025).

Team: Hissah Almuhaysh, Latifah Alhafith, Fatima Albagshi, Ghadeer Al Dhamen and Aisha Alahmed.

**Latifah Alhafith** co-led the preliminary analysis (exploratory analysis and chi-square hypothesis testing) with a teammate, built the project's visualisations, and contributed across the other sections, including modelling, evaluation and the final report.
