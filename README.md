# Machine Learning & SHAP Explainability on scRNA-seq Oligodendrocytes (GSE287310)
[[https://zenodo.org/badge/DOI/10.5281/zenodo.24852301.svg]](https://doi.org/10.5281/zenodo.24852301)
## Overview
This repository demonstrates an end-to-end bioinformatics and interpretable machine learning pipeline applied to single-cell RNA-seq data (**NCBI GEO: GSE287310**). Specifically, we extract normalized gene expression profiles of spinal cord **Oligodendrocytes** comparing *Serpina3n* conditional knockout (`Serpina3n_cKO`) against EAE controls (`Ctrl_MOG`), perform statistical feature selection, train a Random Forest classifier, and interpret key predictive genes using **SHAP (SHapley Additive exPlanations)**.

## Workflow
1. **Data Extraction (`scripts/01_export_expression_matrix.R`):** Subsets annotated oligodendrocytes from the Seurat object, selects top 2,000 highly variable genes, and exports a cell-by-gene normalized expression matrix.
2. **Feature Selection & Classification (`scripts/02_ml_classifier_shap.ipynb`):** Splits data into stratified train/test sets (80/20), selects top 25 discriminative genes via ANOVA F-test (`SelectKBest`) strictly on the training set to prevent data leakage, and evaluates a `RandomForestClassifier` using 5-fold cross-validation and ROC-AUC.
3. **Model Explainability (SHAP):** Uses `TreeExplainer` to quantify per-cell gene contributions and generate publication-ready SHAP beeswarm and feature importance plots.

## Key Outputs (`results/`)
- `ROC_Curve_Classifier.png` — Classification performance on held-out test cells.
- `SHAP_Beeswarm_Summary.png` — Direction and magnitude of top predictive genes driving `Serpina3n_cKO` classification.
- `SHAP_Feature_Importance_Bar.png` — Mean absolute SHAP values ranking top biomarkers.
- `DotPlot_Serpina3n_and_SHAP_Genes.png` — Expression dynamics of *Serpina3n* and top SHAP genes across experimental groups.
