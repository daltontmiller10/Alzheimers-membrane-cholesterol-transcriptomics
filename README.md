# Alzheimers-membrane-cholesterol-transcriptomics

# Cell Membrane Cholesterol & Lipid Raft Dysregulation in Alzheimer's Disease
https://doi.org/10.5281/zenodo.25159778

## Overview
Amyloid-beta (Aβ) production occurs within cholesterol-rich neuronal membrane microdomains (lipid rafts). This project analyzes public human post-mortem brain transcriptomics data across two independent NCBI GEO cohorts (**GSE5281**, n = 161; **GSE48350**, n = 253) to test whether cholesterol-trafficking and lipid-raft structural genes systematically distinguish Alzheimer's disease (AD) from healthy aging.

## Key Findings
- **Regional & Single-Gene Analysis:** Initial comparison of *CYP46A1*, *APOE*, and *BACE1* between vulnerable Hippocampus and resilient Visual Cortex tissue (`GSE5281`) showed subtle single-gene shifts limited by per-region sample sizes.

![Regional Boxplots](fig1_regional_boxplots.png)

- **15-Gene Pathway & FDR Volcano Analysis:** Expanding to 15 curated membrane-cholesterol and amyloid-processing genes with Benjamini-Hochberg FDR correction identified **8 significantly altered genes (`FDR < 0.05`)**, led by *FLOT1* (`log2FC = -0.95`, `FDR = 3.0e-6`), *HMGCR* (`log2FC = -0.90`, `FDR = 1.4e-4`), and *ABCA1* (`log2FC = +1.27`, `FDR = 1.8e-4`).

![15-Gene Volcano Plot](fig2_volcano_plot.png)

- **Cross-Cohort Machine Learning Validation:** A standardized `scikit-learn` Logistic Regression classifier trained on `GSE5281` predicted AD vs. Healthy status in the independent `GSE48350` cohort with an external **ROC-AUC of 0.708**.

![Cross-Cohort ROC-AUC Curve](fig3_roc_auc.png)

## Methods & Stack
- **Language & Libraries:** Python 3, `GEOparse`, `pandas`, `scipy`, `statsmodels`, `scikit-learn`, `seaborn`, `matplotlib`
- **Platform:** Affymetrix Human Genome U133 Plus 2.0 Array (`GPL570`)

## Limitations & Future Directions
- Bulk tissue microarray measurements average expression across neurons and glial cells (such as astrocytes); future work could validate *FLOT1* and *ABCA1* shifts in single-nucleus RNA-seq datasets.
