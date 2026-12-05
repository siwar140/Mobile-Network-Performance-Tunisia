# Results and Model Evaluation

This directory contains the outputs generated during the machine learning experiments.

## 1. Evaluation Metrics

The regression models are evaluated using three metrics:

| Metric | Description | Objective |
|---|---|---|
| MAE | Mean Absolute Error | Lower is better |
| RMSE | Root Mean Squared Error | Lower is better |
| R² | Coefficient of Determination | Higher is better |

All reported prediction errors are expressed in Mbps.

## 2. Initial Modeling Experiments

The initial experiments use the following features:

- Geographic coordinates (coord_x, coord_y)
- Log-transformed population estimates (population_log)
- Governorate information

The following models were investigated:

- Dummy Regressor (baseline)
- Linear Regression
- Ridge Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- Support Vector Regression (SVR)

### Initial observations

The initial models achieved limited improvements over the baseline.

This suggests that geographical coordinates and population indicators alone do not capture enough information to explain mobile network performance variations.

## 3. Spatial Validation

A spatial block-based train/test split was implemented using 10 km × 10 km geographic blocks.

Group cross-validation was also used during model comparison to reduce the risk of spatial data leakage.

## 4. Regional Error Analysis

Additional evaluation focuses on two governorates:

- Mahdia
- Tozeur

The purpose is to examine regional prediction errors and identify geographical variations in model performance.

Regional results must be interpreted carefully when the number of test observations is limited.

## 5. Figures

Store generated visualizations in:

```text
results/figures/
```

Suggested figures:

- Download speed distribution
- Mobile network performance map
- Population distribution map
- OpenCellID cell distribution
- Actual versus predicted download speeds
- Model comparison
- Regional error analysis

## 6. Planned Experiments

The next experiments will investigate the contribution of mobile infrastructure features derived from OpenCellID, including:

- Cellular record density
- Distance to the nearest recorded cell
- Number of cells by radio technology
- LTE, UMTS and GSM distribution

The objective is to determine whether infrastructure-related information improves prediction performance.

## 7. Interpretation

Results should be interpreted with consideration of:

- Crowdsourced data coverage and quality
- Spatial generalization limitations
- Historical consistency between datasets
- The difference between recorded cells and actual physical tower sites

No model performance improvement should be claimed until it is confirmed through comparable validation experiments.
