# CellGemma-Psychotropic-Polypharmacy

## Overview

This repository accompanies the research manuscript:

**Evaluating CellGemma for Psychotropic Drug Combination Predictions: Accuracy, Robustness, and Biological Interpretability Across Human Cell Models**

**Author:** Selçuk Özkan

## Research Objectives

This study investigates the performance and limitations of Google's CellGemma model in predicting transcriptional responses to psychotropic drug combinations across human cell models.

The study focuses on three principal dimensions:

- Predictive accuracy against experimental transcriptomic data.
- Robustness to drug presentation order and generation settings.
- Biological interpretability of predicted transcriptional responses.

## Study Design

- 66 experimental transcriptional profiles.
- Seven human cell models.
- Eight risperidone-centered drug combinations.
- 175 deterministic model predictions.
- 56 drug combination–cell model evaluations.
- Hallmark pathway-level analyses.
- Stochastic and concentration sensitivity analyses.

## Data and Model Resources

- LINCS L1000: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE92742
- CellGemma: https://huggingface.co/google/cellgemma-e4b
- MSigDB: https://www.gsea-msigdb.org/gsea/msigdb/

## Repository Contents

- `CellGemma_Research_Notebook.ipynb` — Computational research workflow.
- `CellGemma_Final_Results.zip` — Final analytical outputs.
- `CellGemma_Publication_Figures.zip` — Six main publication figures.
- `CellGemma_Supplementary_Materials.zip` — Fourteen supplementary tables, two supplementary figures, and supplementary methods.
- `requirements.txt` — Python software dependencies.

## Scientific Limitations

This study is entirely computational. Predicted drug combination responses have not been experimentally validated and should not be interpreted as evidence of clinical efficacy, safety, or pharmacological synergy. Potential overlap between the experimental benchmark data and the model's training data cannot be excluded.

## Reproducibility

The repository provides the research notebook, analytical outputs, publication figures, and supplementary materials.

The notebook documents the original computational workflow but has not been independently rerun from start to finish. Exact software versions remain to be verified.

## Manuscript Status

Preprint in preparation.

## Artificial Intelligence Disclosure

ChatGPT assisted with computational workflow development, code generation, data analysis, visualization, literature synthesis, and manuscript preparation. The author retains responsibility for the scientific content, interpretation, and integrity of the research.

## License

Licensing information is pending final review. Third-party datasets and model resources remain subject to their respective licenses and terms of use.
