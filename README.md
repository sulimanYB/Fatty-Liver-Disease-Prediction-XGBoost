# Fatty Liver Disease Prediction Using XGBoost

This project explores the use of XGBoost to identify hepatic steatosis from demographic information, body measurements and routine blood tests.

## Dataset

The data comes from the NHANES 2017–March 2020 survey
conducted by the Centers for Disease Control and Prevention (CDC).

Five datasets were combined using the participant identifier (SEQN).

| Dataset | Description | Documentation | Download |
|---|---|---|---|
| P_DEMO | Demographics | [Codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_DEMO.htm) | [XPT](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_DEMO.xpt) |
| P_BMX | Body measurements | [Codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_BMX.htm) | [XPT](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_BMX.xpt) |
| P_BIOPRO | Standard biochemistry | [Codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_BIOPRO.htm) | [XPT](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_BIOPRO.xpt) |
| P_CBC | Complete blood count | [Codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_CBC.htm) | [XPT](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_CBC.xpt) |
| P_LUX | Liver elastography | [Codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_LUX.htm) | [XPT](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_LUX.xpt) |

After filtering for adults with completed elastography examinations
and available CAP measurements, the final dataset contained
7,767 participants and 15 predictors.

Hepatic steatosis was defined using a CAP threshold of 248 dB/m,
based on [Karlas et al. (2017)](https://pubmed.ncbi.nlm.nih.gov/28039099/).

### Reproducing the data preparation

Download the five XPT files listed above, place them in `data/raw/`
and run `notebooks/01_data_preparation.ipynb`.

The processed dataset (`data/processed/fatty_liver_dataset.csv`)
is included in the repository, so the classification notebook
can also be run directly without downloading the original files.

## Methodology

- Data preparation and exploratory analysis.
- Stratified 70/15/15 train/validation/test split.
- XGBoost classification with native missing-value handling.
- Hyperparameter tuning across 25 combinations of tree depth and learning rate.
- Model evaluation on a held-out test set.
- Gain-based feature importance and SHAP analysis.

## Hyperparameter tuning

The best configuration used 200 trees, a maximum depth of 2 and a learning rate of 0.05. Validation ROC-AUC increased from 0.8221 to 0.8254.

![Hyperparameter tuning](images/hyperparameter_surface.png)

## Model performance

The final model was trained on the combined training and validation sets and evaluated on 1,166 test samples.

| Metric | Score |
|---|---:|
| Accuracy | 0.7907 |
| Precision | 0.8006 |
| Recall | 0.8438 |
| Specificity | 0.7200 |
| F1-score | 0.8216 |
| ROC-AUC | 0.8582 |

![Model evaluation](images/model_evaluation.png)

## Model interpretation

Waist circumference was the most influential predictor. The SHAP analysis also highlighted triglycerides, BMI, glucose and ALT as important contributors to model predictions.

![Feature importance](images/feature_importance.png)

![SHAP analysis](images/shap_beeswarm.png)

## Project notebooks

- [Data preparation](notebooks/01_data_preparation.ipynb)
- [XGBoost classification](notebooks/02_xgboost_classification.ipynb)

## Installation

Python 3.11 was used for this project.

```bash
conda create -n fatty-liver-xgboost python=3.11 -y
conda activate fatty-liver-xgboost
pip install -r requirements.txt
```

## Limitations

The cross-sectional nature of NHANES means that the model identifies existing hepatic steatosis rather than predicting future disease development.

The target is based on a CAP threshold rather than a definitive clinical diagnosis. Survey weights were not applied, and the model has not been externally validated.