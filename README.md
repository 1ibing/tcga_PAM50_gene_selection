# tcga_PAM50_gene_selection
# Minimizing the Set of Genes to Identify the Luminal A Breast Cancer Subtype Using Machine Learning

**Author:** Libing Lin · **Advisor:** Professor Yan

This project asks whether a reduced subset of the 50 PAM50 genes can identify the **Luminal A** breast cancer subtype as well as the full 50-gene panel, using RNA-seq data from TCGA-BRCA and lasso logistic regression.

## Research questions

1. **RQ1:** What is the smallest PAM50 gene panel that predicts Luminal A as well as all 50 genes?
2. **RQ2:** Which genes are the most informative for identifying Luminal A?

## Key results

| | Result |
|---|---|
| **Smallest comparable panel (RQ1)** | **35 genes**: cross-validated AUROC 0.9897 vs 0.9903 for all 50 genes |
| **Held-out test set (165 patients)** | AUROC 0.984 (35 genes) vs 0.987 (50 genes); identical accuracy (0.903), recall (0.953) and MCC (0.809) |
| **Smaller panels** | 15 genes: AUROC 0.980 · 10 genes: AUROC 0.967 |
| **Most informative single gene (RQ2)** | **CEP55**: AUROC 0.933 ± 0.018 on its own |
| **Top 10 single genes** | All proliferation genes: CEP55, EXO1, NDC80, MELK, KIF2C, MYBL2, UBE2C, CDC20, ANLN, ORC6 |

The 35-gene result is close to the 36-gene subset reported by Okimoto et al. (2024), and 25 of our 35 genes overlap with theirs.

## Data

