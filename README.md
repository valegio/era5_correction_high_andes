
# Evaluating CAMELS-CL as a reference for bias-correcting ERA5-Land in the high Andes of Chile

*Capstone project for the YSE Environmental Data Science Certificate.*
*Author: Valentina Giovanetti · Last updated: December 2026*

## Project description
High-altitude salt flats in Chile are difficult to access and local meteorological stations are scarce. This project is a dataset-evaluation study: it assesses the degree of congruence between two bias-correction references for ERA5-Land: local INIA station observations and CAMELS-CL, with the aim of identifying where the two references produce similar corrections and where they diverge, and what this implies for unmonitored salt flats such as Maricunga.

This project builds on a previous work (currently in preparation for submission) where QDM was adopted for bias correction given its wide use for ERA5 in the literature. As part of the YSE Environmental Data Science Certificate, I am now examining this step in more detail: inspecting distributions and assessing whether QDM is appropriate given the observed data, rather than applying it solely because the literature supports it. I retain QDM to preserve continuity with the prior study.


## Research question

**How congruent are the QDM corrections of ERA5-Land obtained using CAMELS-CL versus INIA station observations as references, and where do they diverge most?**

## Data

INIA station records serve as the local observational reference, ERA5-Land is the gridded product to correct, and CAMELS-CL is the alternative reference. All three are matched on date and site and combined into long-format cleaned files (one row per site per day). INIA is paired with the station-pixel ERA5-Land extraction (point-to-pixel), while CAMELS-CL is paired with the basin-mean ERA5-Land extraction (basin-to-basin). QDM is applied to ERA5-Land twice: once against INIA and once against CAMELS-CL, and the two corrected series are compared to assess congruence and divergence between references.

