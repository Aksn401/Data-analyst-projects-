# Personal Loan Campaign — Predicting Personal Loan Acceptance

**Project:** Personal loan campaign targeting for AllLife Bank
**Course:** Machine Learning, Post Graduate Program in AI/ML, UT Austin McCombs
**Dates:** Jan 2026 – Feb 2026
**Grade:** 60/60
**Notebook:** [Personal_Loan_Full_Code.ipynb](./Personal_Loan_Full_Code.ipynb) — 134 cells, run in Google Colab

## Problem

AllLife Bank is a mid-sized, fast-growing U.S. bank. It has a large base of liability customers (depositors) but too few asset customers (borrowers). To grow profitably through interest income, it must convert existing depositors into personal loan customers.

Last year's pilot campaign converted 9% of customers. The retail marketing department wants a data-driven approach to target the right customers, improve the campaign success rate, optimise marketing spend, and grow customer lifetime value.

## Data

Customer demographics and behaviour: age, experience, income, ZIP code, family size, average credit card spending (CCAvg), education level, mortgage value, securities account, CD account, online banking use, and credit card use with another bank. Target: `Personal_Loan` — did the customer accept the personal loan offered in the last campaign? (0 = No, 1 = Yes).

Only **9.6%** of customers accepted a loan, so this is an **imbalanced classification** problem. Accuracy alone is misleading — a model predicting "no" for everyone would score 90.4% accuracy while identifying no loan acceptors at all. **Recall for class 1 (loan acceptors) is the key metric.**

## Approach

Two model families, compared on the test set, with GridSearchCV tuning:

1. **Logistic Regression** — accuracy ~96%, class 1 precision 0.78–0.86, recall 0.64–0.70, F1 0.70–0.77, ROC-AUC 0.96
2. **Decision Tree** — default, pre-pruned, and post-pruned variants

| Model | Accuracy | Precision (class 1) | Recall (class 1) | F1 (class 1) |
|---|---|---|---|---|
| Logistic Regression | 96% | — | — | — |
| Decision Tree (default) | 98.9% | — | 0.96 | — |
| **Decision Tree (post-pruned)** | **99.1%** | **94.8%** | **95.8%** | **0.95** |

## Final model — Decision Tree (post-pruned)

Selected as the final model for the best overall performance across accuracy, precision, recall, and F1. Decision trees captured the non-linear relationships in customer attributes better than logistic regression.

**What drives acceptance** — the pruned tree mainly uses Income, Credit Card Spending (CCAvg), CD Account, Education Level, and Family Size:
- Higher income and higher credit card spending → more likely to accept
- Customers who already have a CD Account are highly likely to accept
- Larger family size and higher education also raise the chance of accepting
- Even among high-income customers, low credit card usage can mean rejection — high income *and* high spending together is the most likely group

## Business recommendations

- Target high-income, high credit card spending customers first, and customers with higher education and larger families
- Offer customised loan offers to heavy credit card spenders
- Contact the right customers instead of everyone — lower marketing cost, higher conversion, and a better-quality loan portfolio

## How to run

Open `Personal_Loan_Full_Code.ipynb` in Google Colab or Jupyter. It installs the libraries, loads the AllLife Bank customer dataset, runs EDA and preprocessing, builds and compares the logistic regression and decision tree models, and evaluates the final post-pruned tree. The dataset is not included in this repository — it was provided for the course project.

## Skills

Machine Learning, Classification, Decision Trees, Logistic Regression, Imbalanced Data, Hyperparameter Tuning, Python, scikit-learn

LinkedIn project: https://www.linkedin.com/in/akanksha-n-4006852a4/details/projects/
