# Remote Sensing Crop Classification: Rice vs. Soybean

This project analyzes and classifies **Rice (Arroz)** and **Soybean (Soja)** crop fields, using Sentinel-2 Multi-Spectral time-series data from Google Earth Engine (GEE) and machine learning classifiers (scikit-learn).

## Table of Contents
1. [Project Overview](#project-overview)
2. [Directory Structure](#directory-structure)
3. [Setup & Installation](#setup--installation)
4. [Methodology & Strategy](#methodology--strategy)
    - [Data Extraction & Temporal Signatures](#data-extraction--temporal-signatures)
    - [Feature Engineering & Phenology Metrics](#feature-engineering--phenology-metrics)
    - [Machine Learning Classification](#machine-learning-classification)
    - [Cropland Masking & Spatial Analysis](#cropland-masking--spatial-analysis)
5. [Key Results & Findings](#key-results--findings)
    - [Crop Temporal Patterns & Agronomic Rationale](#crop-temporal-patterns--agronomic-rationale)
    - [Phenology Statistics](#phenology-statistics)
    - [Model Performance Comparison](#model-performance-comparison)
6. [Interactive Map Visualization](#interactive-map-visualization)

---

## Project Overview
Brazil is one of the major agricultural hud, producing significant amounts of rice and soybeans. However, identifying these crops remotely presents unique challenges because they share overlapping peak vegetative periods (Jan–Feb) and are harvested around the same time (Mar–Apr). 

This repository implements a complete pipeline that leverages **agronomic phenology curves** and **multi-spectral temporal signatures** (using 5 bands/indices over 12 months, yielding 60 features per sample) to build high-accuracy machine learning classifiers and produce a masked spatial prediction map in Google Earth Engine.

---

## Directory Structure
*   `notebooks/rice_soybean_classification.ipynb`: Main Jupyter notebook containing the classification pipeline (data download, index calculation, temporal analysis, phenology metric extraction, model training, evaluation, and interactive map generation).
*   `notebooks/rice_soybean_adjacent_comparison.ipynb`: Comparative notebook specifically focusing on adjacent Rice and Soybean fields, analyzing joint peak vegetative health and divergent phenological trajectories, with a spatial-raster grid comparison (2x5) of Sentinel-2 calculated spectral indices before and after harvest.
*   `data/`:
    *   `amostras.geojson`: MULTIPOLYGON VECTOR FILE - PROVIDED BY THE USER, WITH CROPS SAMPLES. These samples are used to extract the signatures.
    *   `aoi.geojson` (and shapefile assets): Area of Interest (AOI) polygon bounding the analysis region.
*   `output/`: Output folder.    
*   `requirements.txt`: Python package dependency specification.
---

## Setup & Installation

### 1. Environment Setup
Create a virtual environment and install the required dependencies:
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 2. Earth Engine Authentication
Authenticate your Google Earth Engine account:
```bash
python -c "import ee; ee.Authenticate()"
```
*Note: You can also complete authentication interactively inside the first notebook cell.*

### 3. Run the Pipeline
Open the notebook in VS Code or Jupyter and run the cells sequentially:
```bash
jupyter notebook notebooks/rice_soybean_classification.ipynb
```

---

## Methodology & Strategy

### Data Extraction & Temporal Signatures
To avoid GEE "User memory limit exceeded" errors (which occur when downloading high-resolution multi-band images over large areas), the strategy uses a **polygon-level spatial-temporal mean extraction**:
*   For each month of 2025, Sentinel-2 SR imagery is loaded, filtered for low cloud cover ($<20\%$), and cloud-masked using the `QA60` band.
*   We calculate 5 indices for each monthly median composite:
    1.  **NDVI** (Normalized Difference Vegetation Index): Overall crop vigor.
    2.  **NDWI** (Normalized Difference Water Index): Moisture/flooding indicator.
    3.  **GNDVI** (Green Normalized Difference Vegetation Index): Chlorophyll sensitivity.
    4.  **MSAVI2** (Modified Soil Adjusted Vegetation Index 2): Minimizes soil noise during early growth.
    5.  **NDRE** (Normalized Difference Red Edge): Sensitive to vegetation density.
*   We perform a spatial mean reduction (`reduceRegions` with `ee.Reducer.mean()`) over the 200 polygons.
*   This generates a wide dataset of **60 temporal features** (5 indices × 12 months) for each polygon.

### Feature Engineering & Phenology Metrics
Using the monthly NDVI sequence, we compute dynamic phenological milestones at the **individual polygon level** (retaining sample-to-sample variability in sowing/harvesting schedules):
*   **Peak of Season (POS)**: The month where NDVI reaches its maximum in the first half of the year (months 1–5).
*   **End of Season (EOS)**: The month after the peak where NDVI falls back below $20\%$ of its dynamic amplitude.
*   **Start of Season (SOS)**: The month in the second half of the year (sowing season, months 10–12) where NDVI rises and crosses the $20\%$ growth threshold.

### Machine Learning Classification
I train and compare three scikit-learn classifiers using a stratified train/test split (70% train, 30% test):
1.  **Support Vector Machine (SVM)** with RBF kernel.
2.  **Random Forest Classifier** (100 estimators).
3.  **Gradient Boosting Classifier**.

### Cropland Masking & Spatial Analysis
To project our classification models over the entire AOI, we implement a two-step masking strategy to filter out non-cropland areas:
1.  **ESA WorldCover Crop Class**: Masking pixels using class 40 (cropland).
2.  **Active Vegetation Amplitude Mask**: Restricting predictions to pixels with a seasonal NDVI amplitude greater than 0.35. This successfully filters out fallow lands, water bodies, urban areas, and permanent pastures/forests.

---

## Key Results & Findings

### Crop Temporal Patterns & Agronomic Rationale
The classification models successfully distinguish the crops based on two major agronomic differences:
1.  **Winter Cover Crop Rotation (Soybean fields)**: 
    During winter (June–September), soybean fields in Rio Grande do Sul are frequently rotated with winter cover crops (like ryegrass, oats, or wheat). Consequently, their winter spectral indices (like NDVI and MSAVI2) are very high. In contrast, rice fields are either kept fallow or flooded (wet stubble), maintaining low vegetation index values during winter.
2.  **Spring Flooding (Rice fields)**:
    During the planting/establishment phase (October–December), rice fields are flooded with water. This causes a dramatic spike in NDWI and a corresponding drop in NDVI and MSAVI2. Soybean fields, planted on dry soil, show low NDVI but also very low NDWI.

### Phenology Statistics
*   **POS (Peak)**: Rice averages month **2.19** (mid-February) and Soybeans average month **2.13** (early February).
*   **EOS (Harvest)**: Rice harvest is slightly later (average month **4.37**, late April) compared to Soybean (average month **4.02**, early April).
*   **SOS (Sowing)**: Rice sowing begins slightly earlier (average month **11.63**, mid-November) compared to Soybean (average month **11.86**, late November).

### Model Performance Comparison
*   **Support Vector Machine (SVM)**: **91.67% Accuracy** (F1-Score: 0.92 for Soy, 0.91 for Rice)
*   **Random Forest**: **90.00% Accuracy** (F1-Score: 0.91 for Soy, 0.89 for Rice)
*   **Gradient Boosting**: **88.33% Accuracy** (F1-Score: 0.89 for Soy, 0.88 for Rice)

*The most important features in distinguishing the crops are winter indices (e.g., NDVI_07, MSAVI2_07) and spring moisture indices (NDWI_11).*

---

## Interactive Map Visualization
The final model classification is pushed back to Engine using GEE's `smileRandomForest` to produce a pixel-level crop map over the entire AOI, which is exported to `output/map_aoi.html`. 

The interactive map contains:
*   **Active Cropland Mask**: Semi-transparent lavender background.
*   **Classified Crop Map**: Pixel-level prediction showing Soybeans (forest green) vs. Rice (royal blue).
*   **Ground-Truth Polygons**: Transparent filled vectors.
*   **Validation Overlays**: Correct local predictions (green outline) and misclassified polygons (thick red outline) for spatial error analysis.
*   **Layer Controls & Legend**: A custom legend and toggle options for full interactivity.

---

## Adjacent Fields Phenological & Spatial Comparison
To control for soil, weather, and micro-climate variability, a dedicated comparative analysis was conducted in `notebooks/rice_soybean_adjacent_comparison.ipynb` on two programmatically identified closest adjacent crop polygons:
*   **Rice Polygon (FID: 188)** vs. **Soybean Polygon (FID: 44)** (distance: $\sim 5.5$ meters).
*   Since they are adjacent and experience the exact same environment, the divergence in their curves is purely crop-driven.

### 1. Temporal Profile Divergence (5 Indices)
We compared five spectral indices (**NDVI, NDWI, GNDVI, MSAVI2, NDRE**) side-by-side:
*   **NDWI (Moisture/Flooding)**: Shows a massive spike for Rice during the sowing season (Oct-Dec) due to flood basin preparation, while Soybean remains low and dry.
*   **NDVI / MSAVI2 / GNDVI / NDRE**: Both crops share a joint peak of vegetative health during January-February. However, Rice maintains low values in winter fallow, while Soybean shows a secondary winter peak due to cover crop rotation (e.g. ryegrass).

### 2. Before vs. After Harvest Spatial Resolution & Contrast
We fetched Sentinel-2 surface reflectance imagery over the exact polygon coordinates for:
*   **Before Harvest (Feb 2025)**: Peak vegetative greenness.
*   **After Harvest (Jun 2025)**: Fallow/winter stubble period.

We plotted the five calculated vegetation indices as a **2x5 grid** with the adjacent crop polygons represented as unfilled borders (blue for Rice, green for Soybean) overlaid directly on the index rasters:
*   **Before Harvest**: High NDVI/GNDVI/MSAVI2/NDRE values cover both polygons uniformly, but Rice has slightly lower NDRE and NDWI than Soybean.
*   **After Harvest**: The visual transition is stark. The Rice field boundary is filled with extremely low NDVI/MSAVI2 values (barren/wet stubble) and higher NDWI, while the Soybean field exhibits mid-to-high values due to active cover crop vegetation.


