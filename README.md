# Wave Prediction & Offshore Energy Suite — Live Demo

Interactive global coastal wave forecasting, storm-surge monitoring, and wave energy converter (WEC) site screening platform covering 10 global ocean basins (North America, NW Europe, North Atlantic, Australia, Pacific Islands, New Zealand, South America, South Africa & Indian Ocean, Japan & NW Pacific, and India/Sri Lanka).

**Live Interactive Demo:** https://yman95.github.io/wave-energy-suite-demo/

---

## Included Applications

### 1. 72-Hour & 10-Day (`240h`) Wave, Surge & Vessel RAO Forecast (`ocean-wave-demo/`)
* **Global Coastal Coverage (`Wave Energy` Default View):** Probabilistic `1–72 h` (`1h`) + Day 4–10 (`240h`, `6h`) forecasts (`P10 / P50 / P90`), calibrated swell vs. wind-sea partitions & cross-sea alerts, Forristall $H_{\max}$ & wave steepness, surface ocean currents & wave–current steepening, coastal Stockdon $R_{2\%}$ wave runup (selectable foreshore slope $\beta_f$), and **Global Storm Surge v2** across **10 ocean basins** (**229 live buoys** incl. **Taiwan CWA South China Sea/Luzon** & **WMO PIRATA/RAMA Brazil, West Africa & Indian Ocean** moorings and **44 global tide gauges**), plus **53 AI-simulated Virtual Buoy hotspots** (clearly labeled as simulated, zero physical buoy in water) and on-demand offshore clicking anywhere worldwide (upgrading to server-side 10-basin Quantile HGB inference via the **API** modal).
* **Marine Spatial, Political & Indigenous Layers (`⚖ Layers`) + Fleet Watchlist:** Overlay US NOAA ENC + IMO TSS shipping corridors, coastal First Nations/Tribal FPIC consultation lands, global WDPA/NOAA/CPCAD MPAs, global submarine cables, and MarineCadastre AIS directly on the Forecast Map; evaluate 5 offshore vessel RAO curves (`24m CTV`, `SOV W2W`, `Heavy-Lift Crane`, `Cable-Lay`, `Work-Class ROV`) or custom vessel RAO CSVs inside **★ Watchlist**, calibrate private buoys via CSV, inspect empirical 22-buoy $H_{\max}$ + 10-basin validation in **Skill**, and export CSV / GeoJSON / EOC briefs.

### 2. Global WEC Site Selection Atlas (`site-selection/site_atlas.html`)
* **Multi-Region Resource Screening:** Interactive atlas spanning **15,763 mapped coastal sites** across **15 regions (North America + 9 global basins)** using bias-corrected US 200 m hindcasts, AI Downscaling v2 (CA/AK), and **9-Basin AI Coastal Downscaling v2 + multi-decade (`1974–2026`) anchored $H_{s,50}$ extremes** (`94`-buoy LOSO `|J err|`: `0.262 → 0.123`).
* **Wait-on-Weather Persistence, Seabed Screening & Bankable IEC/DNV Dossier:** Quantifies contiguous `>= 12h` (Summer vs. Winter) and `>= 24h` workable weather windows, morphodynamic seabed/anchor classes, **RM3 / RM5 / RM6 / PB10** + custom CSV WEC economics, and opens a one-click **Bankable Site Dossier (IEC TS 62600-101 / DNV-RP-C205)** featuring 50-yr & 100-yr `IFORM` `(Tp, Hs)` contours, `Hs × Te` scatter matrix, directional wave rose, `P50/P75/P90` AEP waterfall, and PDF/JSON exports.
* **Marine Spatial Planning Overlays:** Esri Ocean/Satellite basemaps alongside **NOAA + TeleGeography Global Submarine Cables (`2,391` segments offline)**, **NOAA + Canada CPCAD + UNEP-WCMC WDPA Global Marine Protected Areas (`4,535` MPAs)**, vessel traffic layers, and CSV / GeoJSON exports.

---

## Decision-Support Notice

This demo is provided for coastal planning, engineering analysis, and decision-support exploration only. Forecasts, surge estimates, and hazard summaries do **not** replace official marine forecasts, advisories, or warnings issued by national meteorological and hydrographic authorities including **NOAA / NWS / NTWC / PTWC** (United States), **ECCC / DFO** (Canada), **UK Met Office / Met Éireann / Météo-France / AEMET / IPMA** (Europe), **BOM** (Australia), **MetService** (New Zealand), **INCOIS** (India), and **SHOA** (Chile). Mariners and coastal operators should always verify official bulletins prior to operational decisions.
