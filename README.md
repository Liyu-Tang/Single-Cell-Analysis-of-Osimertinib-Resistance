# Single-Cell Transcriptomic Analysis of Lung Cancer Drug Adaptation

## Project Overview

This project investigates transcriptional changes and cellular heterogeneity in PC9 lung cancer cells across different stages of osimertinib treatment using single-cell RNA sequencing (scRNA-seq) data.

The objective is to characterize drug-associated cellular states, investigate biological pathways involved in treatment adaptation, identify potential adaptation-associated genes, and develop a machine learning model to quantify transcriptional adaptation across experimental conditions.

## View the Notebook

[![View in NBViewer](https://img.shields.io/badge/View-Notebook-orange)](https://nbviewer.org/github/Liyu-Tang/Single-Cell-Analysis-of-Osimertinib-Resistance/blob/main/Single_Cell_Transcriptomic_Analysis_of_Lung_Cancer_Drug_Adaptation.ipynb)

The complete notebook, including source code, visualizations, and analysis results, is available through NBViewer for optimal rendering.

## Data Availability and Reproducibility

The original datasets and Hallmark gene sets are not included in this repository. They can be obtained from the following public databases.

### Single-cell RNA-seq data

Download the following files from [NCBI GEO – GSE247684](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE247684):

- `pc9_all_C_to_T1.2_P1.2.csv.gz`
- `pc9_metadata_g1.tsv.gz`

Extract the downloaded files and place them in the `data/` directory.

### Hallmark gene sets

Download the following human Hallmark gene sets (version 2026.1) from the [Molecular Signatures Database (MSigDB)](https://www.gsea-msigdb.org/gsea/msigdb/human/collections.jsp#H) in TSV format:

- HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
- HALLMARK_E2F_TARGETS
- HALLMARK_HYPOXIA
- HALLMARK_GLYCOLYSIS
- HALLMARK_OXIDATIVE_PHOSPHORYLATION

Place the downloaded files in the `gene_sets/` directory. Users should comply with the original data providers' licensing and usage requirements.

### Running the analysis

1. Clone this repository.
2. Download the required datasets and gene sets.
3. Install the required Python dependencies using `pip install -r requirements.txt`.
4. Open the Jupyter notebook and run all cells sequentially.

Dataset paths and environment configurations may require adjustment depending on the user's computing environment. Full reproducibility across different environments has not been independently tested.

## Dataset

- **Source:** [GEO – GSE247684](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE247684)
- **Original expression matrix:** 15,429 genes × 11,258 cells
- **Matched dataset:** 4,208 cells × 15,429 genes
- **Experimental conditions:** 10
- **Data type:** Single-cell RNA sequencing (scRNA-seq)

The gene expression matrix was transposed and merged with the corresponding cell metadata using unique cell identifiers. All 4,208 cells in the metadata were successfully matched to the expression matrix.

| Condition | Number of cells |
|---|---:|
| C | 169 |
| T0008 | 329 |
| T0016 | 528 |
| T0032 | 414 |
| T0075 | 505 |
| T0150 | 329 |
| T0300 | 442 |
| T0600 | 424 |
| T1.2 | 395 |
| P1.2 | 673 |
| **Total** | **4,208** |

## Methodology

### 1. Data Preprocessing and Quality Control

The expression matrix and metadata were integrated into an AnnData object using Scanpy.

Quality control metrics were calculated for each cell:

- Number of detected genes (`n_genes_by_counts`)
- Total RNA counts (`total_counts`)
- Percentage of mitochondrial RNA counts (`pct_counts_mt`)

Violin plots were constructed to examine the distributions of these metrics and assess cellular heterogeneity and potential low-quality cells.

| QC metric | Mean | Median |
|---|---:|---:|
| Detected genes | 2,526 | 2,510 |
| Total RNA counts | 5,730 | 5,537.5 |
| Mitochondrial percentage | 8.57% | 8.31% |

Scatter plots were used to investigate the relationship between total RNA counts, detected genes, and mitochondrial RNA percentages.

Total-count normalization and logarithmic transformation were subsequently applied to reduce differences in sequencing depth and the influence of extremely large expression values.

### 2. Highly Variable Gene Selection and PCA

The top 2,000 highly variable genes were identified to capture informative transcriptional variation across cells.

Principal Component Analysis (PCA) was performed to reduce the dimensionality of the expression data and identify major sources of transcriptional variation.

The explained variance ratio was examined across the first 50 principal components.

PCA visualizations were colored by experimental condition and mitochondrial RNA percentage to investigate potential relationships between transcriptional variation, treatment conditions, and cellular quality.

### 3. UMAP and Leiden Clustering

A nearest-neighbor graph was constructed using:

- 15 nearest neighbors
- First 20 principal components

Uniform Manifold Approximation and Projection (UMAP) was applied to visualize transcriptional similarities between individual cells.

Leiden clustering identified 15 transcriptionally distinct clusters across the 4,208 cells.

Violin plots were generated for each cluster to examine differences in detected genes, total RNA counts, and mitochondrial RNA percentages.

Cluster-specific marker genes were identified using the Wilcoxon rank-sum test and visualized through dot plots and heatmaps.

### 4. Biological Pathway and Gene Program Analysis

Hallmark gene sets were used to investigate biological processes potentially associated with drug adaptation.

Gene program scores were calculated for individual cells using Scanpy's `score_genes` function.

| Gene program | Biological relevance | Highest-scoring cluster |
|---|---|---|
| EMT | Cellular plasticity and phenotypic transition | Cluster 4 |
| E2F targets | Cell cycle regulation and proliferation | Cluster 7 |
| Hypoxia | Cellular response to low oxygen | Cluster 10 |
| Glycolysis | Glucose metabolism | Cluster 8 |
| Oxidative phosphorylation | Mitochondrial energy metabolism | Cluster 14 |

Gene program scores were visualized using UMAP, violin plots, and standardized heatmaps across experimental conditions and Leiden clusters.

Key observations:

- Cluster 4 exhibited the highest mean EMT score.
- EMT-associated expression was generally elevated in adapted conditions compared with the untreated control.
- E2F activity was lower in treated conditions, suggesting reduced proliferation-associated transcriptional activity.
- Hypoxia, glycolysis, and oxidative phosphorylation scores revealed metabolic heterogeneity across transcriptional clusters.

These results suggest that drug adaptation may involve changes in cellular plasticity, proliferation, and metabolic programs.

### 5. Differential Gene Expression Analysis

Differential expression analysis was performed using the Wilcoxon rank-sum test to compare P1.2 and T1.2 against the untreated control (C).

Genes were selected using the following thresholds:

- Adjusted p-value < 0.05
- Absolute log2 fold change > 1

| Comparison | Upregulated genes | Downregulated genes |
|---|---:|---:|
| P1.2 vs. C | 377 | 620 |
| T1.2 vs. C | 278 | 320 |
| Shared genes | 164 | 215 |

The overlapping differentially expressed genes were investigated to identify shared transcriptional signatures associated with drug adaptation.

Examples of shared upregulated genes include:

- NUPR1
- DCLK2
- ICAM1
- IGFBP3
- GPRC5A

Examples of shared downregulated genes include HMGA2, LSAMP, MALL, and CAPN8.

### 6. Functional Enrichment Analysis

Functional enrichment analysis was conducted using GSEApy and Enrichr with the following databases:

- KEGG 2021 Human
- Gene Ontology Biological Process 2021

Upregulated and downregulated genes were analyzed separately to investigate biological processes associated with treatment adaptation.

Downregulated genes in P1.2 were associated with pathways including DNA replication and cell cycle regulation, while upregulated genes in T1.2 showed enrichment in pathways including TGF-beta signaling.

### 7. Machine Learning Classification

A logistic regression model was developed to distinguish untreated control cells (C) from T1.2 cells based on their gene expression profiles.

The classification dataset consisted of 564 cells, partitioned using a stratified 80/20 train-test split:

- Training dataset: 451 cells
- Testing dataset: 113 cells

To prevent feature selection leakage, 2,000 highly variable genes (HVGs) were identified exclusively from the training dataset. The same selected genes were subsequently extracted from the testing dataset.

A scikit-learn pipeline combining StandardScaler and Logistic Regression was implemented to ensure that standardization parameters were learned exclusively from the training data.

#### Model Performance

| **Evaluation metric** | **Result** |
|---|---:|
| Original number of genes | 15,429 |
| Selected highly variable genes | 2,000 |
| Dimensionality reduction | 87.04% |
| Training accuracy | 100% |
| Testing accuracy | 98.23% |
| Weighted F1-score | 0.98 |
| ROC-AUC | 0.9993 |

#### Confusion Matrix

| | Predicted C | Predicted T1.2 |
|---|---:|---:|
| Actual C | 32 | 2 |
| Actual T1.2 | 0 | 79 |

The model correctly classified 111 out of 113 held-out test cells. These results demonstrate strong transcriptional separability between untreated control and T1.2 cells using a reduced set of gene expression features.

Although the model achieved high cell-level classification performance, further validation using independent biological samples is required to establish its generalizability.

### 8. Transcriptional Adaptation Score

Two approaches were developed to quantify transcriptional adaptation:

**Gene signature-based score**

The expression scores of shared upregulated and downregulated genes were calculated to construct an adaptation-associated gene signature.

Adaptation score = Shared upregulated gene score − Shared downregulated gene score

**Machine learning-based score**

The predicted probability of belonging to the T1.2 condition was used as a model-derived transcriptional adaptation score.

The trained logistic regression model was applied across all experimental conditions.

| Condition | Mean predicted adaptation score |
|---|---:|
| C | 0.0163 |
| T0008 | 0.6099 |
| T0016 | 0.7663 |
| T0032 | 0.9346 |
| T0075 | 0.9790 |
| T0150 | 0.9875 |
| T0300 | 0.9871 |
| T0600 | 0.9913 |
| T1.2 | 0.9993 |
| P1.2 | 0.8916 |


The predicted scores generally increased across the treatment conditions. P1.2 cells retained a substantial T1.2-like transcriptional signature.

These scores represent model-derived transcriptional similarity rather than experimentally validated measurements of drug resistance.

## Discussion

This project investigated transcriptional adaptation in PC9 lung cancer cells in response to osimertinib treatment by integrating single-cell transcriptomic analysis, differential gene expression, pathway enrichment, and machine learning.

Dimensionality reduction and Leiden clustering revealed transcriptional heterogeneity among cells across experimental conditions. Hallmark gene signature analysis further characterized cellular subpopulations based on biological programs, including epithelial-mesenchymal transition (EMT), E2F targets, hypoxia, glycolysis, and oxidative phosphorylation. These analyses provided insight into potential biological processes associated with treatment-induced transcriptional changes.

Differential expression analysis identified 164 shared upregulated genes and 215 shared downregulated genes between the T1.2 and P1.2 conditions relative to untreated control cells. These shared genes were used to construct an adaptation-associated transcriptional signature.

A logistic regression model was subsequently developed to distinguish untreated control cells from T1.2 cells using 2,000 highly variable genes selected exclusively from the training dataset. The model achieved a held-out test accuracy of 98.23% and a ROC-AUC of 0.9993, demonstrating strong transcriptional separability between the two experimental conditions within the dataset.

Rather than using machine learning solely for classification, the trained model was applied to all 4,208 cells to investigate transcriptional adaptation across experimental conditions. The predicted probability of belonging to the T1.2 condition was used as a model-derived adaptation score.

The mean adaptation score increased from 0.0163 in untreated control cells to 0.6099 in T0008, 0.7663 in T0016, and 0.9346 in T0032, before approaching 1 in subsequent treatment conditions. This pattern suggests that substantial transcriptional changes toward the T1.2 state occur relatively early across the treatment conditions.

The distribution of individual adaptation scores also revealed cellular heterogeneity, suggesting that cells within the same experimental condition may exhibit different degrees of transcriptional adaptation.

Understanding these transcriptional changes is important because cancer cells may activate alternative biological programs in response to therapeutic stress, potentially contributing to drug tolerance and resistance. Integrating differential expression results with machine learning feature coefficients provides an additional approach for identifying candidate genes associated with treatment adaptation.

### Limitations

- The classification model was evaluated using a cell-level train-test split rather than independent biological samples, which may limit its generalizability.
- The machine learning-based adaptation score represents model-derived transcriptional similarity to T1.2 rather than a direct measurement of drug resistance.
- The gene signature-based adaptation score was derived and evaluated using the same dataset and should therefore be considered exploratory.
- Differential expression and pathway enrichment identify statistical associations rather than causal biological mechanisms.
- Independent datasets and experimental validation are required to determine whether the identified genes and transcriptional programs contribute to drug tolerance or resistance.

## Conclusion

This project demonstrates how single-cell RNA sequencing and machine learning can be integrated to investigate treatment-associated transcriptional adaptation in lung cancer cells.

By combining unsupervised clustering, biological pathway characterization, differential expression analysis, and supervised machine learning, the study characterized transcriptional heterogeneity and quantified changes toward a treatment-associated cellular state across experimental conditions.

The findings suggest that substantial transcriptional adaptation may occur during earlier treatment conditions and highlight the potential of computational approaches to identify adaptation-associated genes and biological programs.

Although further biological validation is necessary, this analytical framework provides a foundation for investigating cancer cell adaptation, drug tolerance, and potential mechanisms of therapeutic resistance.

## Key Findings

- Identified 15 transcriptional clusters across 10 experimental conditions.
- Characterized cellular heterogeneity through five biological gene programs.
- Identified 164 shared upregulated and 215 shared downregulated genes.
- Achieved 98.23% cell-level classification accuracy using 2,000 highly variable genes.
- Constructed gene signature-based and machine learning-based transcriptional adaptation scores.

## Technologies Used

- Python
- Scanpy
- AnnData
- Pandas
- NumPy
- Scikit-learn
- GSEApy
- Matplotlib
- Seaborn
- Leiden clustering
- PCA and UMAP

## Project Purpose and Acknowledgments

This project was independently developed for educational and portfolio purposes to gain practical experience in single-cell transcriptomics, computational biology, statistical analysis, and machine learning.

The experimental data were obtained from the publicly available GEO dataset GSE247684, and the Hallmark gene sets were obtained from the Molecular Signatures Database (MSigDB). All credit for the original experimental design and data generation belongs to the original researchers.

The computational analyses presented in this repository are exploratory and are not intended to claim scientific novelty or establish experimentally validated mechanisms of drug resistance.
