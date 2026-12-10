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

## Planned Repository Structure

- `notebooks/` — Computational research notebooks.
- `data/` — Processed experimental data.
- `results/` — Model predictions and analytical outputs.
- `figures/` — Publication figures.
- `supplementary/` — Supplementary tables and methods.
- `requirements.txt` — Software dependencies.

## Scientific Limitations

This study is entirely computational. Predicted drug combination responses have not been experimentally validated and should not be interpreted as evidence of clinical efficacy, safety, or pharmacological synergy.

## Reproducibility

Research notebooks, processed data, and analytical outputs will be deposited following final verification and review of third-party licensing requirements.

## Manuscript Status

Preprint in preparation.

## Artificial Intelligence Disclosure

ChatGPT assisted with computational workflow development, code generation, data analysis, visualization, literature synthesis, and manuscript preparation. The author retains responsibility for the scientific content and interpretation.

## License

Licensing information will be provided following review of the applicable third-party data and model licenses.
