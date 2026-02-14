# Leave No One Behind Monitoring & Evaluation Dashboard (LNOB-Dashboard-CapeTown)
Interactive M&E dashboard tracking equity of climate adaptation interventions for vulnerable populations in Cape Town.

## Case Study: Cape Town, South Africa
> **Work in Progress:** This repository represents the design and scoping phase. MVP implementation is ongoing.

---

## Executive Summary

Equitable climate adaptation requires tracking whether interventions actually reach vulnerable populations. This project develops an interactive Monitoring & Evaluation (M&E) dashboard to visualize equity in urban climate interventions in Cape Town.  

By integrating spatial analysis, key performance indicators, and dynamic reporting, the dashboard enables policymakers to identify gaps and optimize investments to ensure no one is left behind.

---

## Policy & Strategic Relevance

This work aligns with global development priorities:

- **SDG 11** — Sustainable, inclusive cities and communities  
- **SDG 3.d** — Strengthening capacity for health risk reduction  
- **New Urban Agenda** — Data-driven urban equity interventions  
- **Sendai Framework** — Monitoring disaster risk reduction and resilience  
- **World Bank & UN-Habitat M&E standards** — Evidence-based program tracking  

---

## Case Study: Why Cape Town?

Cape Town provides a compelling environment due to:

- High climate vulnerability (heat, flooding, informal settlements)  
- Socio-economic diversity across neighborhoods  
- Availability of open municipal GIS data and census layers  
- Opportunities to demonstrate global M&E competencies  

### Local Climate & Social Risks

- Extreme heat events, seasonal floods, and urban heat islands  
- High-density informal settlements with limited access to public services  
- Vulnerable populations include elderly, children, and low-income households  

---

## Project Objectives

- Define key equity-focused climate adaptation indicators  
- Build an interactive, spatially enabled M&E dashboard  
- Allow scenario-based filtering (+2°C vs +4°C, infrastructure rollout, etc.)  
- Enable policymakers to identify service gaps in real-time  
- Provide actionable guidance for targeted interventions  

---

## Methodological Overview

This project combines indicator design, GIS spatial analysis, and interactive dashboard development.

**Analytical Components:**

1. **Indicator Design**  
   - Define 5 KPIs, e.g.:  
     - % of vulnerable elderly within 300m of engineered shade  
     - % of population within 500m of cooling hubs  
     - Accessibility of public health assets for low-income neighborhoods  

2. **Spatial Analysis**  
   - Map assets and vulnerable populations  
   - Compute proximity measures and service coverage  

3. **Dashboard Development**  
   - Interactive filtering by climate scenario, neighborhood, or asset type  
   - Visualizations: choropleth maps, heatmaps, and KPI tables  

---

## Technical Architecture

### Core Tools & Packages

| Tool / Package | Purpose |
|----------------|--------|
| **R / Shiny** | Interactive dashboard development |
| **ArcGIS Experience Builder** | Optional web-based interactive portal |
| **sf / tidyverse** | Spatial data handling and preprocessing |
| **leaflet / plotly** | Interactive maps and visualizations |
| **Quarto** | Reproducible reporting |

### Optional Extensions

- Scenario comparison for multiple climate projections (+2°C, +4°C)  
- Integration of real-time sensor data (temperature, rainfall)  
- Automated KPI computation and alerts  

---

## Project Structure

```
LNOB-Dashboard-CapeTown/
├── R/
│ ├── utils.R # CRS handling & helper functions
│ ├── indicator_calc.R # KPI computation
│ ├── spatial_analysis.R # Service coverage and proximity analysis
│ ├── dashboard.R # Shiny / interactive elements
│ └── plotting.R # Map and KPI visualizations
├── data/
│ ├── raw/ # Source GIS and census datasets
│ │ ├── population/ # Census and demographic layers
│ │ ├── assets/ # Parks, shade structures, cooling hubs, health facilities
│ │ └── climate/ # Scenario data, historical temperature/flood layers
│ └── processed/ # Merged and cleaned datasets
├── output/
│ ├── dashboard/ # Live or local interactive dashboard
│ └── report.qmd # Quarto M&E summary
├── renv.lock # Dependency lockfile
└── README.md # Project documentation
```
---

