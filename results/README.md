# Mobile Network Performance Prediction in Tunisia

This directory contains the outputs of the geospatial machine learning experiments conducted to predict mobile network download performance across Tunisia.

## 1. Evaluation Metrics

| Metric | Description | Objective |
|---|---|---|
| MAE | Mean Absolute Error | Lower is better |
| RMSE | Root Mean Squared Error | Lower is better |
| R² | Coefficient of Determination | Higher is better |

All prediction errors are expressed in Mbps.

## 2. Modeling Approach

Three feature groups are investigated:

- **A:** Geographic coordinates and population information.
- **B:** Additional geographical context, including distances to cities and local population and tile-density indicators.
- **C:** Spatial neighborhood information derived from nearby Ookla measurement tiles.

Models include Linear Regression, Ridge, Decision Trees, Random Forest, Gradient Boosting, HistGradientBoosting and Support Vector Regression.

The final model is selected using spatial cross-validation MAE.

## 3. Spatial Validation

The evaluation uses:

- Geographic blocks of 10 km × 10 km.
- Spatial train/test separation.
- GroupKFold cross-validation based on spatial blocks.
- Repeated spatial splits.
- Buffer evaluation to assess geographical proximity effects.

The test set is kept separate from model selection and hyperparameter tuning.

## 4. Final Model Performance

The selected model is **B | SVR RBF**.

| Metric | Spatial test result |
|---|---:|
| MAE | 46.882 Mbps |
| RMSE | 85.462 Mbps |
| R² | -0.042 |

The model improves MAE by approximately 7.1% compared with the median baseline.

However, the negative test R² indicates limited ability to explain the variance in the held-out test set. Predictive performance remains modest.

Spatial cross-validation MAE is approximately 44.687 Mbps.

## 5. Regional and Robustness Analysis

Additional experiments include:

- Prediction errors by governorate.
- Regional holdout evaluation.
- Repeated spatial split evaluation.
- Buffer-distance evaluation.
- Permutation feature importance.

Regional metrics should be interpreted cautiously when the number of test observations is small.

## 6. Generated Outputs

The `improved/` directory contains:

| File | Description |
|---|---|
| `spatial_cv_results.csv` | Spatial cross-validation results |
| `spatial_test_results.csv` | Final spatial test metrics |
| `repeated_split_summary.csv` | Repeated spatial split summary |
| `buffer_evaluation.csv` | Buffer-distance evaluation |
| `governorate_test_errors.csv` | Errors by governorate |
| `regional_holdout_results.csv` | Regional holdout metrics |
| `regional_holdout_predictions.csv` | Regional holdout predictions |
| `permutation_importance.csv` | Permutation feature importance |
| `test_predictions.csv` | Test-set predictions |
| `run_config.json` | Final model configuration |
| `final_pipeline.joblib` | Serialized final pipeline |

The serialized pipeline uses the custom transformer `SpatialNeighborTarget`. This class must be defined before loading the artifact with joblib.

## 7. Limitations and Future Work

The current features do not directly describe radio infrastructure, operator coverage, network congestion or deployed technologies.

The model also depends on the availability of nearby Ookla measurement tiles for spatial neighborhood features.

Future work may investigate:

- OpenCellID infrastructure indicators.
- LTE and 5G infrastructure density.
- Temporally consistent network information.
- Additional spatial modeling approaches.

New feature groups should be evaluated using the same spatial validation protocol.

## 8. Data Interpretation

Results are based on aggregated Ookla measurements. They should not be interpreted as individual user experience or direct measurements of physical mobile tower performance.

Crowdsourced coverage, measurement density, temporal consistency and geographical sampling influence prediction reliability.
