# traditional-ml-vs-TFMs
Six-model benchmark comparing traditional machine learning and tabular foundation models across four datasets
# Traditional ML vs. Tabular Foundation Models

## Overview

This independent research project compares traditional machine learning models with tabular foundation models across four binary classification tasks. It evaluates model performance on held-out data from the same source distribution (IID) and on later-year or feature-shifted data (OOD).

## Models Compared

- **Traditional baselines:** Decision Tree, XGBoost, and a three-hidden-layer MLP
- **Tabular foundation models:** TabICL v2, TabPFN v3.5, and Drift-Resilient TabPFN

## Notebooks

| Dataset | Task | Notebook |
| --- | --- | --- |
| Lending Club (LCLD) | Loan default prediction | [LCLD_dataset.ipynb](LCLD_dataset.ipynb) |
| Phishing URLs | Phishing detection | [url_dataset.ipynb](url_dataset.ipynb) |
| UNSW-NB15 | Network intrusion detection | [unsw_dataset.ipynb](unsw_dataset.ipynb) |
| CTU | Botnet traffic detection | [CTU_dataset.ipynb](CTU_dataset.ipynb) |

## Evaluation

Lending Club uses later loan origination years to evaluate temporal generalization. The other datasets use feature-based stress tests. Average precision is reported alongside the positive-class rate because the class balance differs across evaluation splits.

## Results

The leading model depended on the dataset and test split. On Lending Club, TabICL v2 led the IID test, the MLP led the 2017 test, and TabPFN v3.5 led the 2018 test by average precision.

## Running the Notebooks

Open the notebook for the dataset you want to evaluate in Google Colab. Follow its setup cells, supply the listed input CSV, and complete any model checkpoint or access setup described in the notebook.
