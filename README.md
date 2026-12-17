# AI-Coastal-Governance-DSS

## Research Title

An AI-Driven Decision Support System for Coastal Governance:
Leveraging Tabular Oceanographic Intelligence in Evidence-Based Regional Policy

** Authors:** Md Abu Musa, Nushrat Binte Newaj, Sheikh Fahim Faysal Sowrav
**Institution:** Bangladesh Maritime University, Bangladesh

## 1. Project Overview

This repository contains Python code, scientific figures, and
research tables supporting an AI-driven Decision Support System
(AI-DSS) for coastal governance in the northern Bay of Bengal.

The research integrates multi-source oceanographic, atmospheric,
satellite, cyclone, and bathymetric datasets from 2003 to 2024.

The framework evaluates machine learning models for predicting
next-month chlorophyll-a bloom events and high-wave conditions.

## 2. Study Area

Northern Bay of Bengal, Bangladesh

- Longitude: 88°E–93°E
- Latitude: 20°N–23°N
- Study period: 2003–2024

## 3. Data Sources

The study uses seven publicly available datasets:

1. GLORYS12: Ocean temperature and salinity
2. Copernicus-GlobColour: Chlorophyll-a
3. DUACS: Sea level measurements
4. WAVERYS: Wave reanalysis
5. ERA5: Atmospheric variables
6. IBTrACS: Tropical cyclone information
7. GEBCO: Bathymetry

## 4. Machine Learning Models

Four machine learning approaches were evaluated:

- XGBoost
- LightGBM
- Random Forest
- Logistic Regression

Model predictions were compared against seasonal climatology
and persistence baselines.

SHAP was used for model explainability.

## 5. Key Research Findings

- Sea surface temperature increased by approximately
  0.39°C per decade during 2003–2024.

- Sea level anomaly increased by approximately
  0.045 m per decade.

- Machine learning models demonstrated moderate predictive
  discrimination for next-month environmental events.

- The models did not clearly outperform seasonal climatology.

- Spatial cross-validation produced more optimistic performance
  estimates than temporal hold-out validation.

- Scenario analysis demonstrated changes in the composite
  environmental risk index under modified temperature
  and salinity conditions.

## 6. Repository Contents

This repository includes:

- Python research notebook
- Scientific figures
- Research tables
- Model evaluation results
- Data source documentation

## 7. Research Reproducibility

The analysis was conducted using Python and Google Colab.

Researchers can inspect the uploaded notebook, figures,
and tables to understand the analysis workflow.

Reproducing the complete analysis requires obtaining the
original datasets and configuring the appropriate file paths.

## 8. Limitations

The forecasting models did not clearly outperform seasonal
climatology.

The environmental risk index represents estimated event
likelihood rather than a complete assessment of societal risk.

The results should be interpreted as exploratory decision
support information rather than operational hazard warnings.

## 9. License

This repository uses the MIT License for the research code.

## 10. Citation

Md Abu Musa.

An AI-Driven Decision Support System for Coastal Governance:
Leveraging Tabular Oceanographic Intelligence in Evidence-Based
Regional Policy.

Manuscript in preparation.
