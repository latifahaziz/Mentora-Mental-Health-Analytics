<p align="center"><img src="assets/mentora_logo.png" alt="Mentora logo" width="320"></p>

# Mentora: what is linked to seeking mental health treatment in tech?

Mentora analyses a public survey of 1,259 people, mostly in the technology industry, to find which personal and workplace factors are linked to having sought mental health treatment. The aim is to help employers plan support for their workforce as a whole.

**The main recommendation:** before buying new benefits, make the existing ones clear. One in three respondents doesn't know whether their employer offers mental health benefits, and two in three don't know whether their anonymity is protected.

## Key findings

| Finding | Evidence |
|---|---|
| Family history has the clearest link among the background factors | 74% with a family history sought treatment, against 35% without |
| Knowing the care options matters | 69% of people who know them sought treatment, against 41% who don't |
| Employer benefits are linked to treatment | 64% with benefits, 48% without, 37% of those who don't know |
| Treatment is far more common where a condition affects work | 85% where it often interferes, against 14% where it never does |

![Share of respondents who sought treatment, by family history, employer benefits and work interference](assets/treatment_by_factor.png)

These are associations. The survey cannot show what causes what.

## How well can it be predicted?

| Factors used (logistic regression) | Cross-validated accuracy | Test accuracy |
|---|---|---|
| Always guess the same answer (baseline) | 50.5% | 50.4% |
| Background factors only | **69.9%** | **73.2%** |
| Background factors and work interference | 81.8% | 84.8% |

The higher score is less useful than it looks. The work interference question applies only to people with a condition, and that question alone reaches 83%. The background model is the fairer result. A random forest performed about the same in both cases.

## Approach

1. **Data definitions:** checked each key column against the survey's own questions.
2. **Cleaning:** kept ages 18 to 70 (1,250 responses), grouped 49 different gender entries and labelled unanswered questions.
3. **Analysis:** chi-square tests, with Cramér's V to show how strong each link is.
4. **Modelling:** logistic regression and random forest, repeated 5-fold cross-validation, a 20% test set and a baseline.
5. **Interpretation:** odds ratios with 95% bootstrap intervals.
6. **Grouping:** K-Means was tested, but the groups overlap too much to use (silhouette score of 0.14 or less).

## Limits

- The survey is from 2014, respondents chose to take part, and 79% are men.
- It records whether someone ever sought treatment, perhaps before their current job.
- The model finds 89% of the women who sought treatment but only 63% of the men. It should not be used to judge individuals.

## Revision, December 2026

The original course version misread the `seek_help` column as the person seeking help. The survey asked whether the employer provides resources on how to seek help. This revision corrects that finding, replaces a chart that used simulated values, adds cross-validation and removes claims the data does not support. Section 9 of the notebook lists every change.

## Run it

1. Download `survey.csv` from [Kaggle](https://www.kaggle.com/datasets/thedevastator/mental-health-in-tech-survey) and place it beside the notebook. The data is not included here.
2. Install the packages: `pip install -r requirements.txt jupyter`
3. Open `Mentora.ipynb` and run all cells. The last code cell checks that the main numbers quoted in the text match the data.

**Tools:** Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

## Team and contributions

Data Science course project, Bachelor of Computer Science, King Faisal University (2025).

Team: Hissah Almuhaysh, Latifah Alhafith, Fatima Albagshi, Ghadeer Al Dhamen and Aisha Alahmed.

**Latifah Alhafith** co-led the preliminary analysis (exploratory analysis and chi-square hypothesis testing) with a teammate, built the project's visualisations, and contributed across the other sections, including modelling, evaluation and the final report.
