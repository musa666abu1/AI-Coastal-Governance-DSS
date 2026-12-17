# Data Availability and Sources

## Research Project

An AI-Driven Decision Support System for Coastal Governance:
Leveraging Tabular Oceanographic Intelligence in Evidence-Based
Regional Policy

** Authors:** Md Abu Musa, Nushrat Binte Newaj, Sheikh Fahim Faysal Sowrav

**Study area:** Northern Bay of Bengal, Bangladesh

**Geographic extent:** 88°E–93°E, 20°N–23°N

**Study period:** January 2003–December 2024

## 1. Data Availability

This study uses publicly accessible oceanographic,
atmospheric, satellite, cyclone, and bathymetric datasets.

The original datasets were obtained from their respective
data providers and processed using Python.

Due to their large file sizes, the complete raw datasets
are not included in this GitHub repository.

The repository contains research code, scientific figures,
and tables supporting the study.

## 2. Original Data Sources

### 2.1 Ocean Physics: GLORYS12

Provider: Copernicus Marine Service

Product ID: GLOBAL_MULTIYEAR_PHY_001_030

Variables:
- Ocean temperature
- Salinity

DOI: https://doi.org/10.48670/moi-00021

### 2.2 Ocean Colour: Copernicus-GlobColour

Provider: Copernicus Marine Service

Product ID: OCEANCOLOUR_GLO_BGC_L4_MY_009_104

Variable:
- Chlorophyll-a concentration

DOI: https://doi.org/10.48670/moi-00281

### 2.3 Sea Level: DUACS

Provider: Copernicus Marine Service

Product ID: SEALEVEL_GLO_PHY_L4_MY_008_047

Variables:
- Sea level anomaly
- Absolute dynamic topography

### 2.4 Ocean Waves: WAVERYS

Provider: Copernicus Marine Service

Product ID: GLOBAL_MULTIYEAR_WAV_001_032

Variable:
- Significant wave height

DOI: https://doi.org/10.48670/moi-00022

### 2.5 Atmospheric Data: ERA5

Provider: Copernicus Climate Change Service

Variables:
- Wind components
- Mean sea level pressure
- Precipitation

DOI: https://doi.org/10.24381/cds.f17050d7

### 2.6 Tropical Cyclones: IBTrACS

Provider: NOAA National Centers for Environmental Information

Version: 4r01

Variables:
- Tropical cyclone positions
- Maximum sustained wind speed

DOI: https://doi.org/10.25921/82ty-9e16

### 2.7 Bathymetry: GEBCO

Provider: GEBCO

Dataset: GEBCO_2026 Grid

Variables:
- Seafloor elevation
- Derived depth and slope
- Derived distance to coast

## 3. Data Processing

The datasets were harmonized onto a common 1/12-degree
oceanographic grid.

The processing workflow included:

1. Data acquisition
2. Quality control
3. Temporal aggregation
4. Spatial interpolation
5. Feature engineering
6. Machine learning analysis
7. Model evaluation
8. Scientific visualization

The resulting analysis table contained:

- 1,261 ocean grid cells
- 264 months
- 332,904 cell-month observations
- 32 predictors

## 4. Reproducibility

The Python notebook included in this repository documents
the analytical workflow.

Researchers wishing to reproduce the analysis should:

1. Obtain the original datasets from the providers.
2. Select the study area and analysis period.
3. Configure the input file paths.
4. Follow the preprocessing procedures.
5. Run the machine learning and validation procedures.
6. Reproduce the scientific figures and tables.

Exact reproduction may require the same dataset versions,
software versions, and preprocessing configuration.

## 5. Data Sharing Status

Original data are available from the respective providers.

Scientific figures, tables, and Python code are provided
in this GitHub repository.

The full processed analysis dataset is not currently
identified as a public repository download.

## 6. Citation

When using this material, please cite the original
dataset providers and the associated research manuscript.

Author: Md Abu Musa

Title: An AI-Driven Decision Support System for Coastal
Governance: Leveraging Tabular Oceanographic Intelligence
in Evidence-Based Regional Policy

Publication details and repository DOI will be added
when available.
