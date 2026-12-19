<p align="center">
  <a href="https://github.com/Nora-Research-Lab">
    <img src="https://img.shields.io/badge/GitHub-NORA%20Research%20Lab-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://huggingface.co/NoraResearchLab">
    <img src="https://img.shields.io/badge/Hugging%20Face-NoraResearchLab-FFD21E?style=for-the-badge&logo=huggingface&logoColor=yellow" alt="Hugging Face"/>
  </a>
  <a href="https://www.linkedin.com/company/nora-research-lab">
    <img src="https://img.shields.io/badge/LinkedIn-NORA%20Research%20Lab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://x.com/noraresearchlab">
    <img src="https://img.shields.io/badge/X-@noraresearchlab-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
  </a>
</p>

<p align="center">
  🌐 <a href="https://www.noraresearchlab.site">www.noraresearchlab.site</a>
</p>

# Land‑Cover Transitions and Fire‑Risk Hotspots in Pará, Brazil 2001‑2021

> Dataset and analysis of land‑cover change and fire‑risk hotspots in Pará, Brazil from 2001 to 2021.

## 🔗 Quick Links

- [🌐 Website](https://www.noraresearchlab.site)
- [📰 Project update](https://www.noraresearchlab.site/#/publication/par-land-cover-fire-risk)
- [🤗 Hugging Face](https://huggingface.co/datasets/NoraResearchLab/par-land-cover-fire-risk)
- [💻 GitHub](https://github.com/Nora-Research-Lab/par-land-cover-fire-risk)
- [💼 LinkedIn](https://www.linkedin.com/company/nora-research-lab)

## Overview
This repository contains the data, maps, and analysis results for the study *Land‑Cover Transitions and Fire‑Risk Hotspots in Pará, Brazil 2001‑2021*. The analysis uses MODIS land‑cover product LC_Type1 (MODIS/061/MCD12Q1) to quantify changes in vegetation classes and assess fire‑risk hotspots over the study area.

## Contents
| File | Description |
|------|-------------|
| `README.txt` | Original archive description |
| `datasets/csv/class_change.csv` | Pairwise class transition counts and percentages |
| `datasets/csv/class_composition.csv` | Class composition statistics for 2001‑2021 |
| `datasets/csv/timeseries.csv` | Area‑mean time series of land‑cover classes |
| `datasets/csv/grid_statistics.csv` | Per‑cell statistics for the analysis grid |
| `datasets/geojson/analysis_grid.geojson` | GeoJSON of the analysis grid with per‑cell statistics |
| `datasets/geojson/study_area.geojson` | Polygon of the study area |
| `datasets/geotiff/raster_composite.tif` | Raster composite of the study area |
| `datasets/json/analysis_result.json` | Machine‑readable full analysis result |
| `datasets/json/analysis_statistics.json` | Deterministic statistics for the analysis |
| `datasets/json/manifest.json` | Artifact manifest |
| `assets/map_last_year.png` | Map of the last year (2021) |
| `assets/map_mean.png` | Map of the mean over 2001‑2021 |
| `assets/map_study_area.png` | Map of the study area |
| `land-cover-transitions-and-fire-risk-hotspots-in-par-brazil-between-2001-and-202-research-report.pdf` | Full PDF report |
| `land-cover-transitions-and-fire-risk-hotspots-in-par-brazil-between-2001-and-202-report.json` | Structured JSON research record |

## Data structure
The primary data are in CSV, GeoJSON, GeoTIFF, and JSON formats. Key fields include:
- **class_change.csv**: `from_class`, `to_class`, `pixels`, `percent_of_area`.
- **class_composition.csv**: `class_value`, `label`, `pixel_count`, `percent`, `area_km2`.
- **timeseries.csv**: `timestamp`, `value` (mean class value), `pixel_count`, `stddev`, `min`, `max`.
- **grid_statistics.csv**: per‑cell statistics such as `mean`, `min`, `max`, `stddev`.

## Usage
```python
import pandas as pd
# Load class composition
comp = pd.read_csv('datasets/csv/class_composition.csv')
print(comp.head())

# Load analysis grid GeoJSON
import geopandas as gpd
grid = gpd.read_file('datasets/geojson/analysis_grid.geojson')
print(grid.head())
```

## Methodology and sources
The analysis uses the MODIS Land Cover Type Yearly Global 500 m dataset (LC_Type1) from MODIS/061/MCD12Q1. Class transitions are calculated by comparing yearly land‑cover maps, and fire‑risk hotspots are identified by combining land‑cover change with temperature and precipitation data (not included in the current repository but referenced in the report). Statistical summaries are provided in `analysis_statistics.json`.

## Limitations
- The `derived_pixel_sample.csv` and `original_pixel_sample.csv` files contain no rows.
- The analysis grid contains 110 cells; spatial resolution is limited by the MODIS 500 m product.
- Fire‑risk hotspot identification relies on ancillary temperature and precipitation datasets that are not part of this repository.

## Figures
![Map of the last year](assets/map_last_year.png)
![Map of the mean over 2001‑2021](assets/map_mean.png)
![Map of the study area](assets/map_study_area.png)

---

<p align="center">Published by <a href="https://www.noraresearchlab.site">NORA Research Lab</a></p>
