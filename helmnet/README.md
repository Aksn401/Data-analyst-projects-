# HelmNet — Helmet Detection Using Computer Vision

**Project:** HelmNet, for SafeGuard Corp
**Course:** Introduction to Computer Vision, Post Graduate Program in AI/ML, UT Austin McCombs
**Dates:** May 2026 – Jun 2026
**Grade:** 60/60
**Notebook:** [HelmNet_Full_Code.ipynb](./HelmNet_Full_Code.ipynb) — 82 cells, run in Google Colab

## Problem

Workplace safety in construction sites and industrial plants depends on workers wearing safety helmets. Manual monitoring is error-prone at scale, so SafeGuard Corp needed an automated image-classification model to flag workers without helmets.

Classify images into:
- **With Helmet**
- **Without Helmet**

## Data

- 4,125 images in total
- Test set: 619 images (144 No Helmet, 475 Helmet)
- Exploratory analysis, class-imbalance check, train/validation/test split, and normalisation are in the notebook.

## Models compared (validation accuracy)

| Model | Validation accuracy |
|---|---|
| CNN from Scratch | **93.54%** |
| VGG16 Base + FFNN | 91.60% |
| VGG16 Base | 90.15% |
| VGG16 Base + FFNN + Data Augmentation | 89.82% |

## Final model

**CNN from Scratch** was selected — highest validation accuracy, and fewest overall misclassifications.

Test performance (unseen test set):
- Accuracy: **94.18%**
- Precision / Recall / F1: **94.18%**
- No Helmet: precision 0.90, recall 0.84, F1 0.87
- Helmet: precision 0.95, recall 0.97, F1 0.96
- Correctly classified 121 No Helmet and 462 Helmet images; 23 No Helmet misclassified as Helmet, 13 Helmet misclassified as No Helmet.

## How to run

Open `HelmNet_Full_Code.ipynb` in Google Colab or Jupyter. It installs/imports TensorFlow/Keras, loads the image data, runs EDA, trains the four models, and evaluates the final CNN on the test set. The dataset itself is not included in this repository — it was provided for the course project.

## Skills

Computer Vision, Deep Learning, CNN, Transfer Learning (VGG16), Python, TensorFlow/Keras, Image Analysis, EDA

LinkedIn project: https://www.linkedin.com/in/akanksha-n-4006852a4/details/projects/
