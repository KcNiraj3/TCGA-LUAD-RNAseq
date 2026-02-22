# TCGA-LUAD Differential Expression Analysis

This repository contains a complete bioinformatics workflow for analyzing
RNA-seq data from TCGA Lung Adenocarcinoma (LUAD).

## Dataset
- Source: TCGA-LUAD
- Samples: 85 (45 Low Grade, 40 High Grade)
- Genes after filtering: 16,231

## Methods
- Preprocessing: CPM normalization, log2 transformation
- Clustering: K-means, hierarchical clustering, silhouette analysis
- Differential Expression: DESeq2 (FDR < 0.01, |log2FC| > 1)
- Dimensionality Reduction: PCA
- Functional Analysis: GO Biological Process enrichment

## Key Results
- 1,596 differentially expressed genes
- Improved grade separation using DEGs (PC1+PC2 ≈ 41%)
- Strong enrichment of immune, cytokine, and ECM-related pathways

## Tools
- Python (NumPy, Pandas, Matplotlib, Seaborn, PyDESeq2)
- Jupyter Notebook

## Author
Niraj KC