# Optimizing-Electric-Vehicle-Charging-Station-Locations
Optimizing Electric Vehicle Charging Station Locations in Istanbul via Hybrid Missing-Data Imputation, Demand-Based Clustering, and P-Median Facility Location


# Optimizing Electric Vehicle Charging Station Locations in Istanbul

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Authors:** Alper Gültekin Dikmen¹, Alp Tuna Aydın¹, Baran Ege Paşakahyaoğlu¹, Ömer Bertan Atik¹, Pınar Cansu Abacıoğlu¹, and Burak Şen¹,*
*¹ Department of Industrial Engineering, Faculty of Engineering and Natural Sciences, Kadir Has University, Istanbul, 34083 Turkiye*

This repository contains the data processing scripts, missing-data imputation algorithms, clustering models, and facility location optimization codes used in the study: **"Optimizing Electric Vehicle Charging Station Locations in Istanbul via Hybrid Missing-Data Imputation, Demand-Based Clustering, and P-Median Facility Location."**

## 📖 Abstract
The rapid growth of electric vehicle (EV) adoption in Istanbul has outpaced the spatial development of public fast-charging infrastructure. This paper presents an integrated, data-driven decision-support framework that jointly addresses missing-data reconstruction, demand estimation, infrastructure-need prioritization, and new-station siting for direct-current (DC) fast-charging stations.

Applied to Istanbul, the framework identifies three statistically distinct priority clusters and estimates that **312 additional four-socket DC fast-charging stations** are required to close the citywide supply deficit. The proposed framework offers transportation planners a reproducible, traffic-informed methodology for prioritizing EV charging infrastructure investment in data-sparse urban settings.

## 🚀 Integrated Decision-Support Pipeline
1. **Tiered Missing-Data Imputation:** Hourly traffic records are reconstructed using Self-Paced Probabilistic Principal Component Analysis (SP-PPCA) for low missing-data rates, K-nearest neighbors (KNN) for moderate rates, and listwise deletion for high rates.
2. **Demand Modeling:** A composite traffic-intensity index is built as a demand proxy incorporating normalized vehicle loads, speed loss, and lower-tail slowdown.
3. **Grid Integration:** Supply and demand data are projected onto a 5 km × 5 km uniform grid.
4. **K-Means Prioritization:** Underserved areas are categorized into investment priority clusters (Optimal $k=3$).
5. **P-Median Optimization:** A greedy p-median heuristic utilizing Haversine distances locates the exact coordinates for new stations.

## 📊 Key Results

| Priority Cluster | Grid Count | New Stations Required | Share of Stations | Avg. Stations per Grid |
| :--- | :--- | :--- | :--- | :--- |
| **1 (Low)** | 52 (46.85%) | 64 | 20.51% | 1.23 |
| **2 (Medium)** | 48 (43.24%) | 172 | 55.13% | 3.58 |
| **3 (Critical)**| 11 (9.91%) | 76 | 24.36% | 6.91 |
| **TOTAL** | **111** | **312** | **100.0%** | **2.81** |

> *The precise coordinate outputs from the p-median optimization are available in the `new_station_locations.xlsx` file within this repository.*

## 📂 Repository Structure
*(You can organize your GitHub files according to this structure)*
```text
├── data/                  # Raw and processed datasets (ULAŞAV traffic data, EPDK stations)
├── notebooks/             # Jupyter notebooks for imputation, clustering, and optimization
├── scripts/               # Python utility scripts (SP-PPCA, KNN, greedy p-median)
├── results/               # Output tables, spatial coordinates (new_station_locations.xlsx)
└── README.md              # Project documentation
```

## 🛠️ Data and Code Availability
To ensure full reproducibility, all data processing scripts, machine learning models, and optimization algorithms are provided in this repository.

## 🤝 Acknowledgments
This work was supported by the Faculty of Engineering and Natural Sciences at Kadir Has University. No external funding was received.
