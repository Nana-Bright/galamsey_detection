# galamsey_detection
Galamsey Detection and Monitoring — Wassa Amenfi East, Ghana (2023–2025)
R pipeline accompanying:
[Author names]. [Year]. "Multi-Sensor Machine Learning and Spatial-Statistical Analysis of Illegal Small-Scale Mining (Galamsey) Dynamics in Wassa Amenfi East District, Ghana, 2023–2025." Earth Science Informatics (submitted).
What this repository contains
galamsey_analysis_pipeline.R — a single, numbered pipeline covering:
1.	Reference data preparation (stratified sampling)
2.	Model training and evaluation (Random Forest, XGBoost, SVM)
3.	Pairwise McNemar's tests (formal classifier comparison)
4.	Feature importance and correlation analysis (Figures 2–4)
5.	Independent accuracy validation (basemap-verified, 300 points)
6.	Multi-temporal change detection (2023 vs 2025)
7.	Hotspot intensity mapping (new mining)
8.	Getis-Ord Gi* local spatial statistics, plus global Moran's I / Geary's C (both a fast approximation and a formal spdep cross-check)
9.	Area trend visualisation (Figure 5)
See the header comment block in the script itself for full section-by-section documentation, known limitations, and a note on one earlier draft script that was deliberately excluded from this pipeline.
What this repository does NOT contain
The Google Earth Engine (GEE) scripts used to build the Sentinel-1/Sentinel-2 composites, train the primary classification model, and export the classified rasters, image stacks, and training points are not included here. They reference private GEE asset paths and are available from the corresponding author on reasonable request — see the manuscript's Data Availability statement.
Requirements
R (≥ 4.2 recommended) with the following packages:
install.packages(c(
  "terra", "sf", "caret", "randomForest", "xgboost", "e1071",
  "dplyr", "ggplot2", "reshape2", "spdep", "scales"
))
Data
This script expects the following inputs in a data/ subfolder (produced by the GEE preprocessing step described above):
•	stack_2023.tif, galamsey_2023_clipped.tif
•	galamsey_2023.tif, galamsey_2025.tif, galamsey_2025_clipped.tif
•	training_points.shp
•	independent_validation_points.csv
Raw imagery, intermediate rasters, and reference datasets are available from the corresponding author on reasonable request.
Usage
source("galamsey_analysis_pipeline.R")
Outputs (figures, tables, derived rasters) are written to an outputs/ subfolder, created automatically if it doesn't exist.
Citation
If you use this code, please cite the manuscript above. [Add DOI once assigned.]
Contact
William Bright Asomani (williambrightaso@gmail.com)
