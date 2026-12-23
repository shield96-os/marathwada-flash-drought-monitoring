# Agricultural Flash Drought Monitoring — Marathwada, India (2015–2026)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-API-green)
![GeoPandas](https://img.shields.io/badge/GIS-GeoPandas%20%7C%20rasterio%20%7C%20QGIS-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A district-level remote-sensing workflow adapting the **NASA ARSET** flash drought methodology to all **8 districts of Marathwada, Maharashtra**, on an **April–March crop-year** grid (`2015–2024` baseline + `2026` near-real-time extension through December).

## Contents
1. [Key Terms and Definitions](#1-key-terms-and-definitions)
2. [How We Measure Flash Drought in Marathwada](#2-how-we-measure-flash-drought-in-marathwada)
3. [Why Measure It? Benefits and Impact](#3-why-measure-it-benefits-and-impact)
4. [Our Study: Marathwada Region](#4-our-study-marathwada-region)
5. [Case Study: Beed District](#5-case-study-beed-district)
6. [Limitations](#6-limitations)
7. [Datasets](#7-datasets)
8. [How to Reproduce](#8-how-to-reproduce)
9. [References](#9-references)

---

## 1. Key Terms and Definitions

### 1.1 What is a flash drought?
A flash drought **develops unusually fast**. The land dries out and drought conditions **intensify rapidly (over just a few days to weeks)**, rather than building slowly like a conventional drought. An **agricultural flash drought** is this rapid drying during the crop-growing season.

| Type of drought | What is short? | Typical timescale |
| :--- | :--- | :--- |
| **Meteorological** | Rainfall below normal | Weeks to years |
| **Agricultural** | Soil moisture too low for crops | Weeks to months |
| **Hydrological** | Streamflow, reservoirs, groundwater | Months to years |
| **Socio-economic** | Water supply cannot meet human demand | Follows the above |

**How it differs from a conventional drought**
* A conventional drought builds slowly over months. A flash drought is defined by its **speed of intensification**, not only its final severity.
* Because it is so fast, it can hit during a sensitive crop stage and damage yield even when rain returns later and the season looks "normal" on paper.
* Rainfall totals alone often miss it, so we use indicators that respond directly to **soil water** and **plant function**.

### 1.2 How does a flash drought form?
* Mild drought conditions already exist more often than people realise.
* A flash drought often **starts with a period of extra plant growth, not obvious dryness**. When it gets unusually warm, plants get a growth spurt: they photosynthesise more, so the SIF "glow" actually **rises for a while**.
* But the extra growth **uses up more soil water than usual** to feed it.

### 1.3 What makes plants grow faster and absorb more moisture than usual, and what happens when rain does not come?
* **Warm weather + available water + more sunlight** makes plant biology naturally speed growth up.
* A plant that was just healthy and growing well suddenly **has no water left**, so it becomes stressed, and the flash drought hits.
* If rain does not come to replenish that water, **soil moisture begins to plummet very suddenly**.
* This **rapid soil-water crash is the actual onset of the flash drought**. It can follow the plant growth spurt by a week, or even up to 3 months.

### 1.4 How does a flash drought affect agriculture?
* Because it develops so fast, **farmers have little time** to adjust irrigation, harvest early or protect the crop.
* A field can still look healthy even though stress is coming.
* Once soil moisture drops sharply, the crop **cannot get enough water for normal growth**, leading to **stunted growth, reduced yield or crop failure**.
* A flash drought in soil moisture and vegetation can **escalate into a full agricultural and ecological drought, and eventually have a socio-economic impact**.

### 1.5 What is plant stress?
Plant stress means the plant is under a bad condition and **cannot function normally**. In drought the main stress is **water shortage**. Other causes include extreme heat, disease and lack of nutrients.

How water shortage causes stress:
1. The soil dries out, so the roots **cannot pull up enough water**.
2. To save water, the plant **partly closes the tiny pores (stomata)** on its leaves.
3. With the pores closed, **less CO₂ gets in**, so **photosynthesis slows down**.
4. The plant makes less food and **grows less**.

### 1.6 SIF — Solar-Induced Fluorescence, and where it fits
* When a leaf absorbs sunlight, most of the energy goes into **photosynthesis**. A small fraction is **re-emitted as faint red and far-red light**. That glow is **SIF**.
* Satellites measure SIF by separating this very weak glow from reflected sunlight in narrow dark bands of the solar spectrum (for example, the OCO-2 instrument). **GOSIF** (Li & Xiao, 2019) is a global SIF dataset built from OCO-2 SIF together with MODIS and weather data (0.05°, 8-day, units `W m⁻² µm⁻¹ sr⁻¹`).

**Where SIF data fits: three plant states**

| Plant state | SIF | Greenness (NDVI) | Stress |
| :--- | :--- | :--- | :--- |
| **Healthy plant** | High | High | None |
| **Appears healthy** | **Reduced** | High | **Increased** |
| **Not healthy** | Low | Low | High |

**SIF as an early-warning signal.** This means SIF data can act as an early-warning signal that **trouble is brewing before the soil-moisture crash even happens**. That is much earlier than waiting for the U.S. Drought Monitor or a soil sensor to show dryness. The "appears healthy" row is the case greenness indicators miss.

**Things to remember about SIF**
* SIF depends on how much light the plants are absorbing.
* The satellite does not measure the re-emitted light of a single leaf, and the signal changes with the satellite's viewing angle.
* It is a **proxy** for photosynthesis, not a direct measurement.

### 1.7 Soil moisture (how it is measured from space)
**Soil moisture** is the amount of water held in the soil (m³ of water per m³ of soil).
* **Surface soil moisture (about 0–5 cm)** is sensed by **NASA's SMAP** satellite, which carries an L-band (about 1.4 GHz) microwave radiometer. Wet soil has a different dielectric constant from dry soil, which changes the natural microwave emission that the satellite records.
* **Root-zone soil moisture (about 0–100 cm)** cannot be seen directly. **SMAP Level-4 (L4)** feeds the satellite observations into a land-surface model, giving a 9 km, 3-hourly root-zone estimate. This is the water that crops actually use.
* **Soil Moisture Z-score (`sm_z`)** compares today's value with the usual value for the same time of year: `z = (x − mean) / standard deviation`. Values at or below **−1** mean clearly drier than normal.

### 1.8 SWDI — Soil Water Deficit Index
`SWDI = (θ − θ_FC) / (θ_FC − θ_WP) × 10`

* `θ` = measured root-zone soil moisture
* `θ_FC` = **field capacity** (the most water the soil can hold against gravity)
* `θ_WP` = **wilting point** (the water level below which plants cannot extract water)

How to read it: **0** means the soil is at field capacity, **positive** values mean surplus water, **negative** values mean a deficit, and **−10** means the soil is at the wilting point. In this project we use **−3 as moderate** and **−5 as severe** stress, following the ARSET thresholds.

### 1.9 SIF-RCI — Rapid Change Index
A recursive index (Mohammadi & Wang, 2025) built from the 8-day change in SIF, converted to anomalies. It accumulates consecutive rapid changes and resets when the sign flips. In this project the threshold is `±0.75`. A **strongly negative SIF-RCI** means photosynthesis is falling unusually fast.

### 1.10 NDVI and VCI (greenness indicators)
* **NDVI** (Normalized Difference Vegetation Index) `= (NIR − Red) / (NIR + Red)`. It measures **canopy greenness** from MODIS (250 m, 16-day).
* **VCI** (Vegetation Condition Index) `= 100 × (NDVI − NDVI_min) / (NDVI_max − NDVI_min)`, where min and max come from the same time of year in the 2015–2024 baseline. We use **VCI ≤ 35% as stress** and **≤ 20% as severe**.

### 1.11 CHIRPS rainfall
**CHIRPS** combines satellite infrared data with rain-gauge records to give daily rainfall at about 5.5 km. We sum it into 3-day totals.

---

## 2. How We Measure Flash Drought in Marathwada

### 2.1 Study region and crop calendar
* **Region:** all 8 districts — *Beed, Chhatrapati Sambhajinagar, Dharashiv, Hingoli, Jalna, Latur, Nanded, Parbhani* — clipped to exact administrative boundaries with GeoPandas and masked to cropland.
* **Main Kharif crops:** soybean, cotton, tur (pigeon pea), moong/urad.
* **Crop year:** April 1 – March 31 (for example, `2023` = Apr 2023 – Mar 2024).
  * **Planting:** Jun 15 – Jul 15
  * **Growth and vulnerability window:** Jul 16 – Nov 24 (flash-drought onset evaluated Jul 1 – Oct 31)
  * **Harvest:** Nov 25 – Jan 31
* **Years compared:** drought seasons (**2015, 2018, 2023**) and the latest season (**2026**) against the **normal-monsoon year 2020**.

### 2.2 Workflow
1. **Boundaries and masking:** district polygons checked in QGIS, filtered in GeoPandas, paired with a MODIS cropland mask.
2. **SWDI:** computed from SMAP L4 root-zone moisture and SMAP soil constants (field capacity and wilting point).
3. **Leave-one-year-out anomalies:** soil moisture, NDVI and SIF increments are converted to z-scores against the **other 9 crop years**, matched on the same composite step. This keeps drought years from distorting their own baseline and avoids leap-year misalignment.
4. **SIF-RCI and VCI** computed per district.
5. **Flash-drought detection** with two rules (below), then a **severity tier** per district.

### 2.3 Why we adapted the rules for Marathwada
Marathwada has **black cotton soils (vertisols)**. During the monsoon, SMAP root-zone moisture (about `0.43–0.48 m³/m³`) rises above SMAP's static field-capacity value, so **monsoon SWDI sits at +10 to +19**. A strict threshold such as `SWDI ≤ −5` (designed for US conditions, ARSET Part 2, slides 12 and 28) then misses real crashes that start from a monsoon peak. We therefore track **both**:

* **Strict ARSET rule:** `SWDI ≤ −5` for 12 days.
* **Region-adapted rule (used for onset dates):**
  * `SM Z-score ≤ −1.0` for **at least 12 consecutive days**, **and**
  * the **30-day mean of SWDI dropped by at least 2.0 points** from its previous 45-day peak.

### 2.4 Supporting indicators
* **Rainfall deficit:** August rainfall against the 10-year mean.
* **SIF-RCI:** strongly negative values flag a rapid photosynthesis decline.
* **VCI onset:** two consecutive 16-day steps with `VCI ≤ 35%` before Oct 31. This is our "greenness" alarm and shows how late it fires compared with soil moisture.

---

## 3. Why Measure It? Benefits and Impact

* **Time to act.** A flash drought develops so fast that farmers have little time to adjust irrigation, harvest early or protect the crop. Early detection is what buys that time.
* **Earlier warning than greenness or official declarations.** In 2023 the adapted rule triggered in **late August** in Jalna, Beed and Chhatrapati Sambhajinagar, about **9 weeks before** Maharashtra's October 31, 2023 Kharif drought declaration, while MODIS NDVI and VCI still looked healthy.
* **Catches stress that rainfall totals hide.** A district can receive near-normal rain for the season and still suffer a damaging dry spell at the wrong crop stage.
* **District-level targeting.** Different districts hit different severity tiers in the same year, so relief and advisories can be targeted.
* **Practical uses.** The approach can support crop-insurance trigger studies, protective-irrigation and contingency-crop advisories, drought-relief prioritisation, and groundwater or reservoir planning.
* **Value for further study.**
  * Link the flags to **district crop-yield statistics** to measure real yield loss.
  * Quantify how far **SIF leads soil moisture** with a corrected SIF climatology.
  * Add **temperature, evapotranspiration and vapour-pressure deficit** to separate rain-driven and heat-driven flash droughts.
  * Extend the same workflow to **Vidarbha, North Karnataka** and other rainfed regions.
  * Use the flags as labels for **machine-learning early-warning models**.

---

## 4. Our Study: Marathwada Region

### 4.1 What the Marathwada time series show
*Values below are approximate, read from the regional figures in section 4.5. "Normal" is the 2015–2024 mean for the same date.*

| | **2015–16** | **2018–19** | **2023–24** | **2026 (to early Dec)** |
| :--- | :--- | :--- | :--- | :--- |
| **Rainfall** | Dry spell in July–August, heavy rain in mid-September | Little rain after a heavy mid-August event | Heavy rain in late July, an August break, moderate September rain | Sparse June–July rain, one very heavy event in early August, mostly below normal after |
| **Soil moisture z-score** | From about +0.6 (late June) to about −2.6 by end of July (about 5 weeks). Partial recovery after rain, back below −1 from October | From about +0.5 (mid-Sept) to about −3 by early October (about 3 weeks). Stays about −2 to −3 until March | From about +0.8 (early Aug) to about −1.9 by late September (about 7 weeks). About −1.2 until late November | Already below −1 from mid-June. After a partial recovery (about −0.2, early Aug) falls to about −2.5 by about 20 September. About −2 in early December |
| **SWDI** | Dips to about −2.5 in July (does not cross −3). Recovers to about 12 in mid-September, then falls | Peaks at about 12 in late August, crosses −3 around late October and −5 in late November | Peaks at about 14.5 in late July, falls to about 5 by mid-September, rises to about 10 at the start of October, below normal by November | Stays near −9.5 until early July. Peaks at only about 8, then falls to about −5.7 by early December |
| **GOSIF** | Peak about 0.25 against about 0.36 normal. Below normal from July | Peak about 0.36 (normal level) in late August, then falls below the normal band from October | Slow start in July–August, reaches the normal peak level (about 0.36) only in late September, 3–4 weeks late | Not available |
| **MODIS NDVI / VCI** | Well below normal from July. VCI near 0 from mid-July to mid-September | Near normal until early September. VCI falls from about 59% to 23% (mid-Sept) and 0 from October | Weak in July (VCI about 25–35%). Normal or high in September (NDVI peak about 0.75, VCI up to 100%). Falls from October | About 0.74 (same as 2020) through September, then falls below the normal band from October (about 0.43 by mid-November) |
| **Type of event** | Early, season-long drought. All indicators agree from July | Late-season rapid collapse that never recovered. All indicators agree from September | Flash drought in August–September with partial recovery. Greenness missed it | Flash-drought signature. Greenness normal through September. Outcome pending |

### 4.2 In plain words
* **2015:** the stress was already there in July. Soil moisture crashed within about five weeks, and GOSIF, NDVI and VCI were all far below normal. Rain in mid-September gave only a temporary rise. This is an **established drought**, visible in every indicator.
* **2018:** crops looked close to normal until early September (GOSIF and NDVI at normal levels). Then soil moisture crashed from about +0.5 to about −3 in around three weeks, GOSIF, NDVI and VCI collapsed, and nothing recovered afterwards. A rapid collapse that **turned into a profound drought**.
* **2023:** August rainfall was **66–77% below the 10-year mean in every district**. Soil moisture fell from above normal to about −1.9 over seven weeks. During this window **MODIS looked healthy** (NDVI peaked at about 0.75 in September, VCI rose to 100%), while **GOSIF showed a late and slow canopy build-up**. Rain in September helped: GOSIF reached a normal peak level and SWDI rose again, but **SWDI stayed below normal and soil moisture stayed about −1.2 until late November**. So 2023 was **not a profound drought like 2015 or 2018**, but the dry spell fell in a sensitive crop period and Maharashtra declared Kharif drought on **31 October 2023**. This is the typical flash-drought case: **fast, damaging and easy to miss with greenness indicators**.
* **2026:** soil moisture was already below normal when planting began, recovered after the early-August rain, and then **crashed by about 2 z-score units in roughly 5–6 weeks**. NDVI matched 2020 until the end of September and fell only in October. All 8 districts reached the **Severe Flash Drought** tier (`66–114` days with soil moisture z ≤ −1, pre-harvest SWDI `−4.58` to `−6.16`).
* **Will 2026 recover?** The rainfall plots show almost no rain from December to March in any year, so a recovery would normally need to come before then. By early December 2026 the soil-moisture and SWDI curves were **close to the 2018 curves at the same date** (SWDI about −5 to −6, z-score about −2), not to 2023. If they stay that way, 2026 follows the 2015/2018 path. The data used here end in early December 2026 and this conclusion should be updated as more data arrive.

### 4.3 District severity summary: Kharif 2023 (Jul 1 – Oct 31, incl. GOSIF SIF-RCI)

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

*\*Note: `VCI = 0.0%` means 2023 was the lowest value on record for that composite date within the 2015–2024 baseline. Some VCI onsets (July) reflect the slow start of the crop, not the August–September flash drought.*

### 4.4 District severity summary: Kharif 2026 (Apr–Dec latest, excl. GOSIF)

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

### 4.5 Marathwada regional time series (each year vs. normal year 2020)

Each figure shows the study year (coloured line) against **2020** (green), the 10-year mean (dashed black) and the 20th–80th percentile band (grey), with rainfall bars on top. The shaded calendar marks planting (hatched), the growing window (yellow) and harvest (cross-hatched).

**How to read VCI:** the 2015–2024 min and max include the study year itself, so VCI is exactly **0** when that year is the lowest on record for that date (as in 2015 and 2018) and **100** when it is the highest. VCI in April–May is not meaningful because NDVI barely varies before the monsoon.

#### 2015–16 (severe drought) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/regional/2015_vs_2020/1_precipitation_2015_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/regional/2015_vs_2020/4_sm_zscore_2015_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2015_vs_2020/2_swdi_2015_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
<td><img src="outputs/figures/regional/2015_vs_2020/3_gosif_2015_vs_2020.png" width="100%"><br><sub>GOSIF</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2015_vs_2020/5_ndvi_2015_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
<td><img src="outputs/figures/regional/2015_vs_2020/6_vci_2015_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
</tr>
</table>

#### 2018–19 (severe drought) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/regional/2018_vs_2020/1_precipitation_2018_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/regional/2018_vs_2020/4_sm_zscore_2018_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2018_vs_2020/2_swdi_2018_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
<td><img src="outputs/figures/regional/2018_vs_2020/3_gosif_2018_vs_2020.png" width="100%"><br><sub>GOSIF</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2018_vs_2020/5_ndvi_2018_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
<td><img src="outputs/figures/regional/2018_vs_2020/6_vci_2018_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
</tr>
</table>

#### 2023–24 (flash drought) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/regional/2023_vs_2020/1_precipitation_2023_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/regional/2023_vs_2020/4_sm_zscore_2023_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2023_vs_2020/2_swdi_2023_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
<td><img src="outputs/figures/regional/2023_vs_2020/3_gosif_2023_vs_2020.png" width="100%"><br><sub>GOSIF</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2023_vs_2020/5_ndvi_2023_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
<td><img src="outputs/figures/regional/2023_vs_2020/6_vci_2023_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
</tr>
</table>

#### 2026 (latest, Apr–Dec; no GOSIF) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/regional/2026_vs_2020/1_precipitation_2026_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/regional/2026_vs_2020/4_sm_zscore_2026_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2026_vs_2020/2_swdi_2026_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
<td><img src="outputs/figures/regional/2026_vs_2020/5_ndvi_2026_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/regional/2026_vs_2020/6_vci_2026_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
<td></td>
</tr>
</table>

---

## 5. Case Study: Beed District

Beed shows how the same indicators behave at district scale. Its 2023 and 2026 numbers come from the severity tables above.

| Beed | **2015** | **2018** | **2023** | **2026** |
| :--- | :--- | :--- | :--- | :--- |
| **Pattern** | Established drought | Late-season collapse, no recovery | Flash drought | Flash-drought signature |
| **Aug rain (deficit)** | see figures | see figures | 40.3 mm (-68.9%) | 31.9 mm (-73.6%) |
| **Min SM Z / days ≤ -1** | see figures | see figures | -2.49 / 66 days | -2.44 / 108 days |
| **Min SWDI** | see figures | see figures | -2.60 | -4.91 (39 days ≤ -3) |
| **Adapted FD onset** | see figures | see figures | 2023-08-29 | 2026-09-10 |
| **Min SIF-RCI** | see figures | see figures | -1.18 | no GOSIF |
| **Min VCI (%)** | see figures | see figures | 38.2 (no VCI onset) | 26.0 (no VCI onset) |
| **Nov pre-harvest SWDI** | see figures | see figures | -2.32 | -5.95 |
| **Severity tier** | Drought season | Drought season | Severe Flash Drought | Severe Flash Drought |

**What the Beed figures show**
* **2015 and 2018:** GOSIF peaks far below the 2020 peak (about 0.21 in 2015 and 0.31 in 2018, against about 0.41 in 2020), and NDVI and VCI fall well below the baseline. In both years VCI collapses to near zero for months, so every indicator agrees.
* **2023 and 2026:** the soil-moisture rule flagged both years in late August to mid-September, while the VCI alarm (two consecutive steps ≤ 35% before Oct 31) did not trigger in either year (minimum VCI 38.2% and 26.0%). Pre-harvest SWDI in 2026 (−5.95) is already in the severe range, which is far below the −2.32 of 2023.

#### Beed: 2015–16 (severe drought) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2015_vs_2020/1_precipitation_2015_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2015_vs_2020/4_sm_zscore_2015_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2015_vs_2020/2_swdi_2015_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
<td><img src="outputs/figures/district_comparison/beed/2015_vs_2020/3_gosif_2015_vs_2020.png" width="100%"><br><sub>GOSIF</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2015_vs_2020/5_ndvi_2015_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
<td><img src="outputs/figures/district_comparison/beed/2015_vs_2020/6_vci_2015_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
</tr>
</table>

#### Beed: 2018–19 (severe drought) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2018_vs_2020/1_precipitation_2018_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2018_vs_2020/4_sm_zscore_2018_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2018_vs_2020/2_swdi_2018_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
<td><img src="outputs/figures/district_comparison/beed/2018_vs_2020/3_gosif_2018_vs_2020.png" width="100%"><br><sub>GOSIF</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2018_vs_2020/5_ndvi_2018_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
<td><img src="outputs/figures/district_comparison/beed/2018_vs_2020/6_vci_2018_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
</tr>
</table>

#### Beed: 2023–24 (flash drought) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2023_vs_2020/1_precipitation_2023_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2023_vs_2020/4_sm_zscore_2023_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2023_vs_2020/2_swdi_2023_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
<td><img src="outputs/figures/district_comparison/beed/2023_vs_2020/3_gosif_2023_vs_2020.png" width="100%"><br><sub>GOSIF</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2023_vs_2020/5_ndvi_2023_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
<td><img src="outputs/figures/district_comparison/beed/2023_vs_2020/6_vci_2023_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
</tr>
</table>

#### Beed: 2026 (latest, Apr–Dec; no GOSIF) vs 2020–21
<table>
<tr>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2026_vs_2020/1_precipitation_2026_vs_2020.png" width="100%"><br><sub>Rainfall</sub></td>
<td width="50%"><img src="outputs/figures/district_comparison/beed/2026_vs_2020/2_swdi_2026_vs_2020.png" width="100%"><br><sub>SWDI</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2026_vs_2020/4_sm_zscore_2026_vs_2020.png" width="100%"><br><sub>Soil moisture z-score</sub></td>
<td><img src="outputs/figures/district_comparison/beed/2026_vs_2020/5_ndvi_2026_vs_2020.png" width="100%"><br><sub>MODIS NDVI</sub></td>
</tr>
<tr>
<td><img src="outputs/figures/district_comparison/beed/2026_vs_2020/6_vci_2026_vs_2020.png" width="100%"><br><sub>MODIS VCI</sub></td>
<td></td>
</tr>
</table>

Figures for the other seven districts are in `outputs/figures/district_comparison/<district>/`.

---

## 6. Limitations
* **No 2026 GOSIF:** UNH GOSIF v3 runs only to **December 2025**. Following **NASA ARSET Part 2 (slide 33)**, the 2026 analysis uses **SMAP L4 (root-zone soil moisture, SWDI, z-score) + CHIRPS + MODIS NDVI/VCI** only.
* **SIF lead time not quantified:** the ARSET idea that SIF warns before the soil-moisture crash has not been tested here. In the Marathwada series the soil-moisture rule gave the district onset dates, and SIF-RCI (minimum −0.90 to −2.08 in 2023) confirmed the stress.
* **No yield validation yet:** the study identifies stress from remote-sensing indicators and the official 2023 drought declaration. It has not been compared with district crop-yield statistics.
* **VCI saturates:** VCI uses a baseline that includes the study year, so it is exactly 0 or 100 when that year is a record low or high.
* **Data latency:** CHIRPS lags SMAP L4 by several weeks, so late-2026 gaps in rainfall bars reflect publication delay, not zero rain.
* **Baseline:** anomalies use 2015–2024, a short record that includes the drought years themselves (handled with leave-one-year-out for z-scores).
* **2026 is incomplete:** the season outcome depends on rain and data after early December 2026.
* **Coarse resolution:** SMAP L4 (9 km) and GOSIF (0.05°) cannot resolve individual farms.

---

## 7. Datasets

| Dataset | Source / ID | Spatial / Temporal | Purpose |
| :--- | :--- | :--- | :--- |
| **SMAP L4 Soil Moisture** | `NASA/SMAP/SPL4SMGP/008` (GEE) | ~9 km / 3-day mean | Surface (0–5 cm) and root-zone (0–100 cm) moisture |
| **SMAP Soil Constants** | `SPL4SMLM` v008 (NASA Earthdata) | ~9 km / static | Field capacity and wilting point for SWDI |
| **UNH GOSIF v3** | Global Ecology Group (UNH) | 0.05° / 8-day (2015–2025) | SIF and SIF-RCI |
| **MODIS NDVI / VCI** | `MODIS/061/MOD13Q1` (GEE) | 250 m / 16-day | Cloud-filtered, cropland-masked NDVI and VCI |
| **MODIS Land Cover** | `MODIS/061/MCD12Q1` (GEE) | 500 m / annual | Cropland mask (IGBP classes 12 and 14) |
| **CHIRPS Precipitation** | `UCSB-CHG/CHIRPS/DAILY` (GEE) | ~5.5 km / 3-day sum | Rainfall and monsoon-break tracking |
| **District Boundaries** | DataMeet / GADM v4.1 | Vector polygons | District clipping and choropleth maps |

---

## Environmental Engineering and EIA Relevance
This GeoPandas + xarray + Google Earth Engine pipeline transfers directly to:
* **10 km EIA study-area buffers** and watershed sub-basins around industrial and mining belts,
* **Baseline water-stress screening** and seasonal soil and groundwater sensitivity audits,
* **Greenbelt and post-mining reclamation** vegetation health tracking.

---

## 8. How to Reproduce
Tested on Windows (Python 3.11, Conda):
```bash
git clone https://github.com/shield96-os/marathwada-flash-drought-monitoring.git
cd marathwada-flash-drought-monitoring
conda env create -f environment.yml
conda activate flash_drought
earthengine authenticate
jupyter lab
```
Run the notebooks in order (you need your own GEE project ID and NASA Earthdata login):
1. `notebooks/01_boundaries_and_data_prep.ipynb`
2. `notebooks/02_indicator_and_detection.ipynb`
3. `notebooks/03_district_level_analysis.ipynb`

Notebook outputs are cleared to keep the repository small. All result figures are saved in `outputs/figures/`.

---

## 9. References
* NASA ARSET Training (2026): *Agricultural Flash Drought Detection using SIF and Soil Moisture Data* (Sessions 1 and 2, Parazoo, Ryan and Podest, JPL/Caltech).
* Reichle et al. (2025): *SMAP L4 Global 3-hourly 9 km Surface and Root Zone Soil Moisture (`SPL4SMGP` v8)*, NSIDC DAAC.
* Martínez-Fernández et al. (2015): *A soil water-based index as a suitable agricultural drought indicator*, Journal of Hydrology.
* Mohammadi and Wang (2025): *Impact Matters: Detection and Early Warning of Agriculturally Impactful Flash Droughts*, BAMS.
* Osman et al. (2021): *Flash drought onset over the contiguous United States*, HESS.
* Li and Xiao (2019): *GOSIF: Global OCO-2-based Solar-Induced Chlorophyll Fluorescence*, Remote Sensing.