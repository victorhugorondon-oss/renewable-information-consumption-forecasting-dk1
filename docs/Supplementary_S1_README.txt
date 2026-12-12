SUPPLEMENTARY FILE S1 - CODE AND DATA
=====================================

Article: The Horizon-Dependent Value of Renewable Information for Electricity
Consumption Forecasting in Sustainable Power Systems: A Hybrid Ensemble Approach
for Western Denmark (DK1). Sustainability, manuscript sustainability-4690314.

This package reproduces all tables and figures of the article. No code needs to
be edited; only the location of the data files matters (Section 3).


1. CONTENTS
-----------
Code_DK1_forecasting_v2.ipynb      Main pipeline for DK1 (Blocks 0-15 and figure blocks).
Code_DK2_forecasting_v2.ipynb      Same notebook with ZONE = "DK2" (robustness check, Table A3).
Descarga_datos_revision_DK1.ipynb  Optional. Downloads the raw data from the public APIs and
                                   builds the master files (comments in Spanish;
                                   set ZONA = "DK1" or "DK2").
00_MAESTRO_DK1.csv                 Hourly master data set for DK1, 2021-2024, UTC.
00_MAESTRO_DK2.csv                 Hourly master data set for DK2, 2021-2024, UTC.
README.txt                         This file.


2. DATA
-------
All series are hourly and indexed in UTC (1 January 2021 to 31 December 2024).
Calendar variables are built in Danish local time inside the code.

Columns:
  set_          Settlement data (gross consumption, self-consumption, solar, onshore
                and offshore wind, net exchange). Used only for the target and the
                ex post benchmarks.
                Source: Energinet, Energi Data Service, ProductionConsumptionSettlement.
  rt_           Real-time data (total load, solar, wind, net exchange). Used for all
                lagged predictors.
                Source: Energinet, ElectricityBalanceNonv.
  fc_           Day-ahead solar, onshore and offshore wind forecasts, published at
                18:00 Danish time. Used in scenario E5.
                Source: Energinet, Forecasts_Hour.
  price_DA_EUR  Day-ahead price, published at 12:45.
                Source: Energinet, Elspotprices.
  temp_fc_d1/d2/d3
                Archived GFS temperature forecasts made 1, 2 and 3 days before;
                simple mean of four points.
                Source: Open-Meteo, Previous Runs API.
  temp_obs      Observed temperature (descriptive checks only). Source: Open-Meteo.

Target: gross consumption minus solar and local self-consumption (computed in Block 1).
Units: hourly values in MWh/h (average MW). Net exchange is positive for imports.
Temperature points: DK1 = Aarhus, Aalborg, Odense, Esbjerg;
                    DK2 = Copenhagen, Roskilde, Naestved, Helsingor.
Hours without a GFS archive are filled in Block 1b with the JMA GSM forecast of the
same lead time. Block 1b downloads these values from Open-Meteo, so it needs an
internet connection.


3. WHERE TO PUT THE DATA (NO CODE CHANGES)
------------------------------------------
Block 0 looks for a folder named datos_revision_sustainability.

Option A - Google Colab (recommended)
  1. In your own Google Drive, create the folder:  My Drive/datos_revision_sustainability
  2. Copy 00_MAESTRO_DK1.csv and 00_MAESTRO_DK2.csv into it.
  3. Open the notebook in Colab and run Block 0. It asks for permission to mount
     your Drive.

Option B - Local Jupyter
  Place the folder datos_revision_sustainability, with the two CSV files, next to
  the notebook. Block 0 uses it automatically when Google Drive is not available.

Results are written to datos_revision_sustainability/salidas_v2_DK1/
(or salidas_v2_DK2/).


4. RUN ORDER AND OUTPUTS (DK1)
------------------------------
Run Block 0 first in every session, then run the blocks in order. Each block reads
what the previous blocks saved, so a later block can be re-run without repeating
the earlier ones.

  Block 0    Setup, configuration, helpers, package installation
  Block 1    Data loading, coverage and source checks ............ Table 5
  Block 1b   Temperature gap filling (JMA GSM)
  Block 2    Day-ahead features (issue at 13:00; lags >= 48 h)
  Block 3    Chronological split: train 2021-2023, test 2024
  Block 4    Persistence and seasonal benchmarks ................. Table 6
  Block 5    Hyperparameter search (chronological CV, 48-h gap) .. Table 3
  Block 6    Predictions on 2024
  Block 7    Metrics, Diebold-Mariano tests (Holm), SHAP ......... Table 6
  Block 8    Day-ahead figures ................................... Figures 3-8
  Block 9    Renewable information by horizon, 2024 and 2023 ..... Tables 2, 7-9
  Block 9b   Ex post potential captured .......................... Figure 10
  Block 9c   Gain by horizon and SHAP share ...................... Figures 9 and 11
  Block 10   XGBoost components of the hybrids
  Block 11   Temporal Fusion Transformer, E1 (GPU recommended)
  Block 12   Temporal Fusion Transformer, E2 (GPU recommended)
  Block 13   LightGBM and Ridge components
  Block 14   Partial ensembles (HYB_TREE, HYB_TFT) ............... Tables 10-12, A1-A2
  Block 15   HYB_ALL vs best single model and equal weights ...... Tables 13-14
  Block 15b  RMSE by horizon ..................................... Figure 12
  Block 15c  Renewable gain by model and horizon ................. Figure 13
  Block 15d  Ensemble weights and HYB_ALL comparison ............. Figures 14-15

DK2 (Table A3): open Code_DK2_forecasting_v2.ipynb (ZONE = "DK2" in Block 0) and
run Blocks 0, 1, 1b, 2, 3, 4, 5, 6, 7 and 9.


5. MAIN OUTPUT FILES
--------------------
The output folder contains the article tables as CSV files and the time-stamped
out-of-sample forecasts:
  predictions_dayahead_2024.csv
  predictions_horizon_2024.csv, predictions_horizon_2023.csv
  predictions_hybrids_2024.csv


6. SOFTWARE AND RUN TIME
------------------------
Python 3 in Google Colab. Block 0 installs xgboost, lightgbm, shap and holidays;
Blocks 11-12 install darts[torch]. The random seed is fixed (42). The full DK1
pipeline takes a few hours on Colab, mostly in Blocks 5, 9, 11 and 12; use a GPU
runtime for Blocks 11-12.


7. DATA LICENCE
---------------
The data come from public sources and are redistributed here for reproducibility,
subject to their providers' terms. Please cite Energinet (Energi Data Service) and
Open-Meteo when reusing them.
