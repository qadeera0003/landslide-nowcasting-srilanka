# Which Slope Fails Next? Slope-Level Landslide Nowcasting for Cyclone Ditwah, Sri Lanka

Final Year Project, BSc (Hons) Business Data Analytics, University of Westminster / IIT Sri Lanka
Author: Fathima Qadeera Zivar | Supervisor: Rochelle Comester

## Problem
During Cyclone Ditwah (25 Nov - 5 Dec 2025), landslide warnings in Sri Lanka were issued for whole
Divisional Secretariat (DS) divisions using 24-hour rainfall thresholds. Over 1,200 landslides occurred,
but inspection teams could not tell which slopes to check first.
This project ranks every 30 m slope cell by its chance of failing during an extreme rainfall event, explains
why, shows how confident the model is, and tests the ranking against the warnings that were actually issued.

## Study area
Kandy, Kegalle, Matale, Nuwara Eliya, Badulla and Ratnapura districts. 30 m grid in UTM 44N (EPSG:32644),
4145 x 6571 cells (27.2 M), of which about 12.0 M are valid slope cells (slope >= 5 degrees, not water).

## Data (all free / open)
| Code | Dataset | Source | Role |
|---|---|---|---|
| C01 | Sentinel-1 radar (VV/VH, asc + desc) | Copernicus via Earth Engine | Pre-storm slope condition; works through cloud |
| C02 | Sentinel-2 optical, NDVI, monthly NDVI | Copernicus via Earth Engine | Vegetation, bare soil, NDVI trend |
| C03 | Copernicus DEM 30 m | Copernicus via Earth Engine | Master grid + terrain features |
| C04 | GPM IMERG V07 (30-min) | NASA via Earth Engine | Rainfall trigger (product 1) |
| C16 | GSMaP v8 (hourly) | JAXA via Earth Engine | Rainfall trigger (product 2) |
| C17 | CHIRPS (daily) | UCSB-CHC via Earth Engine | Rainfall trigger (product 3) |
| R0 | NOAA GSOD Sri Lankan stations (Jan-Aug 2025) | NOAA NCEI | Validating satellite rainfall against gauges |
| C05 | ESA WorldCover 2021 | ESA via Earth Engine | Land cover |
| C06 | SoilGrids 2.0 (0-30 cm) | ISRIC via Earth Engine | Clay / sand / silt |
| C07 | OpenStreetMap roads + waterways | Geofabrik | Distance to roads / rivers |
| C08 | Google Open Buildings v3 | Google via Earth Engine | Exposure (impact layer only) |
| C09 | WorldPop 2020 | WorldPop via Earth Engine | Exposure (impact layer only) |
| C10 | NBRO Ditwah landslide maps (PDF) | NBRO | Visual cross-check |
| C11 | UNOSAT Ditwah landslide extent | UNOSAT / UNESCO IHP-WINS | Landslide labels |
| C12 | Sentinel Asia emergency products | Sentinel Asia (MBRSC, TASA, EOS-RS) | Independent label check |
| C13 | DMC landslide warnings (3,300 records) | ditwahLandslide R package (CRAN) | Official baseline to beat |
| C14 | Landslide4Sense (3,799 / 245 / 800 patches) | IARAI (Hugging Face mirror) | U-Net pretraining |
| A01 | geoBoundaries ADM3 (DS divisions) | geoBoundaries | Joins warnings to the grid |

Raw data (about 7.8 GB) is kept in Google Drive and is not stored in this repo. See docs/data_register.csv.

## Pipeline and status
| Stage | Work | Status |
|---|---|---|
| 1 | Data acquisition (Earth Engine exports, downloads, register) | Done |
| 2 | Preprocessing: 30 m data cube, 33 aligned layers, terrain derivatives (WhiteboxTools) | Done |
| 3 | Labels (UNOSAT to 30 m), rainfall features, warnings matched to DS divisions | Done |
| 4 | Training table: 241,362 cells, 5:1 negative sampling, >= 500 m buffer | Done |
| 5 | Susceptibility models (logistic regression, LightGBM, SHAP, leave-one-district-out CV) | In progress |
| 6 | Satellite detectability test + rainfall validation against gauges | In progress |
| 7 | Storm-level failure model with rainfall uncertainty (3 products) | In progress |
| 8 | U-Net landslide mapping (Landslide4Sense pretraining) | Planned |
| 9 | Impact layer (buildings and people below risky slopes) | Planned |
| 10 | Evaluation vs official warnings, decision layer, Streamlit dashboard | Planned |

## Preliminary findings
- UNOSAT landslide cells on the 30 m grid: 42,827. Ratnapura has only 49, so it is excluded from training (labels unreliable).
- Median slope: 21.6 degrees at landslide cells vs 16.6 at non-landslide cells.
- 99.9% of landslide cells were in DS divisions that reached a Level 3 warning, but so were 96.9% of
  non-landslide cells. The warnings catch nearly everything but cannot separate slopes. That is the gap this project addresses.
- Ditwah storm-total rainfall (25 Nov - 5 Dec, area mean): GSMaP 337 mm, IMERG 246 mm, CHIRPS 188 mm.
  The spread between products is used as rainfall uncertainty.
- Open gauge archives (NOAA GSOD) hold no Sri Lankan records after Aug 2025, so satellite rainfall is checked against
  gauges for Jan-Aug 2025.

## Repository structure
notebooks/   00_github_sync, 01_data_acquisition, 02_build_datasets, 03_models_susceptibility, P1_poster_figures
docs/        data_register.csv, D0_data_dictionary.csv, D5_summary_landslide_vs_not.csv
outputs/     figures/, tables/, models/

## How to run
1. Copy the Drive folder structure FYP_Landslide/00_admin ... 08_report.
2. Create a Google Earth Engine project (noncommercial) and put its ID in cell 0.2 of notebook 01.
3. Run the notebooks in order in Google Colab. 01 exports raw data to Drive; 02 builds the cube and training table;
   03 trains and evaluates the models.
Main libraries: earthengine-api, rasterio, geopandas, whitebox, numpy, pandas, scipy, scikit-learn, lightgbm, shap.

## Ethics
Class 1 (low risk): no participants and no personal data. Buildings and population are counted per 30 m cell.
The tool is decision support only, alongside NBRO and DMC, and is not deployed.
