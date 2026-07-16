# Cancer Type Classification Using RNA-Seq Gene Expression Data

## Overview

This project builds an interpretable machine learning pipeline to classify cancer type from high-dimensional RNA-Seq gene expression data. The dataset contains **20,531 gene expression features across 801 tumor samples** — a classic *p >> n* bioinformatics problem where the number of features vastly exceeds the number of samples.

The goal isn't just high accuracy — it's classifying cancer type **while identifying which specific genes drive each prediction**, in a way that stays biologically interpretable rather than acting as a black box.

The final model (Logistic Regression) achieved **99.38% test accuracy** and **99.84% mean 5-fold cross-validation accuracy**.

## Problem Statement

Given RNA-Seq gene expression profiles with more than 20,000 genes per sample and only ~800 samples, can we accurately classify cancer type while identifying the most informative genes responsible for those predictions?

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

1. **Data Loading and Validation** — loaded expression matrix and labels, renamed the shared sample-ID column, merged, confirmed no unmatched or missing labels.
2. **Data Quality Assessment** — confirmed zero missing values and inspected class balance.
3. **Train/Test Split (stratified)** — split into 640 train / 161 test samples *before* any filtering, scaling, or feature selection. 
4. **Variance-Based Feature Filtering** — removed 277 zero-variance genes found in the training set (20,531 → 20,254 genes). Zero-variance genes carry no discriminative signal and only add noise/cost.
5. **PCA-Based Exploratory Visualization (train only)** — projected training data onto 2 principal components purely to *look* at class structure. PCA is never used for modeling, since each component blends thousands of genes and would destroy gene-level interpretability.
6. **Feature Selection Strategy**
   - **Filter method:** ANOVA F-test (`SelectKBest`, `f_classif`) — fast, model-agnostic, evaluates each gene independently.
   - **Embedded cross-check:** Random Forest importance on the same training data. Top-500 genes by each method overlap on **272/500 genes (54.4%)** — confirming ANOVA is a reasonable primary filter, while the ~228 RF-only genes show a purely univariate filter misses some interaction-dependent signal.
   - `k` (number of genes) was swept manually at 50/100/200/500/1000 via 5-fold CV; accuracy climbed sharply then plateaued around k=500. The *final* per-model optimal `k` was then chosen properly inside `GridSearchCV` (see below) rather than fixed in advance.
7. **Model 1 — Logistic Regression** (`Pipeline`: `SelectKBest` → `StandardScaler` → `LogisticRegression`, tuned via `GridSearchCV` over `k ∈ {200,500,1000}` and `C ∈ {0.1,1,10}`).
8. **Model 2 — Random Forest** (`Pipeline`: `SelectKBest` → `RandomForestClassifier`, tuned via `GridSearchCV` over `k`, `n_estimators`, `max_depth`, `min_samples_split`). No scaling needed — tree splits are invariant to monotonic feature rescaling.
9. **Model Comparison** — evaluated on the held-out test set.
10. **Feature Importance and Model Interpretation** — Logistic Regression coefficients give *signed, class-specific* gene effects; Random Forest importances give *global, direction-agnostic* signal. The overlap between the two is computed explicitly, not just asserted.
11. **Summary and Conclusions**

## Results

| Model | Best CV Params | Mean 5-Fold CV Accuracy | Test Accuracy |
|---|---|---|---|
| Logistic Regression | `k=200`, `C=1` | **99.84%** | **99.38%** |
| Random Forest | `k=1000`, `n_estimators=100`, `max_depth=None`, `min_samples_split=2` | **99.69%** | **98.76%** |

Logistic Regression slightly outperforms Random Forest on both metrics. Given that a non-linear model doesn't meaningfully beat a well-regularized linear one, the underlying gene expression patterns for these 5 cancer types appear largely — though not perfectly — linearly separable.

**Confusion matrix (both models):** the only recurring error is **LUAD samples misclassified as BRCA** (1/28 for Logistic Regression, 2/28 for Random Forest). Every other class is classified perfectly on the test set.

## Key Findings

**High-dimensional gene expression data contains significant noise.** 277 of 20,531 genes had zero variance in the training set and were dropped before any modeling.

**Cancer types are partially separable in gene expression space.** The 2D PCA projection (training set only) shows KIRC forming a tight, well-separated cluster, while BRCA and LUAD show partial overlap.

**PCA overlap predicted the actual model errors.** The BRCA/LUAD overlap seen in PCA is exactly where both models' confusion matrices show their only mistakes — a biologically plausible signal (both are adenocarcinomas, which often share transcriptional programs) rather than a modeling defect.

**Non-linear modeling offered no real improvement.** Random Forest's non-linear capacity didn't translate into meaningfully higher accuracy than Logistic Regression, reinforcing that class separation here is largely linear.

**A small fraction of genes carries most of the signal, but the optimal count differs by model.** CV accuracy climbs sharply through low `k` values and plateaus around k=500 in the manual sweep; the final tuned models settled on k=200 (Logistic Regression) and k=1000 (Random Forest) respectively.

**ANOVA filtering and Random Forest importance agree on about half their top genes.** Top-500 overlap is 272/500 (54.4%) — validating ANOVA as a sensible primary filter while confirming it's not sufficient alone.

**Interpretable models identified a genuinely overlapping, robust gene subset.** Taking the union of Logistic Regression's top-10-per-class genes (49 genes across 5 classes) and Random Forest's global top-20, **7 genes appear in both**:

```
gene_15895, gene_17904, gene_18746, gene_3439, gene_5407, gene_9175, gene_9652
```

These are the strongest candidates for genuinely robust, biologically meaningful markers, since they were independently flagged by two modeling approaches with very different assumptions (linear/class-specific vs. non-linear/global).

## Technologies Used

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook / Google Colab

## How to Run

1. Clone this repository.
2. Download the dataset from the UCI repository link above.
3. Place `data.csv` and `labels.csv` in the project directory.
4. Install dependencies: `pip install -r requirements.txt`
5. Open and run the notebook sequentially, top to bottom.

## Future Improvements

- SHAP values for model-agnostic, per-sample explanations
- Per-class ROC-AUC and learning curves to confirm accuracy isn't propped up by the easiest classes alone
- Cross-reference the final 7-gene overlap list against known cancer marker databases (COSMIC, TCGA marker panels) for biological plausibility
- Gene pathway analysis and biological validation
- Additional model comparisons / deep learning approaches for high-dimensional gene expression data
