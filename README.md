# gut_carbohydrate_utilization
Genomic feature sets and machine learning workflows for predicting carbohydrate utilization and growth phenotypes of human gut bacteria.

## Overview
This repository contains experimentally derived growth classifications and genomic feature matrices for 67 human gut bacterial isolates, alongside a machine learning workflow for predicting carbohydrate utilization from bacterial genomic features.

## Classification datasets
Available in `data/classifiers/`:

- **Growth/no-growth:** Binary classification of carbohydrate utilization.
- **Growth phenotype:** Classification of growth into three phenotypes based on growth kinetics.

## Genomic feature sets
Available in `data/feature_sets/`:

| Feature set | Number of features |
|---|---:|
| CAZyme families | 216 |
| CAZyme subfamilies | 1,086 |
| Secreted CAZymes | 505 |
| Carbohydrate gene cluster (CGC) genes | 3,445 |
| KEGG orthologs | 3,926 |
| TCDB transporters | 730 |

All feature matrices and classification datasets share an `IsolateID` column for linking genomic features to experimental growth classifications.

## Machine learning workflow
The `XGBoost_modeling.ipynb` notebook provides a generalized workflow for training XGBoost classification models using different genomic feature sets and classification datasets.

The workflow includes:
- Repeated stratified 80:20 training/test splits.
- Cross-validation and randomized hyperparameter optimization.
- Model performance evaluation.
- Feature importance extraction.

## Getting started
1. Clone or download this repository.
2. Install the required Python packages using `pip install -r requirements.txt`.
3. Open `XGBoost_modeling.ipynb` from the repository root.
4. Select the desired feature set and classification dataset
5. Execute the notebook.

Feature importance outputs are automatically saved to `results/feature_importances/`.

## Citation

Publication details will be added upon publication of the associated manuscript.
