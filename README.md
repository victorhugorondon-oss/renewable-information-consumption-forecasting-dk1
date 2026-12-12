# The Horizon-Dependent Value of Renewable Information for Electricity Consumption Forecasting

**A hybrid ensemble approach for Western Denmark (DK1)** · Code and data for the article published in *Sustainability* 18(23), 12433 (2026)

[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fsu182312433-blue)](https://doi.org/10.3390/su182312433)
![Python](https://img.shields.io/badge/Python-3-blue)
![Models](https://img.shields.io/badge/models-XGBoost%20%7C%20LightGBM%20%7C%20Ridge%20%7C%20TFT-informational)
![License](https://img.shields.io/badge/code%20license-MIT-green)

How much does information on wind and solar generation actually improve electricity consumption forecasts, and at which forecast horizons does it pay off? This repository reproduces every table and figure of the article, from raw public data to the final hybrid ensemble.

📄 **Article:** [doi.org/10.3390/su182312433](https://doi.org/10.3390/su182312433)

## Key findings

- **Day-ahead (issued at 13:00):** adding lagged renewable generation to XGBoost did not improve accuracy (base model: RMSE 213.79 MWh/h, MAE 155.10 MWh/h).
- **Ex post upper bound:** with contemporaneous renewable data, which no real forecast issued in advance can use, RMSE would drop from 214.49 to 138.89 MWh/h.
- **Day-ahead wind and solar forecasts** reduced RMSE by 9.9%.
- **By horizon:** renewable information reduced RMSE by 2.9–5.0% at 36–48 h; between 1 and 24 h the gain was not statistically significant.
- **Hybrid ensemble:** HYB_ALL reduced RMSE by 1.6–3.6% relative to XGBoost, but beat a simple four-model average significantly only at 12 h.
- **DK2 robustness check:** lagged renewables did not help day-ahead forecasts, but did help at 1–3 h horizons.

---

## Highlights

- **Realistic information set.** Forecasts are issued at 13:00 Danish time with only the data that would really be available at that moment (Nord Pool prices published at 12:45, day-ahead lags of 48 h or more, archived weather forecasts instead of observed weather).
- **Seven horizons, 1 to 48 hours.** The value of renewable information is measured horizon by horizon, against an ex post benchmark that shows the maximum potential gain.
- **Four model families and their hybrids.** XGBoost, LightGBM, Ridge regression and a Temporal Fusion Transformer, combined into horizon-specific ensembles (HYB_TREE, HYB_TFT, HYB_ALL).
- **Honest evaluation.** Chronological train/test split (train 2021–2023, test 2024), cross-validation with a 48-hour gap, Diebold–Mariano tests with Holm correction, and SHAP attribution.
- **Robustness check** on Eastern Denmark (DK2).

## Selected results

<p align="center">
  <img src="figures/fig12_rmse_by_horizon.png" width="720" alt="Test RMSE by forecast horizon for each model and the HYB_ALL ensemble">
</p>

*Test RMSE in 2024 by forecast horizon (Figure 12 of the article). The proposed four-model ensemble, HYB_ALL, is shown in black.*

<p align="center">
  <img src="figures/fig09_renewable_gain_by_horizon.png" width="720" alt="RMSE reduction obtained with renewable information by forecast horizon, 2024 and 2023">
</p>

*RMSE reduction relative to the model without renewables (E1), by horizon, for 2024 and 2023: lagged real-time renewables (operational) versus contemporaneous renewables (ex post benchmark). Hollow markers are not significant under Diebold–Mariano tests at the Holm-adjusted 5% level.*

<p align="center">
  <img src="figures/fig14_ensemble_weights.png" width="720" alt="Weights of each model in the HYB_ALL ensemble by horizon">
</p>

*Weight of each component model in HYB_ALL by horizon, without (E1) and with (E2) lagged renewable information.*

<p align="center">
  <img src="figures/fig11_shap_share_by_horizon.png" width="640" alt="Share of the total mean absolute SHAP value attributed to renewable features, by forecast horizon">
</p>

*SHAP attribution: share of the total mean |SHAP| attributed to the renewable features, by forecast horizon.*

## Repository structure

```
.
├── Code_DK1_forecasting_v2.ipynb      # Main pipeline for DK1 (Blocks 0–15 and figure blocks)
├── Code_DK2_forecasting_v2.ipynb      # Same pipeline with ZONE = "DK2" (robustness check, Table A3)
├── Descarga_datos_revision_DK1.ipynb  # Optional: downloads raw data from the public APIs and builds the master files
├── datos_revision_sustainability.zip  # Hourly master data sets for DK1 and DK2, 2021–2024 (UTC)
├── figures/                           # Figures shown in this README
└── docs/
    └── Supplementary_S1_README.txt    # Supplementary File S1 submitted with the article
```

## How to reproduce

No code needs to be edited. Only the location of the data matters.

1. Unzip `datos_revision_sustainability.zip`. It creates the folder `datos_revision_sustainability/` with `00_MAESTRO_DK1.csv` and `00_MAESTRO_DK2.csv`.
2. Choose where to run:
   - **Google Colab (recommended):** copy the folder to `My Drive/datos_revision_sustainability`, open `Code_DK1_forecasting_v2.ipynb` in Colab and run Block 0. It mounts your Drive.
   - **Local Jupyter:** keep the folder next to the notebooks. Block 0 uses it automatically when Google Drive is not available.
3. Run Block 0 first in every session, then the blocks in order. Each block saves what the next one needs, so later blocks can be re-run on their own.

Results are written to `datos_revision_sustainability/salidas_v2_DK1/` (or `salidas_v2_DK2/`).

| Block | Content | Article output |
|---|---|---|
| 0 | Setup, configuration, helpers, package installation | |
| 1 | Data loading, coverage and source checks | Table 5 |
| 1b | Temperature gap filling with JMA GSM (needs internet) | |
| 2 | Day-ahead features (issue at 13:00; lags ≥ 48 h) | |
| 3 | Chronological split: train 2021–2023, test 2024 | |
| 4 | Persistence and seasonal benchmarks | Table 6 |
| 5 | Hyperparameter search (chronological CV, 48-h gap) | Table 3 |
| 6–7 | Predictions on 2024, metrics, Diebold–Mariano tests, SHAP | Table 6 |
| 8 | Day-ahead figures | Figures 3–8 |
| 9, 9b, 9c | Renewable information by horizon | Tables 2, 7–9; Figures 9–11 |
| 10–13 | XGBoost, TFT (GPU recommended), LightGBM and Ridge components | |
| 14–15d | Hybrid ensembles and benchmarks | Tables 10–14, A1–A2; Figures 12–15 |

**DK2 (Table A3):** open `Code_DK2_forecasting_v2.ipynb` and run Blocks 0, 1, 1b, 2, 3, 4, 5, 6, 7 and 9.

**Software and run time:** Python 3 on Google Colab. Block 0 installs `xgboost`, `lightgbm`, `shap` and `holidays`; Blocks 11–12 install `darts[torch]`. The random seed is fixed (42). The full DK1 pipeline takes a few hours, mostly in Blocks 5, 9, 11 and 12. See `requirements.txt` for a local setup.

## Data

All series are hourly, indexed in UTC, from 1 January 2021 to 31 December 2024.

| Prefix | Content | Source |
|---|---|---|
| `set_` | Settlement data (gross consumption, self-consumption, solar, wind, net exchange), used for the target and the ex post benchmarks | Energinet, Energi Data Service (ProductionConsumptionSettlement) |
| `rt_` | Real-time data (total load, solar, wind, net exchange), used for all lagged predictors | Energinet (ElectricityBalanceNonv) |
| `fc_` | Day-ahead solar and wind forecasts published at 18:00 | Energinet (Forecasts_Hour) |
| `price_DA_EUR` | Day-ahead price, published at 12:45 | Energinet (Elspotprices) |
| `temp_fc_d1/d2/d3` | Archived GFS temperature forecasts made 1, 2 and 3 days ahead | Open-Meteo (Previous Runs API) |
| `temp_obs` | Observed temperature (descriptive checks only) | Open-Meteo |

The data come from public sources and are redistributed here for reproducibility, subject to their providers' terms. Please cite Energinet (Energi Data Service) and Open-Meteo when reusing them. To rebuild the master files from the APIs, run `Descarga_datos_revision_DK1.ipynb` (comments in Spanish; set `ZONA = "DK1"` or `"DK2"`).

## Citation

If you use this code or data, please cite the article:

> Rondón Cordero, V. H., Montuori, L., & Alcázar-Ortega, M. (2026). The Horizon-Dependent Value of Renewable Information for Electricity Consumption Forecasting in Sustainable Power Systems: A Hybrid Ensemble Approach for Western Denmark (DK1). *Sustainability*, 18(23), 12433. https://doi.org/10.3390/su182312433

```bibtex
@article{rondon2026horizon,
  title   = {The Horizon-Dependent Value of Renewable Information for Electricity Consumption Forecasting in Sustainable Power Systems: A Hybrid Ensemble Approach for Western Denmark (DK1)},
  author  = {Rond{\'o}n Cordero, Victor Hugo and Montuori, Lina and Alc{\'a}zar-Ortega, Manuel},
  journal = {Sustainability},
  volume  = {18},
  number  = {23},
  pages   = {12433},
  year    = {2026},
  doi     = {10.3390/su182312433}
}
```

A `CITATION.cff` file is also included, so GitHub shows a "Cite this repository" button.

## Author

**Victor Hugo Rondón Cordero** · PhD candidate, Institute for Energy Engineering, Universitat Politècnica de València
Machine learning and forecasting for energy systems

[ORCID](https://orcid.org/0000-0002-8647-5909) · [Google Scholar](https://scholar.google.com/citations?user=vmvCPdUAAAAJ)

## License

The code is released under the MIT License (see `LICENSE`). The data remain subject to the terms of their original providers.