## Data Sources

### Urban & Geographic

- Cape Town municipal GIS data — neighborhoods, street network, public assets  
- OpenStreetMap — parks, public facilities, pharmacies  

### Climate & Scenario Data

- Historical temperature & rainfall — South African Weather Service  
- Projected +2°C / +4°C warming scenarios — IPCC AR6 downscaled data  

### Socio-Demographic

- Census 2022 — age, income, population density, vulnerable groups  
- Health department datasets — chronic illness, elderly populations  

---

## Modeling Workflow

1. **Indicator Definition**  
   - Identify KPIs relevant to climate equity interventions  

2. **Spatial Analysis**  
   - Map assets and vulnerable populations  
   - Compute service coverage (distance thresholds, e.g., 300–500m)  

3. **Dashboard Implementation**  
   - Filter by climate scenario or demographic group  
   - Visualize KPI performance across neighborhoods  

4. **Reporting**  
   - Quarto-generated report summarizing gaps and recommendations  

---

## Key Indicators

**Operational Metrics**

- % of population within service coverage distance  
- # of vulnerable individuals unserved by assets  

**Equity Metrics**

- Disparities in access by income, age, or neighborhood  
- Identification of “service deserts”  

**Portfolio Deliverables**

- Interactive dashboard link  
- KPI scorecards per neighborhood  
- Quarto M&E report  

---

## Reproducibility & Engineering Practices

- Modular R / Shiny scripts  
- Dependency management via `renv`  
- Reproducible Quarto reporting  
- Optional GitHub Actions CI for workflow testing  

---

## MVP Scope (Minimum Viable Product)

To ensure timely completion:

**Geographic Scope:** Cape Town metropolitan boundary only  
**Hazard Scenario:** +2°C summer heatwave  
**Assets:** Parks, cooling hubs, pharmacies, fresh-food grocers  
**Analysis:** KPI computation and service coverage mapping  
**Outputs:**  
- 1 interactive dashboard showing equity scores  
- 1 KPI scorecard per neighborhood  
- Quarto summary report  
**Success Criteria:**  
- Fully reproducible end-to-end workflow  
- Clear demonstration of equity gaps  
- Dashboard & outputs suitable for portfolio & LinkedIn  

---

## Known Limitations

- Asset datasets may be incomplete or outdated  
- Static climate scenarios; no real-time sensor integration yet  
- Socio-demographic data aggregated at neighborhood level  

---

## Future Enhancements

**Advanced Modeling**  
- Multi-scenario climate stress analysis  
- Integration with real-time IoT sensor data  
- Dynamic alerts for priority interventions  

**Global / Cross-City Extensions**  
- Deploy dashboard for multiple cities for comparative M&E  
- Incorporate multi-hazard climate indicators  

---

## Project Status

**Stage:** Design & scoping  
**Next Steps:**  
- Acquire Cape Town municipal GIS & asset datasets  
- Define 5 equity KPIs  
- Develop initial Shiny / ArcGIS dashboard  
- Generate Quarto summary report  

---

## Portfolio Purpose

This repository demonstrates the ability to:  

- Define and compute equity-focused KPIs  
- Build interactive, spatially enabled dashboards  
- Translate climate adaptation data into actionable insights  
- Deliver portfolio-ready M&E products for urban resilience  

---

## License

To be determined.

---

## Author

Brianna Cole  
Spatial Analytics | Climate Resilience | Urban Equity | M&E

---

## Suggested Citation (Future)

Cole, B. (2026). Leave No One Behind (LNOB) M&E Dashboard: Cape Town. GitHub repository.
