# Kickstarter Campaign Success Predictor 🚀

An end-to-end machine learning and full-stack project that predicts:

1. **Probability of success** of a Kickstarter campaign (classification)
2. **Expected percentage of funding achieved** (regression)

The project is designed as a **realistic, leakage-free ML system**, using only **launch-time information**, and is being extended into a **deployable full-stack web application**.

---

## 🔍 Problem Statement

Given information available **at the time of launch** (campaign goal, category, duration, country, title, etc.), can we:

- Predict whether a Kickstarter campaign will **succeed or fail**
- Estimate **how much of the funding goal** the campaign is likely to achieve

This mirrors real-world usage for:
- Campaign creators (decision support)
- Platform-side ranking & recommendations

---

## 📊 Dataset

- Source: Kaggle – Kickstarter Projects dataset
- Size: ~330,000 campaigns
- Time range: 2009 – 2017

### Target Variables
- **Classification:** `successful` vs `failed`
- **Regression:** `percent_funded = pledged / goal` (clipped/log-transformed)

### Important Design Choice
⚠️ **Data leakage prevention**  
All post-launch signals (pledged amount, backers, etc.) are explicitly excluded from model inputs.

---

## 🧠 Modeling Approach

### Validation Strategy
- **Time-based train / validation / test split**
- Ensures realistic generalization and avoids temporal leakage

### Models Implemented
- Logistic Regression (baseline)
- Logistic Regression + TF-IDF (campaign title)
- XGBoost (tabular features)
- XGBoost + engineered text features

### Evaluation Metrics
- ROC-AUC
- PR-AUC
- F1 Score
- MAE / RMSE (for regression)
