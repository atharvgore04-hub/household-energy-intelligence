# Household Energy Intelligence

Academic research into residential appliance energy prediction, temporal dependence and intelligent energy analytics.

## Methodology

Exploratory statistics, dependence-aware hypothesis testing, singular value decomposition (SVD), principal component regression, gradient descent, rolling-origin cross-validation and Markov decision processes.

```mermaid
flowchart TD
 A[Household sensor and energy data] --> B[Chronological preparation]
 B --> C[Exploratory statistics and SVD]
 C --> D[Regression and optimisation]
 D --> E[Chronological validation]
 E --> F[Uncertainty and decision modelling]
```

## Recorded validation results

| Task and configuration | RMSE | MAE | R² |
| --- | ---: | ---: | ---: |
| A: training mean | 92.394 | 53.968 | -0.003 |
| A: locked model | 83.800 | 40.015 | 0.175 |
| B: persistence | 66.430 | 26.162 | 0.481 |
| B: locked model | 59.693 | 27.188 | 0.581 |

Task A and B use different feature availability; compare models within each task. Locked configurations were validation-selected, not independent test results. Figures are from original saved notebook outputs.

## Execution verification

Corrected notebook (778a96a) completed local execution with zero errors using Python 3.11 and checksum-verified UCI data. Phase 4 recorded 96 PASS, 0 FAIL and 3 BLOCKED checks: two missing historical replay tables and the unavailable original pre-test lock/approval. Reserved test rows were not evaluated. Historical metrics above are not newly verified test results.

## Reproduce

Install dependencies with `python -m pip install -r requirements.txt`. Obtain the [UCI Appliances Energy Prediction dataset](https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction) and place `energydata_complete.csv` in `data/`. The notebook checks the dataset checksum. Open [household_energy.ipynb](household_energy.ipynb) from the repository root.

## Limitations

Temporal dependence, distribution shift and feature availability constrain interpretation. This is an academic experiment, not a deployed energy management system. Published notebook outputs are cleared for privacy.
