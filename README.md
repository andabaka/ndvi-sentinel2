# Extracting Forest NDVI from Sentinel-2 with Google Earth Engine

Mean summer (June–August) NDVI of forest pixels in a study area in Croatia,
2019–2025, computed from Sentinel-2 imagery and the ESA WorldCover forest
mask using the Earth Engine Python API.

![Mean summer NDVI](ndvi_timeseries.png)

![NDVI map](ndvi_map.png)

## Contents
- `forest_ndvi_timeseries.ipynb` – the notebook
- `ndvi_timeseries.csv` – results table
- `requirements.txt` – Python packages

## Requirements
- Python 3.x (tested with 3.15)
- A Google Earth Engine account and a Cloud project

## Usage
1. Create a virtual environment and install the packages:
   `pip install -r requirements.txt`
2. Authenticate once: `earthengine authenticate`
3. Set your project ID in the first code cell (`GEE_PROJECT`).
4. Run the notebook from top to bottom.

## Data
- Sentinel-2 Surface Reflectance (Copernicus / ESA), via Google Earth Engine
- ESA WorldCover v200 (2021)