- **Source:** TCGA Breast Invasive Carcinoma (TCGA-BRCA), downloaded from [UCSC Xena](https://xenabrowser.net/datapages/?cohort=TCGA%20Breast%20Cancer%20(BRCA)) (Goldman et al., 2020)
  - Gene expression: `TCGA.BRCA.sampleMap/HiSeqV2` (RNA-seq, log2(x+1) transformed)
  - Clinical data: `TCGA.BRCA.sampleMap/BRCA_clinicalMatrix`
- **Labels:** `PAM50Call_RNAseq` from the clinical matrix
- **Samples:** 821 primary tumours, one per patient, with Normal-like tumours excluded
  - Luminal A 421 · Luminal B 192 · Basal-like 141 · HER2-enriched 67
- **Task:** binary classification, Luminal A (1) vs all other subtypes (0)

The raw data files are **not included** in this repository. They are open-access and can be downloaded from UCSC Xena (see [How to run](#how-to-run)).

## Method

Both research questions share the same setup:

1. **Split:** 80% training (656 patients), 20% test (165 patients), stratified by subtype. The test set is used only once, at the end.
2. **Cross-validation:** on the training set only, 5-fold CV repeated 5 times (25 rounds).

**RQ1: smallest panel**
- In each round, a **lasso (L1) logistic regression path** (100 penalty values, from strict to loose) ranks the genes by the order in which they enter the model (Tibshirani, 1996; Friedman et al., 2010).
- A plain logistic regression is refit on the top *k* genes (k = 1, 2, 3, 5, 10, 15, …, 50) and scored by AUROC on the held-out fold.
- The **one-standard-error rule** picks the smallest *k* within one standard error of the best mean AUROC (Breiman et al., 1984; Hastie et al., 2009). The standard error is corrected for overlapping CV rounds (Nadeau & Bengio, 2003).
- Gene selection is repeated inside every round, so held-out data never influence which genes are chosen (Ambroise & McLachlan, 2002).

**RQ2: most informative genes**
- In each round, a logistic regression is fit on **each gene alone**, and the genes are ranked by mean AUROC across the 25 rounds.

## Repository structure

```
├── README.md
├── Breast_Cancer_PAM50_Machine_Learning.ipynb   # full analysis
├── figures/                                     # result plots
└── slides/                                      # presentation (PDF)
```

## How to run

The notebook was written for **Google Colab** with the data stored in Google Drive.

1. Download `HiSeqV2.gz` and `BRCA_clinicalMatrix` for TCGA-BRCA from [UCSC Xena](https://xenabrowser.net/datapages/?cohort=TCGA%20Breast%20Cancer%20(BRCA)).
2. Put them in a `Dataset/` folder inside your project folder in Google Drive, named:
   - `Dataset/TCGA.BRCA.sampleMap_HiSeqV2.gz`
   - `Dataset/TCGA.BRCA.sampleMap_BRCA_clinicalMatrix.tsv`
3. Open the notebook in Colab and set `PROJECT_PATH` at the top to your project folder.
4. Run all cells.

To run it locally instead of Colab, skip the Google Drive cell and point `PROJECT_PATH` to your local folder.

**Python packages:** `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`

## Limitations

- Labels come from PAM50 itself, so the results measure **agreement with the PAM50 call**, not an independent biological ground truth.
- Only one dataset (TCGA-BRCA) was used.

## Future work

- Repeat the analysis for Luminal B, HER2-enriched and Basal-like, and build one multiclass panel.
- Validate the 35-gene panel on an independent cohort such as METABRIC.
- Combine with survival data to test whether reduced panels also predict patient outcome.

## References

- Ambroise, C., & McLachlan, G. J. (2002). Selection bias in gene extraction on the basis of microarray gene-expression data. *Proceedings of the National Academy of Sciences, 99*(10), 6562–6566. https://doi.org/10.1073/pnas.102102699
- Breiman, L., Friedman, J. H., Olshen, R. A., & Stone, C. J. (1984). *Classification and regression trees*. Wadsworth.
- Cancer Genome Atlas Network. (2012). Comprehensive molecular portraits of human breast tumours. *Nature, 490*(7418), 61–70. https://doi.org/10.1038/nature11412
- Friedman, J., Hastie, T., & Tibshirani, R. (2010). Regularization paths for generalized linear models via coordinate descent. *Journal of Statistical Software, 33*(1), 1–22. https://doi.org/10.18637/jss.v033.i01
- Goldman, M. J., Craft, B., Hastie, M., Repečka, K., McDade, F., Kamath, A., Banerjee, A., Luo, Y., Rogers, D., Brooks, A. N., Zhu, J., & Haussler, D. (2020). Visualizing and interpreting cancer genomics data via the Xena platform. *Nature Biotechnology, 38*(6), 675–678. https://doi.org/10.1038/s41587-020-0546-8
- Hanley, J. A., & McNeil, B. J. (1982). The meaning and use of the area under a receiver operating characteristic (ROC) curve. *Radiology, 143*(1), 29–36. https://doi.org/10.1148/radiology.143.1.7063747
- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The elements of statistical learning* (2nd ed.). Springer.
- Nadeau, C., & Bengio, Y. (2003). Inference for the generalization error. *Machine Learning, 52*(3), 239–281. https://doi.org/10.1023/A:1024068626366
- Okimoto, L. Y. S., Mendonca-Neto, R., Nakamura, F. G., Nakamura, E. F., Fenyö, D., & Silva, C. T. (2024). Few-shot genes selection: Subset of PAM50 genes for breast cancer subtypes classification. *BMC Bioinformatics, 25*, Article 92. https://doi.org/10.1186/s12859-024-05715-8
- Parker, J. S., Mullins, M., Cheang, M. C. U., Leung, S., Voduc, D., Vickery, T., Davies, S., Fauron, C., He, X., Hu, Z., Quackenbush, J. F., Stijleman, I. J., Palazzo, J., Marron, J. S., Nobel, A. B., Mardis, E., Nielsen, T. O., Ellis, M. J., Perou, C. M., & Bernard, P. S. (2009). Supervised risk predictor of breast cancer based on intrinsic subtypes. *Journal of Clinical Oncology, 27*(8), 1160–1167. https://doi.org/10.1200/JCO.2008.18.1370
- Tibshirani, R. (1996). Regression shrinkage and selection via the lasso. *Journal of the Royal Statistical Society: Series B (Methodological), 58*(1), 267–288. https://doi.org/10.1111/j.2517-6161.1996.tb02080.x
