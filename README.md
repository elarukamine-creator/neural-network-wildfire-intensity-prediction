# Neural-Network Prediction of Wildfire Intensity (FRP) from NASA FIRMS Data

> **Data-analysis project.** A neural-network regression model that predicts **Fire Radiative Power (FRP)** — a measure of the **intensity of already-detected fires** — from NASA FIRMS MODIS active-fire records, built with Orange Data Mining. On the held-out test set the model reached R² = 0.991.

**Important scope note (read this first):** this model predicts the **intensity (FRP) of fire detections that already exist** in the satellite record. It is **not** a wildfire forecasting system: it does **not** predict where or when future fires will start. See the *Interpretation* section for an honest discussion of what the high R² does and does not mean.

---

## 1. Project Overview

Using NASA FIRMS (Fire Information for Resource Management System) MODIS active-fire data, a feed-forward neural network is trained in Orange to estimate each detection's **Fire Radiative Power (FRP)** from its other recorded attributes (location, brightness temperatures, scan/track geometry, time, etc.). The workflow covers data cleaning in Excel, a 70/30 train/test split, model training, and evaluation with standard regression metrics.

This project accompanies a short paper, *"Neural Network-Based Prediction of Wildfire Intensity from NASA FIRMS Data"* (A. El Aruk & A. Tümer), included in [`report/`](report/).

## 2. Dataset

- **Source:** NASA FIRMS MODIS active-fire detections (`fire_archive_M6_156000.csv`, `fire_nrt_M6_156000.csv`).
- **Cleaning:** performed in Excel (`data/cleaned_data.xlsx`); the cleaned set has **66,335 rows** and **14 attributes**.
- **Attributes:** latitude, longitude, brightness, scan, track, acquisition date, acquisition time, satellite (Terra), instrument (MODIS), confidence, version, brightness at 31 µm (`bright_t31`), **FRP (target)**, and day/night indicator.
- See `data/NASA_FIRMS_Readme.txt` for the original NASA field descriptions.

## 3. Target Variable: Fire Radiative Power (FRP)

**FRP** quantifies the radiative energy output of a detected fire (roughly, how intensely it is burning at the time of observation). It is used here as the regression **target** — a proxy for fire **intensity**, not fire **occurrence**.

![Orange File widget with FRP set as target](images/file_widget_target_frp.png)
*In the Orange File widget, Fire Radiative Power is set as the target variable; the remaining numeric/categorical columns are used as features (version is skipped).*

## 4. Data Preprocessing

- Removed/repaired missing and inconsistent rows in Excel (final: 66,335 rows × 14 columns).
- Set **FRP** as the target; remaining numeric/categorical columns used as inputs.
- Imported the cleaned dataset into Orange for sampling, training, and evaluation.

![Data Sampler 70/30 split](images/data_sampler_70_30.png)
*Data Sampler widget: fixed 70% proportion for training (replicable/deterministic sampling), leaving 30% for testing.*

## 5. Orange Workflow

`orange-workflow/wildfire_prediction_workflow.ows` implements: **File → Data Sampler (70/30) → Neural Network → Predictions**.

![Orange workflow](results/orange_workflow.png)

## 6. Neural Network Configuration

![Neural network settings](results/neural_network_settings.png)

| Setting | Value |
|---|---|
| Hidden layer | 100 neurons |
| Activation | ReLU |
| Optimizer (solver) | Adam |
| Regularization α | 0.0001 |
| Max iterations | 2000 |
| Split | 70% train / 30% test |
| Target | FRP |

## 7. Results

![Predictions and performance metrics](results/predictions_and_metrics.png)
*Orange Predictions widget: predicted vs. actual FRP on the 30% test set, with the performance-scores panel.*

On the held-out test set the model reported:

| Metric | Value |
|---|---|
| MSE | 1554.872 |
| RMSE | 39.432 |
| MAE | 10.767 |
| R² | 0.991 |

Predicted and actual FRP align closely on the test set (R² = 0.991 — the model explains ~99.1% of the variance in FRP).

## 8. Important Note on Interpretation

The high R² (0.991) should be read carefully:

- The model predicts the **FRP of fires that were already detected** by MODIS. It does **not** forecast future ignitions, spread, or where new fires will appear. (The accompanying paper frames this as "wildfire hotspot" prediction; strictly, what is modeled here is FRP **intensity regression on existing detections**, and that is how this repository describes it.)
- Several inputs — especially **brightness** and **`bright_t31`** — are **physically tied to FRP**: they all describe the same fire's thermal output at the same observation. Predicting FRP from these is therefore partly a **same-observation regression among correlated radiometric quantities**, which inflates apparent accuracy. It is not equivalent to independent prediction from unrelated features.
- A random 70/30 split was used, with no **spatial or temporal hold-out** (by region or date), so the metrics measure interpolation within the sampled detections, not generalization to new fire seasons or regions.

In short: this is a solid demonstration of regression on satellite fire data, but the headline R² reflects strong physical correlation between inputs and target — not a future-wildfire predictor.

## 9. Limitations

- FRP **intensity** estimation only — **not** fire occurrence/spread forecasting.
- Strong input–target correlation (brightness ↔ FRP) inflates measured accuracy.
- Random 70/30 split (no spatial/temporal hold-out); risk of optimistic metrics.
- Single MODIS product and time window; no cross-dataset validation.
- Default-style Orange settings; no formal hyperparameter search or cross-validation.
- Note: the paper's reported MAPE is not meaningful here (FRP values near zero make percentage error explode); MSE/RMSE/MAE/R² are the reliable metrics.

## 10. Future Work

- Add genuine environmental predictors (weather, vegetation/fuel type, terrain) and **exclude** features that are near-duplicates of FRP, to test true predictive power.
- Use **spatial/temporal cross-validation** (hold out regions or fire seasons).
- Compare against baselines (linear regression, gradient boosting) and report cross-validated metrics.
- Keep the two tasks clearly separate: (a) FRP estimation from non-radiometric inputs vs. (b) a genuine fire-occurrence model.

## Repository Structure

```
neural-network-wildfire-intensity-prediction/
├── README.md
├── data/
│   ├── cleaned_data.xlsx
│   ├── fire_nrt_M6_156000.csv
│   ├── fire_archive_M6_sample.csv      # small sample; full 94 MB archive excluded — see DATA_NOTES.md
│   ├── NASA_FIRMS_Readme.txt
│   └── DATA_NOTES.md
├── orange-workflow/
│   └── wildfire_prediction_workflow.ows
├── report/
│   ├── wildfire_intensity_prediction_report.pdf
│   └── wildfire_intensity_prediction_report.docx
├── images/
│   ├── file_widget_target_frp.png
│   └── data_sampler_70_30.png
├── results/
│   ├── orange_workflow.png
│   ├── neural_network_settings.png
│   └── predictions_and_metrics.png
└── docs/
    └── data_description.md
```

## Data & Licensing
NASA FIRMS data is publicly available; please cite NASA FIRMS / MODIS when redistributing. The full 94 MB raw archive CSV is excluded (see [`data/DATA_NOTES.md`](data/DATA_NOTES.md)); the model reproduces from `cleaned_data.xlsx`.

## Credits
Project and paper by **Amine El Aruk** and **Abdullah Tümer** (Necmettin Erbakan University). No license file is included yet — add one before allowing reuse.
