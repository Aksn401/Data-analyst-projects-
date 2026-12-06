# Data Analyst Projects — Akanksha

Projects from the Post Graduate Program in Artificial Intelligence and Machine Learning: Business Applications, The University of Texas at Austin, McCombs School of Business (Nov 2025 – Jul 2026).

Each folder contains the full Colab notebook for one project, with analysis, modelling and results.

## Projects

- [helmnet](./helmnet/) — **HelmNet: Helmet Detection Using Computer Vision** (May–Jun 2026)
  - Image classification for SafeGuard Corp: With Helmet vs Without Helmet, from 4,125 images.
  - CNN from scratch selected as final model: 93.54% validation accuracy, 94.18% test accuracy.
  - Also tested VGG16 transfer learning (base, base + FFNN, base + FFNN + data augmentation).

- [medical-assistant](./medical-assistant/) — **Medical Assistant: RAG-based AI Medical Assistant** (Apr–May 2026)
  - RAG system grounding Mistral-7B answers in the Merck Manual, with ChromaDB + LangChain.
  - Compared baseline LLM vs prompt engineering vs RAG on 5 clinical questions.
  - RAG averaged 4.0/5 groundedness and 4.2/5 relevance (LLM-as-a-Judge).

- [renwind](./renwind/) — **ReneWind: Wind Turbine Generator Failure Prediction** (Mar–Apr 2026)
  - Predictive maintenance with TensorFlow / Keras neural networks, 40 sensor predictors, 20,000 train / 5,000 test.
  - Final model (Adam + dropout) chosen for best F1: 0.9459 validation, 0.9205 on test (recall 0.8617, precision 0.9878).

- [easyvisa](./easyvisa/) — **EasyVisa: Visa Approval Facilitation** (Feb–Mar 2026)
  - Visa approval classification for OFLC, 6 ensemble models on original / SMOTE / undersampled data, GridSearchCV tuning.
  - Final model XGBoost (tuned): validation F1 0.822, test F1 0.825, test recall 0.939. Top driver: annual wage.

- [personal-loan](./personal-loan/) — **Personal Loan Campaign: Predicting Personal Loan Acceptance** (Jan–Feb 2026)
  - AllLife Bank: convert depositors to personal loan customers, only 9.6% accepted (imbalanced).
  - Final model Decision Tree (post-pruned): accuracy 99.1%, precision 94.8%, recall 95.8%, F1 0.95. Top drivers: income, credit card spending, CD account.

- [superkart](./superkart/) — **SuperKart: Sales Forecasting and Model Deployment** (Jun–Jul 2026)
  - Retail sales forecasting, Tuned Random Forest: test RMSE 277.62, MAE 105.84, R² 0.9325. Top driver: Product MRP (45.5%).
  - Flask backend + Streamlit frontend prepared and tested locally. Live Hugging Face Docker Spaces deployment was not completed — Docker Spaces moved to paid.

- [foodhub](./foodhub/) — **FoodHub: Food Delivery Data Analysis** (Dec 2025–Jan 2026)
  - Python Foundations: 1,898 orders, 17 business questions in Pandas / NumPy / Seaborn.
  - Prep time avg 27.37 min, delivery avg 24.16 min, 10.54% of orders over 60 min, net commission revenue $6,166.30.

All 7 course projects are now in this repository.

## About

Junior Data Analyst based in Wylie, TX. Python, SQL & Machine Learning. UT Austin McCombs AI/ML Graduate. Open to work in Wylie & Dallas, TX.

LinkedIn: https://www.linkedin.com/in/akanksha-n-4006852a4/
