# Cancer Type Classification Using RNA-Seq Gene Expression Data

## Overview

This project builds an interpretable machine learning pipeline to classify cancer types using high-dimensional RNA-Seq gene expression data. The dataset contains over 20,000 gene expression features for each patient sample, creating a classic high-dimensional bioinformatics problem where the number of features greatly exceeds the number of samples.

The objective was not only to accurately classify cancer types but also to identify the genes driving those predictions and understand the biological structure of the data through exploratory analysis and model interpretation.

The final model achieved over 99% cross-validation accuracy while retaining interpretability through gene-level feature analysis.

## Problem Statement

Given RNA-Seq gene expression profiles containing more than 20,000 genes per sample, can we accurately classify cancer types while identifying the most informative genes responsible for those predictions?

## Dataset

**Dataset Source:**
https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq

The dataset contains gene expression measurements for the following cancer types:

* BRCA (Breast Cancer)
* COAD (Colon Adenocarcinoma)
* KIRC (Kidney Renal Clear Cell Carcinoma)
* LUAD (Lung Adenocarcinoma)
* PRAD (Prostate Adenocarcinoma)

Each row represents a patient sample and each column represents the expression level of a specific gene.

> Note: The original data.csv file (~200 MB) is not included in this repository. Download the dataset from the UCI repository and place data.csv and labels.csv in the project directory before running the notebook.

## Why This Project Matters

RNA-Seq datasets are characterized by extremely high dimensionality, where the number of gene features greatly exceeds the number of available samples. Such datasets are prone to overfitting and often contain large numbers of non-informative genes.

This project demonstrates how statistical feature selection, exploratory data analysis, supervised machine learning, and model interpretation can be combined to build accurate predictive models while retaining biological insight.

## Project Pipeline

### 1. Data Loading and Validation

* Loaded RNA-Seq gene expression data and cancer labels.
* Verified sample alignment and dataset integrity.
* Merged expression data with target labels.

### 2. Data Quality Assessment

* Checked dataset dimensions and class distribution.
* Verified absence of missing values.
* Examined feature statistics and overall data structure.

### 3. Variance-Based Feature Filtering

* Identified genes with zero or near-zero variance.
* Removed non-informative genes that showed little to no variation across patient samples.
* Reduced noise before downstream analysis.

### 4. PCA-Based Exploratory Data Analysis

* Applied Principal Component Analysis (PCA) for visualization.
* Reduced the high-dimensional feature space to two principal components.
* Investigated whether cancer types naturally formed distinct clusters.

PCA was used exclusively for exploratory visualization. For modeling, ANOVA-based feature selection was preferred because it retains the original gene features, enabling downstream biological interpretation and feature importance analysis.

### 5. Train-Test Split with Stratification

* Split data into training and testing sets.
* Preserved class distributions using stratified sampling.

### 6. ANOVA Feature Selection (SelectKBest)

* Applied ANOVA F-statistics to rank genes according to their relationship with cancer type.
* Evaluated feature subset sizes of 50, 100, 200, 500, and 1000 genes.
* Selected the optimal feature subset based on cross-validation performance.

### 7. Logistic Regression (Baseline)

* Trained a linear classification model on selected genes.
* Applied feature scaling using StandardScaler.
* Evaluated performance using accuracy, classification reports, confusion matrices, and cross-validation.

### 8. Random Forest (Handles Non-Linearity)

* Trained a tree-based ensemble model capable of capturing non-linear relationships.
* Compared performance against Logistic Regression.
* Extracted feature importance scores.

### 9. Feature Importance and Model Interpretation

* Used Logistic Regression coefficients to identify class-specific gene effects.
* Used Random Forest feature importance to identify globally influential genes.
* Compared important genes across both models to identify robust predictive signals.

## Results

| Model               | Test Accuracy | Mean 5-Fold CV Accuracy |
| ------------------- | ------------- | ----------------------- |
| Logistic Regression | 99.37%        | 99.84%                  |
| Random Forest       | 98.75%        | 99.53%                  |

Logistic Regression achieved **99.37% test accuracy** and **99.84% mean cross-validation accuracy**, while Random Forest achieved **98.75% test accuracy** and **99.53% mean cross-validation accuracy**. Despite Random Forest's ability to model non-linear relationships, it did not outperform Logistic Regression, suggesting that the underlying gene expression patterns are largely linearly separable.

To determine an appropriate feature subset size, ANOVA-based feature selection was evaluated using **50, 100, 200, 500, and 1000 genes**. Performance plateaued around **500 genes**, indicating that only a small fraction of the original 20,000+ genes contains most of the discriminatory signal required for cancer classification.

PCA visualization revealed that **KIRC** samples formed distinct clusters, while **BRCA** and **LUAD** exhibited partial overlap. This observation was later confirmed by the confusion matrix, where the primary classification errors involved LUAD samples being predicted as BRCA.

## Key Findings

### High-Dimensional Gene Expression Data Contains Significant Noise

Variance analysis revealed that many genes exhibited low or zero variability across samples. These genes contributed little to cancer discrimination and reinforced the importance of feature selection before model training.

### Cancer Types Are Partially Separable in Gene Expression Space

PCA revealed that some cancer types, particularly **KIRC**, formed distinct clusters. Other cancer types exhibited overlap, suggesting that classification would be feasible but not perfectly separable.

### PCA Predictions Matched Model Behavior

The overlap observed between **BRCA** and **LUAD** in PCA projections later appeared in the confusion matrix. Most classification errors involved LUAD samples being predicted as BRCA, suggesting shared gene expression characteristics between these cancer types.

### Non-Linear Models Offered Minimal Improvement

Random Forest did not significantly outperform Logistic Regression despite its ability to model non-linear interactions. The comparable performance of both models suggests that gene expression patterns in this dataset are largely linearly separable.

### A Small Fraction of Genes Contains Most Predictive Signal

Although the original dataset contained more than **20,000 genes**, model performance plateaued around **500 selected genes**. This indicates that a relatively small subset of genes captures most of the information required for cancer classification.

### Interpretable Models Identified Important Genes

Logistic Regression provided class-specific gene effects, allowing identification of genes associated with individual cancer types, while Random Forest identified globally important genes based on their contribution to decision-making across the ensemble.

The overlap between class-specific coefficients from Logistic Regression and global feature importance from Random Forest highlighted a subset of robust genes consistently associated with cancer classification. Additionally, shared genes across cancer types explain observed overlaps in PCA and misclassifications (e.g., LUAD vs BRCA).

Collectively, these results demonstrate that a small subset of genes can accurately distinguish cancer types and that interpretable machine learning techniques can provide meaningful insight into the biological signals driving those predictions.

## Biological Interpretation

Logistic Regression identified distinct gene signatures for each cancer type, while Random Forest highlighted globally influential genes.

Several genes, including:

* gene_18746
* gene_7964
* gene_15898
* gene_3439

were consistently identified across both approaches.

The agreement between two fundamentally different modeling techniques increases confidence that these genes represent robust predictive signals rather than model-specific artifacts.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook / Google Colab

## How to Run

1. Clone this repository.
2. Download the dataset from the UCI repository.
3. Place `data.csv` and `labels.csv` in the project directory.
4. Install the required dependencies:

```bash
pip install -r requirements.txt
```

5. Open and run the notebook sequentially.

## Future Improvements

* Hyperparameter optimization
* SHAP-based explainability
* Gene pathway analysis
* Biological validation of identified genes
* Additional model comparisons
* Deep learning approaches for high-dimensional gene expression data
