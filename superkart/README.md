# SuperKart — Sales Forecasting and Model Deployment

**Project:** Sales forecasting and model deployment for SuperKart, a retail chain
**Course:** Model Deployment, Post Graduate Program in AI/ML, UT Austin McCombs
**Dates:** Jun 2026 – Jul 2026
**Grade:** 60/60
**Notebook:** [SuperKart_Full_Code.ipynb](./SuperKart_Full_Code.ipynb) — 190 cells, run in Google Colab

## Problem

SuperKart runs supermarkets and food marts across various tier cities. To optimise inventory management and plan regional sales strategies, it wants to accurately forecast the sales revenue of its outlets for the upcoming quarter.

The task was not just to build a predictive model, but to develop and deploy a forecasting solution that could be integrated into SuperKart's decision-making systems and used across its network of stores.

Features include product weight, sugar content, allocated display area, product type, product MRP (maximum retail price), store ID, store establishment year, store size, store location city type (Tier 1 / 2 / 3), and store type. Target: total product-store sales.

## Approach

**Primary metric:** RMSE (Root Mean Squared Error), with MAE and R² as supporting metrics.

**Models:** Random Forest and Gradient Boosting, each built as a baseline, then tuned with RandomizedSearchCV (3-fold cross-validation).

**Preprocessing:** feature engineering, outlier detection and treatment, and a scikit-learn pipeline with imputation, scaling, and one-hot encoding.

## Final model — Tuned Random Forest

| Model | Test RMSE | Cross-validated RMSE |
|---|---|---|
| Random Forest (baseline) | 277.53 | — |
| **Random Forest (tuned)** | **277.62** | **285.80** |
| Gradient Boosting (tuned) | — | 295.22 |

The baseline Random Forest was marginally lower on the single test split (by 0.09), but the tuned Random Forest was chosen because it had the lowest cross-validated RMSE — a more reliable estimate of how well it generalises — with a small train-test gap, suggesting limited overfitting.

**Final test performance (Tuned Random Forest):**
- RMSE: **277.62** — typical prediction error of about 278 sales units
- MAE: **105.84** — predictions differ from actual sales by about 106 units on average
- R²: **0.9325** — the model explains about 93.25% of the variation in outlet sales

The final model was saved as a serialized pipeline and reloaded to verify that the reloaded predictions matched the originals.

## What drives sales?

- **Product MRP is by far the strongest driver** — about 45.5% of the Random Forest feature importance. Higher-priced products generally show higher sales values.
- **Product Weight** is second (about 10.1%).
- Store characteristics matter too: store size, store age, store type (departmental stores highest, food marts lowest), and store location (Tier 1 highest, Tier 3 lowest).
- Store-specific differences exist — for example, OUT003 had the highest average sales and OUT002 the lowest.

## Deployment — what was built, and what was not finished

A Flask backend was built in the notebook to serve the saved model, with endpoints to confirm the API is running, check its health, and return a sales prediction from product and store attributes. A Streamlit frontend was also planned for an interactive UI. The deployment files were prepared, and the Flask API was tested locally and returned successful responses.

**Live deployment to Hugging Face Docker Spaces was not completed, because Docker Spaces moved to a paid subscription model.** That is why there is no live demo link for this project. The notebook documents this in its deployment section. The forecasting model and the deployment code are in the notebook, ready to deploy on a free alternative or a paid Space if needed.

The dataset and the saved model file are not included in this repository — they were provided / generated for the course project.

## Business recommendations

- Optimise product pricing — pricing is the strongest sales driver
- Improve inventory planning using the forecast, by product and store
- Prioritise high-performing stores and customise strategies by store location and type
- Review shelf space allocation — allocated area had a comparatively weak relationship with sales
- Use predictive analytics for decision-making across the store network

## How to run

Open `SuperKart_Full_Code.ipynb` in Google Colab or Jupyter. It installs the libraries, loads the SuperKart sales dataset, runs EDA and preprocessing, builds and tunes the Random Forest and Gradient Boosting models, selects the final model, saves it, and builds the Flask deployment code.

## Skills

Model Deployment, Sales Forecasting, Machine Learning, Regression Analysis, Flask, Streamlit, Docker, API Development, Python, scikit-learn, Random Forest, Hugging Face

LinkedIn project: https://www.linkedin.com/in/akanksha-n-4006852a4/details/projects/