| File | Description | Source |
|------|-------------|--------|
| `raw_data/era5_daily_putre_caspana_basins.csv` | Daily basin-mean ERA5-Land time series for the Putre and Caspana basins. Contains ~50 variables, including total precipitation (m) and 2-m temperature (K). | Copernicus, ERA5-Land — downloaded [2026/11/15] via [Google Earth Engine](https://code.earthengine.google.com/7d67c1e504f3e2f7c31466281530c7fc) | 
| `raw_data/era5_daily_putre_caspana_stations.csv` | Daily ERA5-Land time series sampled at the pixel containing each station (Putre and Caspana). Contains ~50 variables, including total precipitation (m) and 2-m temperature (K). | Copernicus — downloaded [2026/11/15] via [Google Earth Engine](https://code.earthengine.google.com/004b13d4935d194e7a9ea730ba55f6af)  |
| `raw_data/inia_caspana_20261115.csv` | Raw daily meteorological observations of temperature (°C) and precipitation (mm) from the INIA Agroclimatic Network station at Caspana station | INIA Agroclimatic Network - downloaded [2026/11/15] via [INIA](https://agrometeorologia.cl/) |
| `raw_data/inia_putre_20261115.csv` | Raw daily meteorological observations of temperature (°C) and precipitation (mm) from the INIA Agroclimatic Network station at Putre station | INIA Agroclimatic Network - downloaded [2026/11/15] via [INIA](https://agrometeorologia.cl/) |
| `raw_data/tmean_cr2met_C_day.csv` | Daily mean 2-m temperature (°C) from CAMELS-CL for the basin containing each station. | CR2, CAMELS-CL202201 - downloaded [2026/11/15] via [CAMELS-CL](https://camels.cr2.cl/) |
| `raw_data/precip_cr2met_mm_day.csv` | Daily precipitation (mm/day) from the CAMELS-CL dataset for the basin containing each station. | CR2, CAMELS-CL202201 - downloaded [2026/11/15] via [CAMELS-CL](https://camels.cr2.cl/) |
| `clean_data/1_camels_daily_putre_caspana_basins_clean.csv` | Cleaned daily CAMELS-CL time series aggregated to the Putre and Caspana basins. Contains only precipitation (mm/day) and temperature (°C). One row per basin per day | Made by `scripts/1_data_clean.ipynb` |
| `clean_data/1_era5_daily_putre_caspana_basins_clean.csv` | Cleaned daily basin-mean ERA5-Land time series for the Putre and Caspana basins. Contains only precipitation (mm/day) and temperature (°C). One row per basin per day. | Made by `scripts/1_data_clean.ipynb` |
| `clean_data/1_era5_daily_putre_caspana_stations_clean.csv` | Cleaned daily ERA5-Land time series sampled at the pixel containing each station. Contains only precipitation (mm/day) and temperature (°C). One row per station per day | Made by `scripts/1_data_clean.ipynb` |
| `clean_data/1_inia_daily_putre_caspana_stations_clean.csv` | Cleaned daily INIA station observations for Putre and Caspana, combined into a single file. Contains only precipitation (mm/day) and temperature (°C). One row per station per day, with station metadata attached. | Made by `scripts/1_data_clean.ipynb` |


## Repository structure

```
era5_correction_high_andes/
├── README.md                    ← you are here
├── raw_data/                    ← original data, never edited
|    ├── era5_daily_putre_caspana_basins.csv
|    ├── era5_daily_putre_caspana_stations.csv
|    ├── inia_caspana_20261215.csv
|    ├── inia_putre_20261215.csv
|    ├── tmean_cr2met_C_day.csv
│   └── precip_cr2met_mm_day.csv
├── clean_data/                  ← output of 1_data_clean.ipynb
|    ├── 1_camels_daily_putre_caspana_basins_clean.csv
|    ├── 1_era5_daily_putre_caspana_basins_clean.csv
|    ├── 1_era5_daily_putre_caspana_stations_clean.csv
│   └── 1_inia_daily_putre_caspana_stations_clean.csv
├── figures/                     ← plots and tables
|    ├── 2_precipitation_putre_era5_inia_scatter.png
|    ├── 2_precipitation_putre_era5_inia_histogram.png
|    ├── 2_precipitation_putre_era5_inia_qqplot.png
|    ├── 2_precipitation_putre_era5_camels_scatter.png
|    ├── 2_precipitation_putre_era5_camels_histogram.png
|    ├── 2_precipitation_putre_era5_camels_qqplot.png
|    ├── 2_precipitation_caspana_era5_inia_scatter.png
|    ├── 2_precipitation_caspana_era5_inia_histogram.png
|    ├── 2_precipitation_caspana_era5_inia_qqplot.png
|    ├── 2_precipitation_caspana_era5_camels_scatter.png
|    ├── 2_precipitation_caspana_era5_camels_histogram.png
|    ├── 2_precipitation_caspana_era5_camels_qqplot.png
|    ├── 2_temperature_putre_era5_inia_scatter.png
|    ├── 2_temperature_putre_era5_inia_histogram.png
|    ├── 2_temperature_putre_era5_inia_qqplot.png
|    ├── 2_temperature_putre_era5_camels_scatter.png
|    ├──2_temperature_putre_era5_camels_histogram.png
|    ├──2_temperature_putre_era5_camels_qqplot.png
|    ├──2_temperature_caspana_era5_inia_scatter.png
|    ├──2_temperature_caspana_era5_inia_histogram.png
|    ├──2_temperature_caspana_era5_inia_qqplot.png
|    ├──2_temperature_caspana_era5_camels_scatter.png
|    ├──2_temperature_caspana_era5_camels_histogram.png
|    ├──2_temperature_caspana_era5_camels_qqplot.png
└── scripts/                     ← notebooks, numbered in the order they run
    ├── 0_project_setup.ipynb
    ├── 1_data_clean.ipynb
    └── 2_EDA.ipynb
```

## How to run the code

All scripts are Google Colab notebooks written in R. Run them in number order:

1. `scripts/0_project_setup.ipynb` creates the project folder and subfolders in Google Drive.
2. `scripts/1_data_clean.ipynb` reads 6 raw files, reshapes and joins them, and writes
   -  `clean_data/1_camels_daily_putre_caspana_basins_clean.csv`
   -  `clean_data/1_era5_daily_putre_caspana_basins_clean.csv`
   -  `clean_data/1_era5_daily_putre_caspana_stations_clean.csv`
   -  `clean_data/1_inia_daily_putre_caspana_stations_clean.csv`
3. `scripts/2_EDA.ipynb` 
   
Each notebook mounts Google Drive with one Python cell (`drive.mount()`), then switches to the R runtime. See the notes at the top of each notebook.

## Data cleaning steps (`1_data_clean.ipynb`)

1. **Selected only the needed ERA5-Land variables**. From the ~150 columns in the raw ERA5-Land CSV, I kept date, site, temperature_2m, and total_precipitation_sum.
2. **Converted ERA5-Land units**. Temperature from K to °C (- 273.15), precipitation from m to mm (* 1000). Applied identically to both ERA5 extractions (basin-aggregated and station-pixel).
3. **Reshaped CAMELS-CL**. Renamed basin IDs: 1210001 to putre and 2105002 to caspana and transformed data from wide to long with pivot_longer(). Temperature and precipitation were reshaped separately, then merged by date and site.
4. **Standardised the INIA files**. Skipped the 5-line header (skip = 5), renamed the columns to date, temperature_c_inia, and precipitation_mm_inia, added a site column, combined both stations with rbind(), and parsed dates from dd-mm-YYYY to Date.
5. **Impute rows with missing values** in the INIA temperature and precipitation columns: 23 rows with NA were imputed using interpolation.
   
**Known data issues:**
- Temporal coverage differs: ERA5-Land 1950–2026, CAMELS-CL 1979–2020, INIA 2014–2026. The common calibration window is limited to ~2014 to 2020. 

## Status and next steps

- [x] Set up the project folder and GitHub repository
- [x] Clean and combine the raw data
- [x] Exploratory Data Analysis
- [ ] Apply QDM: (1) ERA5 pixel vs. INIA, (2) ERA5 basin vs. CAMELS-CL
- [ ] Apply both transfer functions to basin-averaged ERA5 and assess congruence
- [ ] Apply both transfer functions to pixel sampled ERA5 and assess congruence

## AI Disclosure 
I used DeepSeek as a writing aid throughout this project. The AI helped me structure and translate ideas from Spanish, and summarize what the script does, to create this README. The research question, the selection of datasets and correction method, the decision to use Putre and Caspana as study basins, and all code in `1_data_clean.ipynb` and `2_EDA.ipynb` are my own. The `0_project_setup` script is based on a template provided in the course.
