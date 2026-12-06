# EasyVisa — Visa Approval Facilitation

**Project:** Visa approval prediction for the U.S. Office of Foreign Labor Certification (OFLC)
**Course:** Advanced Machine Learning — Ensemble Techniques and Model Tuning, Post Graduate Program in AI/ML, UT Austin McCombs
**Dates:** Feb 2026 – Mar 2026
**Grade:** 59/60
**Notebook:** [EasyVisa_Full_Code.ipynb](./EasyVisa_Full_Code.ipynb) — 202 cells, run in Google Colab

## Problem

U.S. businesses face high demand for talent, including foreign workers. The Office of Foreign Labor Certification (OFLC) processes job certification applications for employers seeking to bring foreign workers to the U.S. In FY 2016 alone, OFLC processed 775,979 employer applications for 1,699,957 positions — up 9% on the previous year — and reviewing every case manually was becoming a tedious task.

EasyVisa was hired for data-driven solutions. The task: build a classification model that shortlists candidates with a higher chance of visa approval, and recommend a suitable profile for applicants whose visa should be certified or denied, based on the drivers that significantly influence case status.

Features include continent, education, job experience, job training requirement, number of employees, year of company establishment, region of employment, prevailing wage, wage unit, and full-time position. Target: `case_status` — Certified or Denied.

## Approach

Six models, each built on three versions of the data, then hyperparameter tuning on the top models:

**Models:** Logistic Regression, Decision Tree, Random Forest, Bagging Classifier, AdaBoost, XGBoost

**Sampling strategies:** original data, oversampled (SMOTE), undersampled (RandomUnderSampler)

**Primary metric:** F1-score for the certified class — the data is imbalanced, and both precision and recall matter: catching eligible candidates (recall) while minimising incorrect approvals (precision).

**Tuning:** GridSearchCV (5-fold, scoring = F1) on AdaBoost, Logistic Regression, Logistic Regression (oversampled), and XGBoost.

Before tuning, the top models already scored F1 above 0.80. AdaBoost (original) led with F1 0.815 and recall 0.887. Original and oversampled data performed better than undersampled data, especially on recall for approved cases.

## Final model — XGBoost (tuned)

Best parameters: learning rate 0.01, 150 estimators, max_depth 5, subsample 0.8, colsample_bytree 0.8 — best CV F1 0.8204.

| | Validation | Test |
|---|---|---|
| F1-score (certified) | 0.822 | 0.825 |
| Recall (certified) | 0.931 | 0.939 |
| Precision (certified) | 0.736 | — |
| Accuracy | — | 0.73 |

On the test set the model correctly identified 3,192 approvals with only 209 missed. It is biased toward predicting approval, which is what the business wants for shortlisting — but it struggles with denials (class 0 recall 0.32, 1,142 false positives), so threshold adjustment or further class balancing would be needed if reducing false approvals mattered more.

## What drives approval?

Top features from the tuned XGBoost model:
1. **Annual wage** — most influential, followed by number of employees and age of company
2. Company size and age — larger, more established employers are stronger cases
3. Job experience and region (e.g. Midwest)
4. Education level, continent, and job training requirement mattered less

The model can assign an approval probability score to each application, so OFLC can shortlist high-likelihood candidates first and spend manual review time where it matters most.

## How to run

Open `EasyVisa_Full_Code.ipynb` in Google Colab or Jupyter. It installs the libraries, loads the visa applications dataset, runs EDA and preprocessing, builds all six models on the three sampling strategies, tunes the top four with GridSearchCV, and evaluates the final XGBoost model on validation and test data. The dataset is not included in this repository — it was provided for the course project.

## Skills

Machine Learning, Ensemble Methods, XGBoost, AdaBoost, Random Forest, Hyperparameter Tuning, SMOTE, Classification, Python, scikit-learn

LinkedIn project: https://www.linkedin.com/in/akanksha-n-4006852a4/details/projects/
