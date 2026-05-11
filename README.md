# Health Data Analytics

Statistical learning project focused on regression and classification tasks in clinical and biomedical datasets.

The project explores how supervised learning techniques can be applied to healthcare data to support predictive modeling, feature selection, dimensionality reduction and model comparison. Two different biomedical scenarios are considered: Parkinson's disease severity prediction from voice biomarkers and prostate cancer classification from high-dimensional gene expression data.

## Overview

This repository contains an R-based analysis pipeline developed for a Health Data Analytics project.

The work is divided into two main tasks:

1. **Regression task**  
   Prediction of Parkinson's disease clinical severity scores using acoustic voice features.

2. **Classification task**  
   Binary classification of prostate tissue samples using high-dimensional gene expression data.

The project compares classical statistical learning models, regularized methods and non-parametric approaches, with particular attention to interpretability, model generalization and feature selection.

## Datasets

### Parkinson's Telemonitoring Dataset

The regression task uses the Oxford Parkinson's Disease Telemonitoring dataset.

The dataset contains voice recordings collected from patients affected by Parkinson's disease during a longitudinal monitoring study. Each observation includes acoustic voice biomarkers and clinical scores.

Main targets:

- `motor_UPDRS`: motor component of the Unified Parkinson's Disease Rating Scale
- `total_UPDRS`: overall Parkinson's disease severity score

Main predictors include:

- Jitter-based measures
- Shimmer-based measures
- Noise-to-Harmonics Ratio, `NHR`
- Harmonics-to-Noise Ratio, `HNR`
- Recurrence Period Density Entropy, `RPDE`
- Detrended Fluctuation Analysis, `DFA`
- Pitch Period Entropy, `PPE`
- demographic and temporal variables such as age and test time

### Prostate Cancer Gene Expression Dataset

The classification task uses a prostate cancer microarray dataset.

The dataset contains gene expression measurements from prostate tissue samples, with the goal of distinguishing between normal and tumor samples. This represents a high-dimensional classification problem, where the number of predictors is much larger than the number of observations.

## Methodology

The analysis includes the following steps:

### Exploratory Data Analysis

- Distribution analysis of clinical targets and predictors
- Correlation analysis between acoustic features and UPDRS scores
- Outlier detection using:
  - IQR-based univariate analysis
  - Mahalanobis distance
  - studentized residuals
- PCA-based visualization
- Heatmaps and feature relationship plots

### Preprocessing

- Missing value and consistency checks
- Feature cleaning
- Removal of non-informative identifiers
- Train/test splitting
- Z-score standardization
- Scaling based only on the training set to avoid data leakage

### Regression Models

The following models were evaluated for `motor_UPDRS` and `total_UPDRS` prediction:

- LASSO Regression
- Ridge Regression
- ElasticNet Regression
- Forward Selection
- Backward Selection
- Principal Component Regression, PCR
- Partial Least Squares Regression, PLS
- K-Nearest Neighbors Regression, KNN

### Classification Models

The following models were evaluated for prostate cancer classification:

- Penalized Logistic Regression with:
  - LASSO
  - Ridge
  - ElasticNet
- LASSO-based feature selection
- Naive Bayes
- K-Nearest Neighbors, KNN
- PCA visualization of selected features
- ROC curve and AUC comparison

## Results Summary

### Regression

KNN regression achieved the best predictive performance for both Parkinson's disease severity targets.

| Target | Best Model | MSE | RMSE | MAE | R² |
|---|---:|---:|---:|---:|---:|
| `total_UPDRS` | KNN | 48.21 | 6.94 | 4.77 | 0.6038 |
| `motor_UPDRS` | KNN | 28.57 | 5.34 | 3.69 | 0.5890 |

Although KNN achieved the strongest predictive accuracy, regularized linear models such as ElasticNet provided a better balance between interpretability and performance.

Relevant predictors appearing consistently across models include:

- Jitter measures
- Shimmer measures
- `HNR`
- `NHR`
- `PPE`
- `DFA`
- `age`
- `test_time`

These features support the role of voice biomarkers in modeling Parkinsonian symptom severity.

### Classification

For the prostate cancer classification task, regularized logistic regression models showed strong performance on the full high-dimensional feature space.

After LASSO-based feature selection, dimensionality reduction improved the behavior of several models, especially KNN and Naive Bayes.

| Model | Feature Set | Accuracy | Precision | Recall | F1-score | AUC |
|---|---|---:|---:|---:|---:|---:|
| ElasticNet | Full | 0.85 | 0.80 | 0.90 | 0.842 | 0.89 |
| Ridge | Full | 0.85 | 0.80 | 0.90 | 0.842 | 0.85 |
| LASSO | Full | 0.85 | 0.80 | 0.90 | 0.842 | 0.85 |
| Naive Bayes | Full | 0.75 | 0.70 | 0.78 | 0.737 | 0.76 |
| KNN | Full | 0.80 | 0.80 | 0.80 | 0.800 | 0.86 |
| LASSO | LASSO-selected features | 0.80 | 0.80 | 0.80 | 0.800 | 0.89 |
| KNN | LASSO-selected features | 0.75 | 0.78 | 0.73 | 0.762 | 0.90 |
| Naive Bayes | LASSO-selected features | 0.80 | 0.70 | 0.78 | 0.737 | 0.835 |

The results suggest that feature selection improves interpretability and can enhance generalization, particularly in high-dimensional biomedical classification problems.

## Repository Structure

```text
.
├── README.md
├── report/
│   └── Goup02_Report_Pw_HealthDataAnalytics.pdf
├── scripts/
│   ├── regression_analysis.R
│   ├── classification_analysis.R
│   └── preprocessing.R
├── data/
│   └── README.md
├── results/
│   ├── figures/
│   └── tables/
└── HealthDataAnalytics.Rproj
