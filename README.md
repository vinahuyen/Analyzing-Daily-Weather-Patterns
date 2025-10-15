# Analyzing Daily Weather Patterns

A compact data‑mining project that turns raw daily weather data into clear **seasonal patterns**, **event counts** (heatwaves, cold snaps), and **spell metrics** (wet/dry, snow). Data come from **Meteostat** (derived from NOAA/NCEI). The analyses focus on one city (Central Park, NYC).

> This README summarizes the final report and the reproducible notebook in this workspace.

---

## Quick start

```bash
# 1) (Optional) create a virtual env
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2) Install dependencies
pip install pandas numpy matplotlib meteostat jupyter ipykernel

# 3) Run the notebook
jupyter notebook
# open: Week3_Checkpoint_Weather.ipynb
# Run All to regenerate figures and the summary CSV
```

**Input data**

- Source: Meteostat Daily dataset (Python library / CSV export).
- Station/Location: Central Park, NYC.
- Fields used: `time, tavg, tmin, tmax, prcp, snow, wspd, pres, tsun` (metric units).

---

## Project structure (suggested)

```
.
├── Analyzing Daily Weather Patterns.ipynb            
├── Analyzing Daily Weather Patterns Report at NewYork Central Park.pdf
├── Analyzing Daily Weather Patterns_Presentation at NewYork Central Park.pdf                          
├── daily_weather_meteostat.csv  
└── README.md
```

> In this workspace, the report PDF is available here:  
> Analyzing Daily Weather Patterns Report at NewYork Central Park.pdf

---

## Method (what the notebook does)

- **Load & clean:** parse dates, sort, add `year`, `month`, `day-of-year`.
- **Descriptive charts:** monthly temperatures and annual precipitation.
- **Anomalies:** de‑seasonalized temperature anomalies (31‑day rolling mean).
- **Events & spells:**
  - **Heatwaves** (≥ *N* consecutive hot days using a percentile threshold on `tmax`).
  - **Cold snaps** (≥ *N* consecutive days below the day‑of‑year `tmin` percentile).
  - **Wet/Dry spells** (max consecutive days where `prcp` > 0 or == 0).
  - **Snow:** annual totals, snow‑day counts, **longest snow spell** computed from the **first/last date in each run** (always positive).

Outputs include figures and `week4_city_summary_metrics.csv` for slides.

---

## Key insights

- **Seasonality is strong:** temps bottom in **Jan–Feb** and peak in **Jul–Aug (~25–27 °C)**.
- **Hydrology is volatile:** annual precipitation ranges ~**1,000–1,500+ mm** with wet peaks in **2018–2019** and **2023**.
- **Heatwaves/cold snaps are episodic** (few per year); **2015** is a cold‑snap standout.
- **Snow varies most:** very snowy **2015/2021** vs. very low **2023**; rare **multi‑week snow spells** (2015, 2021).
- **Spell risks:** longest dry runs reach ~**3–4 weeks**; longest wet runs reach **~4–16 days** (2021 outlier).  
- Overall, **temperatures are stable year to year**; **rain/snow and spell lengths** drive most operational risk.

---

## Reproduce the figures

1. Open `Week3_Checkpoint_Weather.ipynb` and **Run All**.  
2. Charts are saved to the working folder (e.g., `fig_annual_prcp.png`, `fig_longest_snow_spell.png`).  
3. The notebook also exports `week4_city_summary_metrics.csv` for fast slide tables.

---

## Limitations

- Some fields (e.g., sunshine `tsun`, wind direction/gust) are missing for parts of the record.
- Single‑city scope; results may not generalize to nearby regions.
- Descriptive analysis only; **not a forecast**.

---

## Next steps

- Add **sunshine** via stations or satellite/reanalysis.
- Compare with **one or two more cities** (e.g., Los Angeles, Houston).
- Package a small **interactive dashboard**; document thresholds and run **sensitivity tests** for event/spell rules.

---

## Credits

- **Meteostat** (derived from **NOAA/NCEI**) for open weather data and Python tools.
- Final report: *Analyzing Daily Weather Patterns — Week 4 Final Checkpoint* (Huyen Nguyen).
