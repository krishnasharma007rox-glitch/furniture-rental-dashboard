# 🛋️ FurnRent Analytics Dashboard
### Smart Rental Furniture Platform — Urban India
**Descriptive & Diagnostic Analytics | Streamlit + Plotly**

## 📌 Project Overview
End-to-end analytics dashboard for a smart furniture rental platform targeting urban India
(Bangalore, Delhi, Pune). Dataset: **3,000 customers** segmented by life stage, income, 
house type, and engagement behaviour.

**Business Objective:** Understand who rents furniture and why they renew or churn.
Identify the strongest predictors of the 32.7% renewal rate and push it to 50%+.

## 📊 Dashboard Tabs
| Tab | Content |
|-----|---------|
| 🏢 Business Overview | Platform context, strategy, KPIs |
| 📋 Data Explorer | Raw vs cleaned data, glossary, statistics |
| 🧹 Data Cleaning | Full transformation log with rationale |
| 📊 Descriptive EDA | Demographics, income, housing, mobility |
| 🔍 Customer Segments | Life stage, engagement, income bracket |
| 📦 Product & Revenue | Product mix, bundles, city revenue |
| 🔁 Renewal Intelligence | Correlation heatmap, multi-factor analysis |
| 🔗 Diagnostic Deep-Dive | Root cause analysis, top 6 recommendations |

## 🗂️ Repository Structure
```
rental_dashboard/
├── app.py                              # Main Streamlit application
├── cleaned_furniture_dataset_3000.csv  # Dataset (3,000 rows x 23 columns)
├── requirements.txt                    # Python dependencies
└── README.md                           # This file
```

## 🚀 Local Setup
```bash
# Clone repo and install
pip install -r requirements.txt

# Run
streamlit run app.py
```
App opens at http://localhost:8501

## ☁️ Streamlit Cloud Deployment
1. Push this repo to GitHub
2. Go to share.streamlit.io → New App
3. Set Main file path: `app.py`
4. Click Deploy (auto-installs from requirements.txt)

> Important: `cleaned_furniture_dataset_3000.csv` must be committed to the repo alongside `app.py`.

## 🧹 Data Cleaning Summary
| Step | Action | Outcome |
|------|--------|---------|
| 1 | String standardisation | No phantom duplicate categories |
| 2 | Duplicate removal | 0 duplicates found |
| 3 | Age clip [18,65] | No out-of-range values |
| 4 | Rating clip [1.0,5.0] | No out-of-range values |
| 5 | Renewal_Status cast to int | Type safety |
| 6 | Derived: Revenue_Efficiency | Normalised spend feature |
| 7 | Derived: Age_Group | Cohort analysis feature |
| 8 | Missing value audit | 0 missing values |

## 🔑 Key Insights
1. **Engagement = #1 renewal predictor** — High: 55.6% renewal; Low: 0%
2. **Rating correlates ~0.55 with renewal** — Satisfaction drives retention
3. **Income maps perfectly to bundle tier** — Low=Basic, Medium=Standard, High=Premium
4. **Discounts reduce renewal rates** — Price-sensitive customers churn at full price
5. **Married + High-Engagement = highest LTV cohort** — Priority for retention

## 🧠 Next Phase (Predictive Analytics)
- Classification: XGBoost model to predict renewal probability
- Clustering: K-Means customer archetypes beyond life stage
- Regression: Revenue efficiency prediction for onboarding
- Association Rules: Market basket analysis for bundle design
