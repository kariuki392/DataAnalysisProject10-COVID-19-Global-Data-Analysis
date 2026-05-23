# 🌍 COVID-19 Data Analysis
## Epidemiological Trends, Vaccination Impact & Healthcare Strain (2020–2023)

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikit-learn) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-11557c) ![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Plots-4C72B0)

---

> *The COVID-19 pandemic was the defining public health event of the 21st century — and it generated one of the richest epidemiological datasets ever assembled. This project conducts a rigorous, evidence-based analysis of the full pandemic arc, translating complex epidemiological signals into clear, actionable public health intelligence.*

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Analysis Sections](#-analysis-sections)
- [Key Findings](#-key-findings)
- [Country Clusters](#-country-clusters)
- [Policy Implications](#-policy-implications)
- [Tools & Libraries](#-tools--libraries)
- [How to Run](#-how-to-run)

---

## 🎯 Overview

Few events in modern history have tested healthcare systems, governments, and societies more severely than the COVID-19 pandemic. From the first reported cases in early 2020 to the endemic transition of 2023, the pandemic generated an unprecedented volume of real-time health data — tracking case trajectories, mortality rates, healthcare strain, vaccination coverage, and socioeconomic outcomes across 255 countries and territories.

This project leverages the **Our World in Data COVID-19 dataset** to conduct a comprehensive epidemiological analysis that covers the full four-year pandemic arc. The analytical frameworks applied here — disease burden tracking, healthcare system strain modelling, vaccination equity analysis, and multi-country clustering — are the **same methodologies employed by the WHO, ECDC, and national public health agencies** in their pandemic monitoring and response planning functions.

The goal is not simply to describe what happened. It is to explain *why* outcomes diverged so dramatically across countries, *what* role vaccination played in changing the pandemic trajectory, *how* socioeconomic factors amplified or mitigated health risks, and *what* lessons the data provides for future pandemic preparedness planning. This is the kind of analysis that **health economics teams, international development organisations, and public health policy advisors** produce to inform evidence-based decision-making at the highest levels.

---

## 📊 Dataset

| Attribute | Details |
|-----------|---------|
| **Source** | [Our World in Data COVID-19 Dataset — Kaggle](https://www.kaggle.com/datasets/caesarmario/our-world-in-data-covid19-dataset) |
| **Records** | 350,085 rows |
| **Features** | 67 columns |
| **Date Range** | 1 January 2020 – 24 October 2023 |
| **Locations** | 255 countries and territories |
| **Core Epidemiological Metrics** | New cases · Total cases · New deaths · Total deaths · Case fatality rate · Reproduction rate (R) · Positive test rate |
| **Healthcare Metrics** | ICU patients · Hospitalised patients · Hospital beds per thousand · Excess mortality |
| **Vaccination Metrics** | Total vaccinations · People vaccinated · Fully vaccinated · Boosters administered · Vaccinations per hundred |
| **Socioeconomic Indicators** | GDP per capita · Human Development Index · Median age · Population density · Diabetes prevalence · Stringency index |

---

## 🗂️ Project Structure

```
covid19-analysis/
│
├── covid19_analysis.ipynb              # Fully executed analysis notebook
├── owid-covid-data.csv                 # Our World in Data COVID-19 dataset
│
├── charts/
│   ├── global_trends.png              # Full pandemic timeline overview
│   ├── country_comparison.png         # Country-level impact comparison
│   ├── vaccination_impact.png         # Vaccination rollout & effectiveness
│   ├── healthcare_strain.png          # ICU, hospitalisation & excess mortality
│   ├── socioeconomic_factors.png      # Socioeconomic determinants of outcomes
│   └── country_clustering.png        # Country pandemic profile clustering
│
└── README.md
```

---

## 🔍 Analysis Sections

### 1️⃣ Global Pandemic Trends (2020–2023)
A longitudinal view of the complete pandemic arc — global daily case and death trajectories with wave annotations (Alpha, Delta, Omicron) marking the epidemiological turning points, the cumulative vaccination rollout curve tracking the world's largest immunisation programme, continental case divergence over time showing how the pandemic affected different regions at different phases, the evolution of the global case fatality rate as treatments improved and immunity accumulated, and the relationship between government stringency measures and case volumes across all four years.

### 2️⃣ Country-Level Impact Analysis
A comparative assessment of 15 major economies spanning all continents — total deaths per million population, total confirmed cases per million, vaccination coverage rates, case fatality rates, the relationship between GDP per capita and deaths per million (revealing a counterintuitive pattern), and the correlation between national life expectancy and COVID-19 mortality outcomes. This section enables direct cross-country benchmarking across the full range of health system types and economic development levels.

### 3️⃣ Vaccination Impact Analysis
A rigorous before-and-after evaluation of vaccination effectiveness at population scale — rollout pace by continent tracking the speed of global immunisation, identification of the top 10 countries that achieved the greatest death rate reduction following vaccination ramp-up, the global relationship between vaccination coverage and cumulative deaths per million, continental booster uptake disparities, the global daily vaccination pace at programme peak, and a detailed analysis of the vaccination equity gap between income groups — one of the most consequential public health failures of the pandemic response.

### 4️⃣ Healthcare System Strain
A granular assessment of how successive pandemic waves stressed healthcare infrastructure to its limits — ICU patient loads and hospitalisation rates for major economies tracked across all four waves, excess mortality by continent (the most reliable measure of pandemic's true death toll, accounting for underreporting and indirect mortality), global positive test rate trends benchmarked against the WHO's 5% threshold for adequate outbreak control, the relationship between hospital bed capacity and peak ICU strain, and the reproduction rate (R) trajectory identifying periods of exponential growth and decline across the full pandemic timeline.

### 5️⃣ Socioeconomic Determinants of Outcomes
Six correlation analyses quantifying the relationship between pre-existing structural factors and pandemic outcomes — GDP per capita, Human Development Index, median age, population density, diabetes prevalence, and hospital bed availability versus deaths per million and cases per million. This section directly addresses the central equity question: *did COVID-19 act as an equaliser or as an amplifier of pre-existing health and socioeconomic inequalities?*

### 6️⃣ Country Clustering by Pandemic Response Profile
K-Means clustering applied to country-level epidemiological outcomes, healthcare capacity metrics, and socioeconomic indicators — producing four distinct pandemic response profiles that reveal structural patterns across the global response landscape and provide a reusable framework for understanding which configurations of health systems, economic development, and demographic composition were most and least resilient to pandemic shock.

---

## 💡 Key Findings

### 🌊 Four Waves — Four Distinct Epidemiological Stories

| Wave | Period | Defining Feature | CFR Trajectory |
|------|--------|-----------------|---------------|
| **Wave 1** | Mar–Jun 2020 | Initial outbreak · Limited testing · No treatments | 3–5% (high, inflated by under-testing) |
| **Wave 2** | Nov 2020–Feb 2021 | Peak global deaths · Alpha variant · Overwhelmed ICUs | 2–3% (improving diagnostics) |
| **Delta** | Jul–Nov 2021 | Severe hospitalisation despite early vaccination | 1.5–2% (vaccination partially protective) |
| **Omicron** | Dec 2021–Mar 2022 | Record case counts · Dramatically reduced CFR | <1% (vaccination + natural immunity) |

> The Omicron wave is the single most important natural experiment in the pandemic data — record case volumes paired with a fraction of prior-wave deaths. This is the clearest quantitative evidence of vaccination efficacy at population scale.

### 💉 Vaccination Demonstrably Saved Lives
Countries that crossed **60% full vaccination coverage** achieved measurable, statistically meaningful reductions in deaths per million relative to their pre-vaccination trajectory. The analysis of pre- versus post-vaccination death rates across the top 10 improved countries confirms that vaccination rollout — not variant characteristics alone — drove the decoupling of case counts from mortality rates observed in 2022.

### ⚖️ The Vaccination Equity Gap Was Stark, Persistent, and Consequential
> High-income countries reached 70%+ full vaccination while low-income countries remained below 20% through 2022. This inequity was not merely a logistical failure — it was a structural one rooted in procurement advantages, cold chain infrastructure deficits, and intellectual property barriers. The booster rollout followed identical patterns, cementing rather than correcting the divide and leaving low-income populations exposed to severe disease for far longer than was epidemiologically necessary.

### 👴 Median Age is the Strongest Predictor of Mortality
Of all socioeconomic and demographic variables tested, **median population age** is the most powerful predictor of deaths per million across countries — independent of GDP, healthcare quality, or hospital capacity. Older populations faced dramatically higher mortality risk at every stage of the pandemic. This finding has direct implications for future preparedness: **age-adjusted risk stratification should be the foundational principle of any future public health emergency allocation framework**, whether for vaccines, antivirals, or intensive care resources.

### 🏥 Response Speed Outweighed Raw Capacity
Hospital bed availability shows only a weak correlation with deaths per million — partially reflecting reporting quality differences, but more fundamentally indicating that the *speed* and *coordination* of response mattered more than pre-existing infrastructure. Countries with fewer beds but faster diagnostic scaling, more agile contact tracing, and earlier vaccination deployment consistently outperformed better-equipped but slower-responding nations. **Institutional agility is a public health asset that cannot be measured in beds per thousand.**

### 📊 Positive Test Rate as a System Stress Indicator
The global positive test rate — the proportion of COVID-19 tests returning positive — provides a real-time indicator of outbreak control adequacy. The WHO threshold of 5% represents the level at which testing is considered sufficiently widespread to detect most infections. Extended periods above this threshold in multiple regions throughout 2020 and 2021 confirm that the pandemic was significantly underdetected during its most damaging phases, meaning official case counts substantially understate true infection burden.

---

## 🗺️ Country Clusters

| Cluster | Representative Countries | Defining Characteristics |
|---------|------------------------|--------------------------|
| 🔴 **High Impact, High Income** | USA · UK · Italy · France · Germany · Spain | High reported deaths per million · High vaccination coverage · Older demographic profiles · Robust disease surveillance and reporting systems |
| 🟠 **Moderate Impact, Developed** | Russia · Brazil · Turkey · Mexico · Argentina | Moderate disease burden · Uneven vaccination access and uptake · Middle-income healthcare systems with significant urban-rural capacity disparities |
| 🟡 **Lower Impact, Emerging** | India · Indonesia · Kenya · South Africa · Nigeria | Lower reported deaths (partly reflecting surveillance capacity) · Younger population profiles · Below-target vaccination coverage · Data completeness gaps |
| 🔵 **Minimal Data / Contained** | Island nations · Select authoritarian states | Low reported burden — data reliability uncertain due to limited surveillance infrastructure or deliberate underreporting |

---

## 📌 Policy Implications

**For Pandemic Preparedness Planning:**
1. **🚀 Speed of institutional response is the single most important variable** — early border controls, rapid diagnostic scaling, agile vaccination deployment, and clear public communication proved more decisive than GDP or pre-existing hospital infrastructure
2. **💉 Vaccine equity must be a founding principle of the next pandemic response** — the documented mortality consequences of the vaccination equity gap represent a preventable public health failure that should not be repeated
3. **👴 Age-stratified risk frameworks should be standard practice** — median age is the strongest predictor of severe outcomes; all resource allocation models should incorporate demographic risk weighting from day one
4. **📊 Invest in surveillance infrastructure before the next pandemic** — data completeness gaps in low-income countries made it impossible to accurately assess global burden in real time, hampering resource allocation decisions

**For Health System Design:**
5. **🏥 Surge capacity matters more than baseline capacity** — the ability to rapidly expand ICU and testing capacity proved more valuable than pre-existing bed counts
6. **📡 Real-time data infrastructure is a public health asset** — countries with robust health information systems were better positioned to make evidence-based policy decisions at every stage of the response

---

## 🛠️ Tools & Libraries

| Library | Application |
|---------|------------|
| **Pandas** | Large-scale time series management, country-level aggregation, rolling calculations, before/after comparisons |
| **NumPy** | Statistical computations, log transformations, correlation analysis, regression coefficients |
| **Matplotlib** | Time series plots, filled area charts, scatter plots, bar charts, and multi-panel dashboards (36+ visualisations) |
| **Seaborn** | Heatmaps, distribution overlays, and statistical visualisations |
| **Scikit-learn** | StandardScaler normalisation · K-Means country clustering · LinearRegression trend lines · R² scoring |

---

## ▶️ How to Run

1. Clone the repository and navigate to the project folder
2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
3. Place `owid-covid-data.csv` in the same directory as the notebook
4. Open and run the notebook:
```bash
jupyter notebook covid19_analysis.ipynb
```

> ✅ All cells are pre-executed with embedded outputs. You can review the complete analysis without re-running a single cell.

---

*Part of a 12-project data analytics portfolio spanning HR analytics, financial forecasting, NLP, e-commerce, supply chain intelligence, and public health epidemiology.*
