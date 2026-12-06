# Wave Prediction & Offshore Energy Suite — Live Demo

Interactive global coastal wave forecasting, storm-surge monitoring, and preliminary coastal resource screening across 10 global ocean basins (North America, NW Europe, North Atlantic, Australia, Pacific Islands, New Zealand, South America, South Africa & Indian Ocean, Japan & NW Pacific, and India/Sri Lanka).

> **Engineering Scope & Validation Priority:** Core validation prioritizes physical accuracy of **significant wave height ($H_s$)**, **wave frequency & period ($f_e / T_e$)**, **finite-depth wave speed ($c_p, c_g$)**, and **wave energy flux ($P$)** (`165,758` held-out 2024–2025 real spectral pairs: `Hs 0.196 m`, `Te 0.414 s`, `cg 9.2% NRMSE`, `P_fd 7.51 kW/m`). Downstream ship transit routing, 6-DOF/MWS logs, and WEC design/LCOE modules are **experimental / conceptual screening only — not certified for navigation, structural WEC engineering, or bankable FID decisions**.

**Live Interactive Demo:** https://yman95.github.io/wave-energy-suite-demo/

---

## Problem Solved, Physics-AI Architecture & Advantage Over Existing Models

* **What Problem It Solves:** Coarse `25–50 km` global wave models (`GFS-Wave`, `ERA5`, `WAM025`) miss nearshore shoaling and coastal shelter (`25–45%` energy errors), `99%` of coastlines lack physical wave buoys, and classic Rayleigh extremes over-predict peak waves by `+0.57 m`. We benchmark the core physics (wave height, frequency, finite-depth wave speed, and wave energy flux) first against real spectral buoy records.
* **Breakthrough Data & Coordinate-Free Physics-AI:** Trained with zero synthetic waves across **`1974–2026`** official government buoys (`11.1M+` intl hours + `2.89M` spectral $T_e$ rows), **`41` years of 18-mission IMOS satellite altimetry (`5.50M` pts)**, `264k+` GEBCO depths, and 36-azimuth ray-cast coastal shelter — executing in **`~12.3 ms/station`** in pure NumPy with 100% public-domain `--source noaa` support.
* **Verified Improvement Over Existing Models & Workflows:**
  * **Live Operational NWP (`5,537` real-time pairs):** Cuts live `Hs` RMSE by **`-26.5%`** (`0.457 m → 0.336 m`) and fixes interval under-coverage (`73.5% → 81.4%` Cov80).
  * **Held-Out Regional Coastal Waves (`2025–2026`, `DM p <= 0.0094`):** Cuts `Hs` RMSE by **`-48.3%`** in NW Europe (`0.453 → 0.234 m`, `-42.2%` Virtual Buoy), **`-48.0%`** in Pacific Islands, and **`-40.8%`** in Australia; cuts probabilistic CRPS **`-43.9%`** (`-53.3%` vs bias-corrected) and spectral $T_e$ error **`-29.1%`**.
  * **Rogue/Max Wave $H_{\max}$ (`502,462` buoy pairs):** Forristall + Miche breaking cuts RMSE **`-35.0%`** (`0.789 → 0.513 m`) and high bias **`-66.4%`** (`+0.566 → +0.190 m`) vs. classic Rayleigh.
  * **Storm Surge (`219k` global port pairs):** Cuts RMSE **`-28.5%`** vs. Inverse-Barometer physics (`0.141 → 0.101 m`, `90.3%` flood hit rate) and **`-41.1%`** vs. persistence at +72h in North America.
  * **Coastal Energy Site Screening (`15,763` sites):** Cuts US AEP MAPE **`-46.6%` vs. ERA5** (`11.2% → 6.0%`), global 9-basin energy error **`-53.4%` vs. WAM025** (`26.2% → 12.2%`), and short-record 50-year $H_{s,50}$ error **`-43.8%`** (`14.8% → 8.3%`).

---

## Included Applications

### 1. 72-Hour & 10-Day (`240h`) Wave, Surge & Vessel RAO Forecast (`ocean-wave-demo/`)
* **Global Coastal Coverage (`Wave Energy` Default View):** Probabilistic `1–72 h` (`1h`) + Day 4–10 (`240h`, `6h`) forecasts (`P10 / P50 / P90`), calibrated swell vs. wind-sea partitions & cross-sea alerts, Forristall $H_{\max}$ & wave steepness, surface ocean currents & wave–current steepening, coastal Stockdon $R_{2\%}$ wave runup (selectable foreshore slope $\beta_f$), and **Global Storm Surge v2** across **10 ocean basins** (**229 live buoys** incl. **Taiwan CWA South China Sea/Luzon** & **WMO PIRATA/RAMA Brazil, West Africa & Indian Ocean** moorings and **44 global tide gauges**), plus **53 AI-simulated Virtual Buoy hotspots** (clearly labeled as simulated, zero physical buoy in water) and on-demand offshore clicking anywhere worldwide (upgrading to server-side 10-basin Quantile HGB inference via the **API** modal).
* **Marine Spatial, Political & Indigenous Layers (`⚖ Layers`) & Experimental Ops Screening (Beta):** Overlay US NOAA ENC + IMO TSS shipping corridors, coastal First Nations/Tribal FPIC territories, global WDPA/NOAA/CPCAD MPAs, global submarine cables, and MarineCadastre AIS on the Forecast Map; optional **Experimental Screening Only (Not Certified)** tools evaluate approximate vessel motion envelopes, **Port-to-Site transit previews (`⛴ Route & Cost (Beta)`)**, **`05:00` Briefs**, and local SHA-256 forecast snapshots.

### 2. Global WEC Site Screening Atlas (`site-selection/site_atlas.html` — Conceptual Screening Only)
* **Live Forecast Auto-Sync, Ocean-Masked Wave Heatmap & Conceptual Screening:** Interactive atlas spanning **15,763 mapped coastal sites** across **15 regions (North America + 9 global basins)**, auto-synced with Forecast v2 (`window.LIVE_WAVE_SNAP`), with fast ocean-masked wave heatmap, geodesic Distance Ruler, and multi-decade (`1974–2026`) anchored $H_{s,50}$ extremes (`94`-buoy LOSO `|J err|`: `0.262 → 0.122`, `-53.4%`).
* **Preliminary Screening Dossier (Non-Bankable):** Quantifies Wait-on-Weather persistence, seabed screening proxies, **RM3 / RM5 / RM6 / PB10** + custom CSV conceptual curves, preliminary 50/100-yr `IFORM` contours, and `Hs × Te` scatter matrices (**uncertified screening estimates only — not bankable FID or certified structural design**).
* **Marine Spatial Planning Overlays:** Esri Ocean/Satellite basemaps alongside **NOAA + TeleGeography Global Submarine Cables (`2,391` segments offline)**, **NOAA + Canada CPCAD + UNEP-WCMC WDPA Global Marine Protected Areas (`4,535` MPAs)**, vessel traffic layers, and CSV / GeoJSON exports.

---

## Decision-Support Notice

This demo is provided for coastal planning, engineering analysis, and decision-support exploration only. Forecasts, surge estimates, and hazard summaries do **not** replace official marine forecasts, advisories, or warnings issued by national meteorological and hydrographic authorities including **NOAA / NWS / NTWC / PTWC** (United States), **ECCC / DFO** (Canada), **UK Met Office / Met Éireann / Météo-France / AEMET / IPMA** (Europe), **BOM** (Australia), **MetService** (New Zealand), **INCOIS** (India), and **SHOA** (Chile). Mariners and coastal operators should always verify official bulletins prior to operational decisions.
