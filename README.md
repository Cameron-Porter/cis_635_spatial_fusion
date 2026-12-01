# ChildReach

ChildReach is a Streamlit dashboard for exploring child population and food insecurity across Mozambique's districts. It combines WorldPop population estimates, geoBoundaries administrative boundaries, and IPC food insecurity data into maps and district comparisons.

## What you can explore

- Switch between estimated under-18 population, IPC Phase 3+ percentage, and an exposure proxy that combines the two.
- Search for a district and inspect its values.
- Adjust the top-N table to compare districts with the highest exposure proxies.
- See how many districts have usable data. Missing or non-comparable areas are hatched on the map.

The dashboard reads saved processed files. You do not need to run the notebooks or download the raw raster to use it.

## Run locally

The project has been tested with Python 3.14 on Windows. Clone the repository and run the commands below from its root.

```bash
git clone https://github.com/Cameron-Porter/cis_635_spatial_fusion.git
cd cis_635_spatial_fusion
```

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app/childreach_app.py
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app/childreach_app.py
```

Open the local URL printed by Streamlit, usually `http://localhost:8501`. Stop the app with `Ctrl+C` in the terminal.

The app expects these files to remain in `data/processed/`:

- `moz_adm2_under18_2019.gpkg`
- `moz_adm2_under18_ipc_2022_safe.csv`

## Data and interpretation

| Layer | Source | What it measures |
| --- | --- | --- |
| District boundaries | [geoBoundaries gbOpen Mozambique ADM2](https://www.geoboundaries.org/api/current/gbOpen/MOZ/ADM2/) | 159 administrative areas; source geometry from Mozambique INE and OCHA ROSEA |
| Child population | [WorldPop under-18 estimates, R2025A v1](https://doi.org/10.5258/SOTON/WP00847) | Estimated people under 18 in 2019, summed from approximately 100 m raster cells into districts |
| Food insecurity | [IPC data on HDX](https://data.humdata.org/dataset/6ec3aca3-7aa0-49b4-83d8-3df88fa7ae0d) | Phase 3+ share of the analyzed population from the November 2022 analysis, covering October 2022 through March 2023 |

Population estimates are available for **157 of 159 districts**. Ilha Licom and Ilha Risunodo have no valid raster cells and remain missing. The IPC join matches 145 district records, of which **137 have usable Phase 3+ percentages**. Only clear one-to-one spelling or city-name matches are applied; ambiguous reporting areas remain unmatched.

The exposure proxy is:

```text
2019 estimated under-18 population x 2022 IPC Phase 3+ fraction
```

This is a comparison indicator, **not a measured count of food-insecure children or an aid priority score**. The inputs refer to different years, and the IPC percentage is not child-specific. Missing values remain missing rather than becoming zero.

A July 2026 IPC snapshot is also retained for comparison, but it has usable values for only 46 districts. It is not mixed into the dashboard's 2022 layer.

## Generate maps and run tests

In PowerShell:

```powershell
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe -m childreach.final_maps
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

In Bash, with the virtual environment active:

```bash
PYTHONPATH=src python -m childreach.final_maps
PYTHONPATH=src python -m unittest discover -s tests -v
```

The map command validates the join and regenerates two images in `figures/`:

- `moz_ipc_phase3plus_percent_2022.png`
- `moz_under18_phase3plus_exposure_proxy_2022.png`

The tests check joins, missing values, indicator calculations, map rendering, and dashboard helpers. The population map is generated separately by notebook 09.

## Reproduce the data processing

Use the project environment as your Jupyter kernel and run the notebooks in numeric order:

| Notebooks | Purpose |
| --- | --- |
| 01-04 | Inspect boundary metadata, download the boundaries, validate geometry, and plot the district outlines |
| 05-06 | Inspect the WorldPop raster and check its compatibility with the boundaries |
| 07-09 | Aggregate population by district, validate and save the results, and draw the population map |
| 10 | Inspect IPC coverage, match reporting areas, save the joined data, and build static and interactive maps |

The raw inputs are stored in `data/raw/boundaries/`, `data/raw/worldpop/`, and `data/raw/ipc/`. Boundary metadata and download steps need an internet connection. The later processing steps use the saved inputs.

Notebook 10 reads `data/raw/ipc/ipc_moz_area_wide_historical.csv` for the historical IPC analysis. The adjacent `.provenance.json` records its source URL, retrieval time, and SHA-256 checksum. Keep this snapshot fixed when reproducing the analysis; replacing it with a newer download changes the input.

## Project layout

| Path | Contents |
| --- | --- |
| `app/childreach_app.py` | Streamlit dashboard |
| `src/childreach/` | Shared paths, data validation, map generation, and summary calculations |
| `notebooks/` | Numbered data inspection and processing notebooks |
| `data/raw/` | Source boundaries, population rasters, and IPC inputs |
| `data/processed/` | Saved district tables and spatial data used by the app |
| `figures/` | Generated PNG maps and the interactive HTML map |
| `tests/` | Map and dashboard tests |
| `requirements.txt` | Python dependencies |

