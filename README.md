# Seoul Commercial Vitality Forecasting & Growth Opportunity Identification

## Project Overview

This project aimed to forecast future commercial vitality across Seoul and identify emerging commercial areas with growth potential. Rather than relying solely on current sales or foot traffic, we developed a machine learning framework to support data-driven business location decisions.

**Project Type:** Five-member team project

## Dataset

- 9,752 observations covering 424 neighborhoods across 23 quarters
- Commercial, demographic, and business establishment data from multiple sources

## Methodology

1. **Data Preprocessing:** Integrated quarterly datasets and constructed a seven-indicator Commercial Vitality Index.
2. **Clustering:** Applied PCA and K-means to classify neighborhoods into three commercial area types.
3. **Predictive Modeling:** Compared CatBoost, XGBoost, and LightGBM, using Optuna and time-series cross-validation.
4. **Model Interpretation:** Used SHAP to examine important predictors of commercial vitality.
5. **Out-of-Sample Validation:** Evaluated one-quarter-ahead forecasts against actual Q4 2025 data.

## Key Results

- **Spearman Rank Correlation:** 0.9595
- **R²:** 0.9199
- **RMSE:** 4.2% lower than the persistence baseline
- Forecasted commercial vitality 1–4 quarters ahead to identify potential growth opportunities.

## Tools & Technologies

Python, pandas, NumPy, scikit-learn, CatBoost, XGBoost, LightGBM, Optuna, PCA, K-means, SHAP

## My Contributions

Participated throughout the project, including problem formulation, data collection and integration, preprocessing, index construction, clustering, predictive modeling, evaluation, interpretation, and visualization.

## Repository Status

This repository currently provides an overview of the project. Analysis code and supporting results will be added after review of the materials available for public release.
