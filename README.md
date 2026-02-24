<div align="center">

# 🇬🇭 Ghana COVID-19 Pandemic Analysis
### A Data Story: March – November 2020

![Python](https://img.shields.io/badge/Python-3.9-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat-square&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)

</div>

---

## Overview

This project explores Ghana's COVID-19 journey through its **first pandemic wave** — from the detection of the first cases in March 2020 to near-containment by November 2020. Using daily case records from the Ghana Health Service, the analysis uncovers trends, turning points, and outcomes that defined Ghana's pandemic response.

The goal is to tell a clear, human story with data — accessible to both technical and non-technical audiences.

---

## Key Statistics at a Glance

| Metric | Value |
|--------|-------|
| 📅 Data period | March 12 – November 27, 2020 (233 days) |
| 🦠 Total confirmed cases | 51,667 |
| 💊 Total recoveries | 50,547 |
| ☠️ Total deaths | 323 |
| 📈 Peak active cases | 8,585 (June 17, 2020) |
| 💚 Recovery rate | **97.8%** |
| ⚠️ Case fatality rate | **0.63%** |
| 📉 Active cases by end of period | 797 |

---

## Dataset

| Column | Description |
|--------|-------------|
| `date` | Date of record |
| `confirmed` | New cases confirmed that day |
| `recovered` | New recoveries declared that day |
| `death` | New deaths recorded that day |
| `cumulative_confirmed` | Running total of all confirmed cases |
| `cumulative_recovered` | Running total of all recoveries |
| `cumulative_death` | Running total of all deaths |
| `active_cases` | People currently infected on that day |

> Source: Ghana Health Service — Daily COVID-19 situation reports.

---

## Visualisations & Insights

### 1. Cumulative Case Growth

![Cumulative Cases](visuals/chart_01_cumulative.png)

**What this shows:** The total number of confirmed cases, recoveries, and deaths from day one to the end of the data period.

> **Insight:** The confirmed cases and recovery lines track closely together, with only a narrow gap — indicating that Ghana's healthcare system was keeping pace with the outbreak. The death count remained flat relative to the overall case load, reflecting a low fatality burden.

---

### 2. The Pandemic Wave — Active Cases Over Time

![Active Wave](visuals/chart_02_active_wave.png)

**What this shows:** The number of people simultaneously infected on any given day, revealing the shape of Ghana's first COVID-19 wave.

> **Insight:** Ghana experienced **one clear, well-defined wave**. Active cases climbed steadily from March, peaked sharply at **8,585 on June 17, 2020**, and then declined consistently through November. This single-peak pattern — rather than multiple overlapping waves — suggests that early interventions such as partial lockdowns, border closures, and mass contact tracing had a measurable impact on controlling spread.

---

### 3. Daily New Cases, Recoveries & Deaths

![Daily Trends](visuals/chart_03_daily_trends.png)

**What this shows:** Day-by-day counts for new cases, recoveries, and deaths, overlaid with a 7-day rolling average to smooth out reporting noise.

> **Insight:** The 7-day rolling average reveals the true trajectory beneath the daily fluctuations. The extraordinary spike in recoveries on **June 18, 2020 (5,526 in a single day)** likely reflects a coordinated mass discharge of recovered patients — consistent with Ghana's practice of holding patients until they recorded consecutive negative test results. Daily deaths remained very low throughout, peaking at just 15 on a single day.

---

### 4. Monthly Summary

![Monthly Summary](visuals/chart_04_monthly.png)

**What this shows:** A month-by-month comparison of total new cases, recoveries, and deaths.

> **Insight:** **June 2020** was the most critical month — it recorded both the most recoveries (driven by the mass discharge event) and the highest death count. **July 2020** recorded the highest total new cases, reflecting the tail of the peak. From August onwards, new cases fell sharply each successive month, confirming a sustained downward trend.

---

### 5. Outcome of Every Confirmed Case

![Outcomes](visuals/chart_05_outcomes.png)

**What this shows:** Of all 51,667 people confirmed with COVID-19, what ultimately happened — recovered, died, or still active at the end of the period.

> **Insight:** Ghana's **97.8% recovery rate** significantly exceeded the global average of approximately 70–75% at the same period in 2020. The death rate of **0.63%** was less than a third of the global average (~2%). This outstanding outcome was likely supported by Ghana's aggressive testing, early treatment, and the relatively younger age distribution of confirmed cases.

---

### 6. Momentum Indicator — When Did Ghana Turn the Corner?

![Momentum](visuals/chart_06_momentum.png)

**What this shows:** A direct comparison of daily new cases vs. daily recoveries (smoothed), and the daily gap between them. When recoveries consistently exceed new cases, the active case count drops.

> **Insight:** The chart shows a clear **crossover point** where recoveries overtook new cases — the precise moment Ghana began "winning" against the virus. Before the crossover, the red gap (more cases than recoveries) grows; after it, the green gap (more recoveries than cases) dominates and active cases plummet. This is arguably the most important chart in the analysis for understanding the pandemic's turning point.

---

### 7. Deaths & Case Fatality Rate Over Time

![Deaths CFR](visuals/chart_07_deaths_cfr.png)

**What this shows:** The cumulative death toll and the evolving Case Fatality Rate (CFR) — the percentage of confirmed cases that resulted in death.

> **Insight:** Ghana's CFR started high in the early weeks (when few cases were confirmed but some deaths had occurred), then **stabilised and fell below 1%** as case counts scaled up. The CFR ended at **0.63%** — well below the WHO-tracked global average of ~2% for the same period. The curve's flattening after June mirrors the plateau in the death toll as the outbreak was brought under control.

---

### 8. Day-of-Week Reporting Patterns

![Weekday Patterns](visuals/chart_08_weekday.png)

**What this shows:** The average number of new cases, recoveries, and deaths reported on each day of the week.

> **Insight:** Variations across the week are **more likely a reflection of reporting patterns than actual transmission differences**. In many countries, COVID-19 test results and death records tend to pile up over weekends and be reported in batches on weekdays — creating artificial spikes on certain days. This is a useful reminder that raw daily figures can be misleading without smoothing.

---

### 9. Key Milestones Timeline

![Timeline](visuals/chart_09_timeline.png)

**What this shows:** A visual timeline of the major events and turning points in Ghana's first COVID-19 wave.

> **Key moments:**
> - **Mar 12** — First 2 cases detected
> - **Mar 30** — Partial lockdown of Accra, Kumasi, and Kasoa imposed
> - **Apr 20** — Lockdown lifted after 3 weeks
> - **Jun 17** — Active cases peak at 8,585
> - **Jun 18** — Mass discharge: 5,526 recoveries in one day
> - **Jul 30** — Highest single-day confirmed count: 1,513
> - **Nov 27** — Data ends; only 797 active cases remain

---

### 10. Summary Dashboard

![Summary Dashboard](visuals/chart_10_summary_dashboard.png)

**What this shows:** A single-view summary combining key performance indicators, mini trend charts, and written findings — designed to communicate the full picture at a glance.

---

## Analysis Summary

Ghana's COVID-19 first wave tells a story of a country that was hit hard, responded decisively, and achieved one of the strongest recovery outcomes on the African continent.

### The Wave
A single, well-defined wave grew from March through June 2020, peaked at **8,585 simultaneous active cases**, then steadily declined. This clean pattern distinguishes Ghana's experience from countries that suffered multiple, overlapping surges.

### Recovery Performance
A **97.8% recovery rate** — far above the global average during the same period — reflects the effectiveness of Ghana's treatment protocols and the Ghana Health Service's ability to manage patient load even at peak capacity.

### Low Fatality Burden
With a Case Fatality Rate of **0.63%**, Ghana kept deaths to a minimum relative to case counts. The total death toll of 323 over the entire period reflects both the relatively younger age profile of confirmed cases and strong clinical management.

### Containment
By November 2020, active cases had dropped **91% from their peak** to just 797 — a powerful indicator that Ghana's combination of public health measures, contact tracing, and community compliance brought the first wave firmly under control.

---

## Project Structure

```
covid19_ghana_cases/
│
├── Ghana_Covid19_DailyActive.csv   # Raw dataset
├── covid19_ghana_analysis.ipynb    # Full analysis notebook
├── README.md                       # This file
│
└── visuals/
    ├── chart_01_cumulative.png         # Cumulative case growth
    ├── chart_02_active_wave.png        # Active cases wave
    ├── chart_03_daily_trends.png       # Daily new cases / recoveries / deaths
    ├── chart_04_monthly.png            # Monthly comparison
    ├── chart_05_outcomes.png           # Case outcome breakdown
    ├── chart_06_momentum.png           # Momentum indicator
    ├── chart_07_deaths_cfr.png         # Deaths & Case Fatality Rate
    ├── chart_08_weekday.png            # Day-of-week patterns
    ├── chart_09_timeline.png           # Key milestones timeline
    └── chart_10_summary_dashboard.png  # Summary dashboard
```

---

## Tools & Libraries

| Tool | Purpose |
|------|---------|
| `pandas` | Data loading, cleaning, and aggregation |
| `numpy` | Numerical operations and derived metrics |
| `matplotlib` | All charts and visualisations |
| `Jupyter Notebook` | Interactive analysis environment |

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/ayekor/covid19-ghana-analysis.git
cd covid19-ghana-analysis

# Install dependencies
pip install pandas numpy matplotlib jupyter

# Launch the notebook
jupyter notebook covid19_ghana_analysis.ipynb
```

---

<div align="center">

*Data source:  https://github.com/sammyhawkrad/ghana-covid-19-dataset | Analysis period: March 12 – November 27, 2020*

*Built as part of a data analytics portfolio project*

</div>
