# ReneWind — Wind Turbine Generator Failure Prediction

**Project:** Predictive maintenance for wind turbine generators
**Course:** Introduction to Neural Networks, Post Graduate Program in AI/ML, UT Austin McCombs
**Dates:** Mar 2026 – Apr 2026
**Grade:** 60/60
**Notebook:** [ReneWind_Full_Code.ipynb](./ReneWind_Full_Code.ipynb) — 151 cells, run in Google Colab

## Problem

Wind energy is one of the most developed renewable technologies, and predictive maintenance uses sensor data to predict degradation before a component fails. ReneWind collected sensor data on wind turbine generator failures. If a failure can be predicted accurately and the generator repaired before it breaks, operation and maintenance costs are much lower.

The data is a ciphered / transformed version of the sensor data (the original is confidential): **40 predictors, 20,000 observations in the training set and 5,000 in the test set.** Target: `1` = failure, `0` = no failure.

The business cost of each error is different:
- **True positive** — failure correctly predicted → repair cost
- **False negative** — real failure missed → replacement cost (most expensive)
- **False positive** — failure predicted when there is none → inspection cost (cheapest)

Repair is much cheaper than replacement, and inspection is cheaper than repair — so **missing a failure is the most costly mistake.**

## Evaluation metric

**Recall for the failure class (Class 1) is the primary metric**, because it measures how many real failures are caught. Precision and F1-score are secondary, to keep false alarms in check. Accuracy is not used as the primary metric — the data is imbalanced, so high accuracy can still hide poor failure detection.

## Approach — neural networks, tuned step by step

All models are TensorFlow / Keras feedforward neural networks, with median imputation for missing values and StandardScaler fitted only on training data (to prevent leakage):

| Model | Change | Validation Recall | Validation Precision | Validation F1 |
|---|---|---|---|---|
| Model 0 | Baseline (SGD) | ~0.82 | ~0.96 | ~0.88 |
| Model 1 | More neurons | ~0.81 | ~0.98 | ~0.88 |
| Model 2 | Adam optimizer | ~0.90 | ~0.96 | ~0.93 |
| Model 3 | Adam + 2 hidden layers | ~0.91 | ~0.96 | ~0.93 |
| **Model 4** | **Adam + dropout** | **0.9054** | **0.9901** | **0.9459** |
| Model 5 | Adam + class weight | ~0.92 | ~0.71 | ~0.80 |
| Model 6 | Combined techniques | ~0.91 | ~0.86 | ~0.89 |

Class weights (Model 5) pushed recall highest (~0.92) but dropped precision to ~0.71 with many false alarms (FP = 83), so its F1 fell to ~0.80.

## Final model — Model 4 (Adam + dropout)

Selected for the best balance: highest F1-score (0.9459), high recall, and very high precision — few missed failures and very few false alarms.

**Test set (5,000 unseen observations):**
- Recall: **0.8617**
- Precision: **0.9878**
- F1-score: **0.9205**
- Accuracy: 0.9916 (less relevant, due to class imbalance)

## How to run

Open `ReneWind_Full_Code.ipynb` in Google Colab or Jupyter. It installs TensorFlow 2.19 / scikit-learn 1.6.1, loads the train/test CSVs, runs EDA and preprocessing, then builds and compares Models 0–6 and evaluates the final model on the test set. The train/test CSVs are not included in this repository — they were provided for the course project.

## Skills

Neural Networks, TensorFlow, Keras, Classification, Predictive Maintenance, Imbalanced Data, Python, scikit-learn

LinkedIn project: https://www.linkedin.com/in/akanksha-n-4006852a4/details/projects/
