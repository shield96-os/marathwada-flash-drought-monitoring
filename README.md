# Agricultural Flash Drought Monitoring — Marathwada, India (2015–2026)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-API-green)
![GeoPandas](https://img.shields.io/badge/GIS-GeoPandas%20%7C%20rasterio%20%7C%20QGIS-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A district-level remote-sensing workflow adapting the **NASA ARSET** flash drought methodology to all **8 districts of Marathwada, Maharashtra** on an **April–March crop-year** grid (`2015–2024` full baseline + `2026` near-real-time extension through December).

![Marathwada District Severity Choropleth: 2023 vs 2026](outputs/figures/fig_district_severity_choropleth_2023_vs_2026.png)

---

## Problem Statement
Unlike conventional droughts that build slowly over months, **flash droughts** cause rapid soil-moisture depletion and crop stress within weeks—often during Kharif monsoon breaks in rainfed semi-arid belts like Marathwada. This project combines **root-zone soil moisture (SMAP L4)** with **photosynthetic activity (GOSIF)**, **vegetation condition (MODIS NDVI/VCI)**, and **precipitation (CHIRPS)** to quantify rapid intensification and district-level severity.

---

## Study Region & Crop Calendar
* **Region:** All 8 districts of Marathwada — *Beed, Chhatrapati Sambhajinagar, Dharashiv, Hingoli, Jalna, Latur, Nanded, Parbhani* (clipped to exact administrative polygons via GeoPandas, not a rectangular bounding box).
* **Dominant Kharif Crops:** Soybean, Cotton, Tur (Pigeon Pea), Moong/Urad.
* **Crop-Year Axis:** **April 1 – March 31** (e.g., `2023` = Apr 2023–Mar 2024).
  * **Planting:** Jun 15 – Jul 15
  * **Active Growth & Vulnerability Window:** Jul 16 – Nov 24 (flash-drought onset evaluated Jul 1 – Oct 31)
  * **Harvest:** Late Nov (`Nov 25`) – Jan (`Jan 31`)
* **Comparison Years:** Drought seasons (**2015–16**, **2018–19**, **2023–24**) and latest year (**2026**) vs. Normal monsoon (**2020–21**).

---

## Datasets Used

| Dataset | Source / ID | Spatial / Temporal | Purpose |
| :--- | :--- | :--- | :--- |
| **SMAP L4 Soil Moisture** | `NASA/SMAP/SPL4SMGP/008` (GEE) | ~9 km / 3-day mean | Surface (0–5 cm) & root-zone (0–100 cm) moisture |
| **SMAP Soil Constants** | `SPL4SMLM` v008 (NASA Earthdata) | ~9 km / static | Field capacity (θ_FC) & wilting point (θ_WP) for SWDI |
| **UNH GOSIF v3** | Global Ecology Group (UNH) | 0.05° / 8-day (2015–2025) | Solar-Induced Fluorescence (SIF) & SIF-RCI |
| **MODIS NDVI / VCI** | `MODIS/061/MOD13Q1` (GEE) | 250 m / 16-day | Cloud-filtered, cropland-masked NDVI & VCI |
| **MODIS Land Cover** | `MODIS/061/MCD12Q1` (GEE) | 500 m / annual | Cropland mask (IGBP classes 12 & 14) |
| **CHIRPS Precipitation** | `UCSB-CHG/CHIRPS/DAILY` (GEE) | ~5.5 km / 3-day sum | Rainfall trigger & monsoon-break tracking |
| **District Boundaries** | DataMeet / GADM v4.1 | Vector polygons | Exact 8-district clipping & choropleth maps |

---

## Methodology
1. **Boundary & Masking:** District polygons verified in QGIS (`EPSG:4326`), filtered in GeoPandas, and paired with a MODIS cropland mask.
2. **Soil Water Deficit Index (SWDI):**
   `SWDI = (θ_rootzone - θ_FC) / (θ_FC - θ_WP) × 10`
3. **Leave-One-Year-Out Anomalies:** Z-scores for root-zone soil moisture (`sm_z`), NDVI (`ndvi_z`), and 8-day SIF increments (`dsif_zscore`) are computed against the **other 9 crop years** at matching composite steps (`step`, `ckey`, `seq_idx`) so drought years do not bias their own baseline and leap years do not introduce alignment spikes.
4. **SIF-RCI & VCI:** Recursive Rapid Change Index (`SIF-RCI`) per ARSET / Mohammadi et al. (threshold `±0.75`, sign-flip reset); VCI scaled and clipped to `[0, 100]%`.
5. **Why Region-Adapted Flash Drought Rules Were Needed:**
   During Marathwada's monsoon on black cotton soils (vertisols), SMAP root-zone moisture (`~0.43–0.48 m³/m³`) exceeds SMAP's static θ_FC, pushing monsoon SWDI to `+10` to `+19`. As noted in **ARSET Part 2 (Slides 12 & 28)**, a rigid US threshold (`SWDI ≤ -5`) misses real crashes starting from monsoonal peaks. This project tracks **both** the strict ARSET rule (`SWDI ≤ -5` for 12 days) and a **region-adapted rule**:
   * **`SM Z-Score ≤ -1.0`** for **≥ 12 consecutive days**, **AND**
   * **30-day SWDI moving average dropped ≥ 2.0 points** from its prior 45-day peak.

---

## Key Results

### 1. Spatial Impact — 2023 Monsoon Break & Pre-Harvest (2023 vs. 2026)
![2023 Clipped SWDI Spatial Maps](outputs/figures/fig_swdi_spatial_maps_clipped_2023.png)
![Pre-Harvest SWDI 2023 vs 2026](outputs/figures/fig_preharvest_swdi_choropleth_2023_vs_2026.png)

### 2. District Severity Summary — Kharif 2023 (Jul 1 – Oct 31, incl. GOSIF SIF-RCI)

| District | Aug Rain (mm) | Aug Deficit (%) | Max 9d SWDI Drop | Min SWDI | Days SWDI ≤ -3 | Min SM Z | Days SM Z ≤ -1 | FD Onset (Adapted) | Min SIF-RCI | Min VCI (%) | VCI Onset | Nov Pre-Harvest SWDI | Severity Tier |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :---: | ---: | :--- |
| **Jalna** | 51.2 | -70.4 | -4.04 | -2.43 | 0 | **-2.86** | **72** | 2023-08-26 | **-2.08** | 45.9 | — | -2.52 | Severe Flash Drought |
| **Beed** | 40.3 | -68.9 | -3.59 | -2.60 | 0 | -2.49 | 66 | 2023-08-29 | -1.18 | 38.2 | — | -2.32 | Severe Flash Drought |
| **Parbhani** | 55.6 | -69.4 | -4.22 | **-4.75** | 3 | -2.47 | 57 | 2023-09-07 | -1.56 | 29.1 | — | **-2.86** | Severe Flash Drought |
| **Chhatrapati Sambhajinagar** | 35.8 | **-76.7** | -3.89 | -1.88 | 0 | -2.28 | 51 | 2023-08-29 | -0.90 | 0.0* | 2023-08-13 | -1.79 | Severe Flash Drought |
| **Hingoli** | 71.5 | -67.5 | -4.42 | -4.63 | 3 | -2.07 | 12 | — | -1.05 | 0.0* | 2023-07-28 | -2.08 | Moderate Flash Drought |
| **Dharashiv** | 30.0 | -75.1 | -3.94 | -0.63 | 0 | -1.84 | 51 | 2023-09-22 | -1.66 | 34.9 | — | -1.73 | Severe Flash Drought |
| **Latur** | 43.8 | -74.2 | **-5.67** | 1.52 | 0 | -1.52 | 39 | 2023-09-22 | -1.71 | 25.0 | 2023-07-12 | -0.85 | Moderate Flash Drought |
| **Nanded** | 81.0 | -66.2 | -5.09 | -3.58 | 3 | -1.47 | 3 | — | -1.17 | 0.0* | 2023-07-28 | -0.91 | Moderate Flash Drought |

*\*Note: `VCI = 0.0%` reflects a composite date where 2023 was the historical minimum within the 2015–2024 baseline.*

### 3. District Severity Summary — Kharif 2026 (Apr–Dec Latest, excl. GOSIF)

| District | Aug Rain (mm) | Aug Deficit (%) | Max 9d SWDI Drop | Min SWDI | Days SWDI ≤ -3 | Min SM Z | Days SM Z ≤ -1 | FD Onset (Adapted) | Min VCI (%) | VCI Onset | Nov Pre-Harvest SWDI | Severity Tier |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: | :---: | ---: | :--- |
| **Latur** | 73.8 | -53.0 | -2.13 | -4.05 | 27 | **-2.87** | 111 | 2026-09-16 | **6.8** | — | -5.24 | Severe Flash Drought |
| **Dharashiv** | 52.6 | -52.9 | -1.64 | **-5.15** | **39** | -2.76 | **114** | 2026-09-13 | 20.1 | — | **-6.16** | Severe Flash Drought |
| **Jalna** | 28.9 | -82.0 | -2.77 | -3.72 | 12 | -2.47 | 90 | 2026-09-04 | 23.3 | — | -5.24 | Severe Flash Drought |
| **Beed** | 31.9 | -73.6 | -1.94 | -4.91 | **39** | -2.44 | 108 | 2026-09-10 | 26.0 | — | -5.95 | Severe Flash Drought |
| **Chhatrapati Sambhajinagar** | 21.9 | **-84.6** | -2.31 | -3.24 | 6 | -2.37 | 66 | 2026-09-07 | 28.8 | — | -4.68 | Severe Flash Drought |
| **Parbhani** | 41.8 | -75.2 | **-2.83** | -4.18 | 15 | -2.30 | 93 | 2026-09-07 | 10.0 | — | -5.48 | Severe Flash Drought |
| **Hingoli** | 43.2 | -78.9 | -2.80 | -3.51 | 9 | -2.15 | 72 | 2026-09-16 | 32.8 | — | -4.86 | Severe Flash Drought |
| **Nanded** | 69.8 | -68.8 | -2.77 | -3.14 | 3 | -2.02 | 81 | 2026-09-10 | 19.3 | — | -4.58 | Severe Flash Drought |

### 4. Key Scientific Findings
* **2023 Monsoon Break:** Every district experienced **-66.2% to -76.7%** August rainfall deficits; **5 of 8 districts** crossed **Severe Flash Drought** thresholds and **3 of 8** hit **Moderate Flash Drought**. **Jalna** (`Min SM Z = -2.86`, `72` days `≤ -1.0`, `Min SIF-RCI = -2.08`), **Beed** (`-2.49`, `66` days), and **Parbhani** (`-2.47`, `57` days) suffered the deepest soil-moisture stress.
* **Early Warning Advantage Over VCI & Official Relief:** In **2023**, `SIF-RCI` fell strongly negative across **all 8 districts** (`-0.90` to `-2.08`), flagging physiological stress even in Jalna (`Min VCI = 45.9%`) and Beed (`38.2%`). Adapted flash-drought onset triggered on **Aug 26–29, 2023** in Jalna, Beed, and Chhatrapati Sambhajinagar — **~9 weeks before** Maharashtra's October 31, 2023 Kharif drought declaration.
* **2026 Late-Season Desiccation:** All **8 districts** reached **Severe Flash Drought** with **`66–114` days** at `SM Z ≤ -1.0` and pre-harvest (Nov 1–24) SWDI dropping to **`-4.58` to `-6.16`** (deepest in **Dharashiv `-6.16`**, **Beed `-5.95`**, and **Parbhani `-5.48`**). Because the sharpest VCI collapse occurred late in the season (Oct–Nov), `VCI_Onset` did not trigger two consecutive 16-day steps `≤ 35%` before Oct 31 even as `Min VCI` plunged to `6.8%` (Latur) and `10.0%` (Parbhani).

### 5. Regional & Spotlight District Time Series
![Marathwada SWDI 2023 vs 2020](outputs/figures/district_comparison/marathwada/2023_vs_2020/2_swdi_2023_vs_2020.png)
![Beed VCI 2018 vs 2020](outputs/figures/district_comparison/beed/2018_vs_2020/6_vci_2018_vs_2020.png)
![Beed SWDI 2026 vs 2020](outputs/figures/district_comparison/beed/2026_vs_2020/2_swdi_2026_vs_2020.png)

---

## 2026 Operational Extension & Limitations
* **No 2026 GOSIF:** UNH GOSIF v3 currently runs through **December 2025**. Following **NASA ARSET Part 2 (Slide 33)**, the **2026** analysis excludes GOSIF and monitors **SMAP L4 (RZSM, SWDI, SM Z-Score) + CHIRPS + MODIS NDVI/VCI** through the latest available dates in Dec 2026.
* **Data Latency:** CHIRPS precipitation lags behind SMAP L4 by several weeks, so late-2026 bar gaps reflect publication latency rather than zero rainfall.

---

## Environmental Engineering & EIA Relevance
This GeoPandas + xarray + GEE pipeline transfers directly from agricultural districts to:
* **10 km EIA study-area buffers** and watershed sub-basins around industrial and mining belts,
* **Baseline water-stress screening** and seasonal groundwater/soil sensitivity audits,
* **Greenbelt & post-mining reclamation vegetation health tracking**.

---

## How to Reproduce
Tested on Windows (Python 3.11, Conda):
```bash
git clone https://github.com/shield96-os/marathwada-flash-drought-monitoring.git
cd marathwada-flash-drought-monitoring
conda env create -f environment.yml
conda activate flash_drought
earthengine authenticate
jupyter lab
```
Run `notebooks/01_boundaries_and_data_prep.ipynb` (using your own GEE project ID & NASA Earthdata login), then `notebooks/02_indicator_and_detection.ipynb`.

---

## References
* NASA ARSET Training (2026): *Agricultural Flash Drought Detection using SIF and Soil Moisture Data* (Sessions 1 & 2, Parazoo, Ryan & Podest, JPL/Caltech).
* Reichle et al. (2025): *SMAP L4 Global 3-hourly 9 km Surface and Root Zone Soil Moisture (`SPL4SMGP` v8)*, NSIDC DAAC.
* Martínez-Fernández et al. (2015): *A soil water-based index as a suitable agricultural drought indicator*, Journal of Hydrology.
* Mohammadi & Wang (2025): *Impact Matters: Detection and Early Warning of Agriculturally Impactful Flash Droughts*, BAMS.
* Osman et al. (2021): *Flash drought onset over the contiguous United States*, HESS.
* Li & Xiao (2019): *GOSIF: Global OCO-2-based Solar-Induced Chlorophyll Fluorescence*, Remote Sensing.
