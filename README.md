# Hydropower Reservoir Adaptation under Climate and Land Use Changes

This repository contains the code developed and used for a study on hydropower reservoir adaptation under climate and land use change scenarios in a Koshi-basin catchment (Nepal). The workflow combines hydro-meteorological data preparation, CMIP6 GCM selection and bias correction, future climate scenario analysis, SWAT hydrological modelling with SWAT-CUP calibration, and downstream discharge/energy analysis.

**About this repository.** The notebooks are provided as-run, in the state they were used during the project — they are a record of the methodology, not a packaged, one-click pipeline. They were developed across different local machines/environments over time, read/write local file paths and Access `.mdb` databases that aren't included here, and depend on external tools (SWAT, SWAT-CUP, CMhyd, ArcGIS/QGIS) and a large volume of raw/intermediate data that isn't distributed in this repo. If you want to understand *what* each step does and *how*, read on — reproducing the full pipeline end-to-end would require rebuilding that environment and data yourself.

## Pipeline overview

| # | Stage |
|---|-------|
| 1 | [Hydro-Meteorological Data Preprocessing](#1-hydro-meteorological-data-preprocessing) |
| 2 | [GCM Data Extraction and Selection](#2-gcm-data-extraction-and-selection) |
| 3 | [Bias Correction](#3-bias-correction) |
| 4 | [Future Climate](#4-future-climate) |
| 5 | [SWAT Modelling](#5-swat-modelling) |
| 6 | [SWAT-CUP Calibration and Validation](#6-swat-cup-calibration-and-validation) |
| 7 | [Future Discharge and Comparison Plots](#7-future-discharge-and-comparison-plots) |
| 8 | [Future Energy](#8-future-energy) |

---

### 1. Hydro-Meteorological Data Preprocessing

- **1. pcp_stations_selection.ipynb** — Checks which of 121 watershed-clipped meteorological stations have available daily rainfall records on disk, flags availability, and filters down to 67 stations with data, producing a cleaned station list (ID, name, coordinates, elevation).
- **2.missing_count.ipynb** — Combines the 67 stations' 1980–2014 daily rainfall series into one long-format table, counts missing values (coded as -99) per station, computes % missing, and filters to stations with under 10% missing (55 of 67) as candidates for gap-filling.
- **3. filtering_pcp_stations.ipynb** — Further screens the sub-10%-missing precipitation stations by computing the longest and second/third-longest runs of consecutive missing days per station, then drops stations with excessive missingness/data gaps, narrowing the set to ~44 stations for SPSS-based infilling.
- **4.consistency_check_filled_pcp.ipynb** — Post-processes rainfall data that was infilled externally in SPSS: clips spurious negative values to zero, aggregates daily data to monthly/annual totals, then builds a double-mass curve (cumulative station rainfall vs. cumulative network-average rainfall) per station to visually check long-term homogeneity/consistency of each record.
- **5.pcp_data_TPE.ipynb** — Extracts gridded daily precipitation from Third Pole Environment (TPE) netCDF files for grid cells nearest to each DHM station, aggregates to monthly totals, and evaluates the TPE gridded product against observed station data using R², PBIAS, and Nash-Sutcliffe Efficiency (NSE).
- **6.temperature_stations.ipynb** — Identifies temperature stations with available Tmax/Tmin data, filters by data-period overlap and missing-data percentage (<10%), fills gaps using a day-of-year climatological mean, and combines all stations into merged Tmax/Tmin datasets.
- **7.hydrological_stations.ipynb** — Extracts daily discharge records for 7 DHM gauging stations on Koshi tributaries, quantifies missing data, fills gaps using day-of-year climatological means, and reformats the filled series into SWAT-CUP-compatible per-station input files.

### 2. GCM Data Extraction and Selection

- **10.GCM_index.ipynb** — Consolidates precipitation, TPE-grid, and temperature station coordinates, reads a sample GCM's native grid-point index, filters GCM grid cells to the basin bounding box, and assigns each station to its nearest GCM grid cell.
- **11.gcm_extraction.ipynb** — Loops over 13 CMIP6 GCMs' raw historical output files and, using the station-to-GCM index from notebook 10, extracts the matching grid-cell Tmax, Tmin, and precipitation time series for each station.
- **12.gcm_selection_by_metrics.ipynb** — Evaluates each GCM's historical simulated Tmax/Tmin/precipitation against observed station data using R², PBIAS, and NSE (via `hydroeval`), converts each metric into a 1–5 performance rating, averages ratings per GCM to select the top 5 GCMs per variable, then extracts those GCMs' future SSP245/SSP585 projections for bias correction.

### 3. Bias Correction

- **bias_correction_performance.ipynb** — Evaluates bias correction quality across precipitation, Tmax, and Tmin for all selected GCMs, computing monthly R², PBIAS, and NSE before/after correction and converting them into a 5-point rating scale.
- **cmhyd_pcp.ipynb** — Prepares precipitation data into CMhyd-compatible per-station files, ingests the outputs of the external CMhyd tool's Linear Scaling bias correction, and recombines/evaluates the corrected output.
- **pcp_bias_corr.ipynb** — Applies quantile mapping (`qmap::fitQmapRQUANT`, robust empirical quantile method) per calendar month to bias-correct daily precipitation for each GCM against station observations, then applies the fitted transform to SSP245/SSP585 projections.
- **pcp_bias_corr_bernoulli.ipynb** — Implements a two-part Bernoulli–Weibull precipitation correction that separately corrects wet-day occurrence probability and wet-day intensity (Weibull quantile mapping), rescaling modeled precipitation accordingly.
- **tmax_bias_corr.ipynb** — Bias-corrects daily maximum temperature using `qmap::fitQmapPTF` with a linear parametric transformation, fitted per calendar month per station.
- **tmin_bias_corr.ipynb** — Same linear parametric quantile-mapping approach applied to daily minimum temperature.

### 4. Future Climate

- **annual_climate_trend.ipynb** — Computes annual precipitation and temperature changes at each station between the observed baseline and three future horizons (Near/Mid/Far Future) under SSP245 and SSP585, and plots precipitation change vs. station longitude.
- **climate_change_data.ipynb** — Prepares future climate change datasets from the ensemble-mean GCM output, assigns near/mid/far-future periods, and computes annual, seasonal, and monthly changes against the 1980–2014 observed baseline.
- **future_climate_trend.ipynb** — Builds a multi-GCM ensemble mean for precipitation, Tmax, and Tmin under SSP245/SSP585, then produces per-station time-series plots (1980–2100) with observed history, individual GCM trajectories, ensemble mean, and confidence bands.
- **seasonal_trend.ipynb** — Analyzes seasonal (winter/pre-monsoon/monsoon/post-monsoon) percentage changes in precipitation for each station across future periods/scenarios.

### 5. SWAT Modelling

- **elevation_bands.ipynb** — Parses SWAT's `model.in` calibration file to extract elevation band and area-fraction values per subbasin, used for the model's orographic precipitation/temperature lapse and snow processes.
- **subbasin_categorization.ipynb** — Assigns each subbasin to one of seven gauge/reservoir groups and writes a grouped shapefile used for spatial aggregation and mapping.
- **swat_climate_data.ipynb** — Formats bias-corrected future precipitation and temperature ensemble-mean data into per-station SWAT ASCII input format for near/mid/far future periods.
- **extract_pcp.ipynb** — Computes area-weighted basin-average daily precipitation for each gauge/reservoir catchment from SWAT output tables.
- **extract_output.ipynb** — Connects to the SWAT `SWATOutput.mdb` Access database and extracts historical and future-scenario daily discharge and precipitation time series per gauge/reservoir.
- **calibration_validation.ipynb** — Compares observed vs. SWAT-simulated discharge at each gauge/reservoir, computing R², PBIAS, and NSE for calibration/validation periods.
- **monthly_discharge_mean.ipynb** — Aggregates daily historical and future-scenario simulated discharge into long-term monthly mean hydrographs per reservoir/station.
- **write_back_to_mdb.ipynb** — Applies calibrated parameter values from SWAT-CUP back into subbasin- and HRU-level SWAT database tables.
- **graphical_visualization.ipynb** — Produces the study's figures: observed-vs-simulated hydrographs, mean monthly hydrographs, and flow duration curves per station.

### 6. SWAT-CUP Calibration and Validation

- **inputs.ipynb** — Prepares observed streamflow into the SWAT-CUP input files (`observed_rch.txt`, `observed.txt`, `var_file_rch.txt`) needed to run SUFI-2 calibration.
- **unique_subbasins.ipynb** — Defines and de-overlaps subbasin membership per gauged outlet/reservoir so each subbasin belongs to exactly one calibration zone.
- **manualparallelprocessing.ipynb** — Duplicates the SUFI-2 project directory to run several calibration batches in parallel, then merges the resulting outputs.
- **best_simulation.ipynb** — Parses SWAT-CUP's best SUFI-2 iteration output, computes R²/PBIAS/NSE per gauge, and generates observed-vs-simulated plots and flow duration curves.
- **writing_back_to_SWAT.ipynb** — Takes the final calibrated parameters and writes them back into SWAT's subbasin- and HRU-level parameter tables for the calibrated model run.

### 7. Future Discharge and Comparison Plots

- **future_flows.ipynb** — Reads per-site monthly-mean discharge (DKSHEP, SKHD, S_I/II/III intake sites) with Historical and Near/Mid/Far-future columns under SSP245 and SSP585, computes percent change relative to Historical, and plots grouped bar charts of monthly relative discharge change per site with seasonal shading; also assembles all sites into combined percent-change heatmaps.
- **heat_map.ipynb** — Loads seasonal/monthly discharge tables for five reservoir sites (Historical/Near/Mid/Far), computes percent change from Historical, and builds composite seaborn heatmaps grouped by season/month, site, and scenario, saving per-scenario and combined SSP245+SSP585 comparison figures.

### 8. Future Energy

- **bi_monthly.ipynb** — Reads a daily reservoir outflow time series, cleans it, and aggregates it into bi-monthly (1st-half/2nd-half of each month) mean flows across the projection period for operational/turbine-scheduling comparison.
- **energy_summary.ipynb** — Reads a daily hydropower output time series (kW), converts it to daily/monthly energy (MWh), and computes long-term average monthly, seasonal, and annual energy generation.
- **future_energy_heatmap.ipynb** — Reads annual/seasonal energy generation per reservoir site under Historical and Near/Mid/Far-future SSP245/SSP585 scenarios, computes percent change from Historical, and produces an annotated heatmap visualizing projected changes in hydropower energy output.

---

## Notes on code organization

This was one of my first multi-stage coding projects, and it shows: the same logic is copy-pasted with small variations across many notebooks rather than shared. The clearest candidates for pulling into reusable `.py` modules (e.g. a `common/` package imported by each notebook) are:

- **Goodness-of-fit evaluation** — R², PBIAS, and NSE (via `hydroeval`) plus the 5-point performance rating scale, reimplemented separately in `pcp_data_TPE.ipynb`, `gcm_selection_by_metrics.ipynb`, `bias_correction_performance.ipynb`, `cmhyd_pcp.ipynb`, `calibration_validation.ipynb`, and `best_simulation.ipynb`.
- **Plotting helpers** — hydrograph, flow-duration-curve, and percent-change heatmap plotting code repeated across `graphical_visualization.ipynb`, `best_simulation.ipynb`, `heat_map.ipynb`, and `future_energy_heatmap.ipynb`.
- **Station/period file I/O** — per-station CSV reading, missing-value handling, and SSP245/SSP585 × Near/Mid/Far-future period bucketing logic repeated throughout stages 1–4 and 7–8.

None of this has been refactored yet — the notebooks are left as originally run (see disclaimer above). It's noted here as the natural next step if this codebase is picked back up.

---

## License

MIT — see [LICENSE](LICENSE).
