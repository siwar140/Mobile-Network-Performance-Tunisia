# Geospatial Machine Learning for Mobile Network Performance Prediction in Tunisia

## Project Overview

This project aims to predict mobile network download speeds across Tunisia using geospatial data and classical Machine Learning techniques.

The objective is to investigate how geographical characteristics, population distribution and mobile network infrastructure can help explain variations in mobile network performance.

The project combines mobile network measurements with geographic and demographic datasets to build a geospatial prediction pipeline.

## Objectives

- Analyze mobile network performance across Tunisia.
- Integrate mobile network measurements with geospatial and demographic data.
- Engineer relevant geographical and infrastructure-related features.
- Compare classical regression algorithms.
- Evaluate model generalization using spatial data splitting.
- Analyze prediction errors at national and regional levels, with a focus on Mahdia and Tozeur.

## Datasets

| Dataset | Description |
|---|---|
| Ookla Open Data | Mobile network performance measurements for Q1 2026 |
| WorldPop | Population estimates at 100 m resolution |
| geoBoundaries | Administrative boundaries of Tunisian governorates |
| OpenCellID | Cellular infrastructure records, including cell locations and radio technologies |

Raw datasets are not included in this repository. Please refer to the data documentation for their sources and download instructions.

## Methodology

### 1. Data Collection and Preprocessing
- Select mobile network measurements covering Tunisia.
- Convert download speed from kbps to Mbps.
- Filter tiles with fewer than three tests.
- Process and integrate geographical datasets.

### 2. Geospatial Feature Engineering
- Extract tile centroid coordinates.
- Associate each tile with its governorate.
- Extract population indicators from WorldPop.
- Integrate mobile infrastructure indicators from OpenCellID.

### 3. Machine Learning
The project investigates the following regression algorithms:

- Linear Regression
- Ridge Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- Support Vector Regression (SVR)

A Dummy Regressor is used as a baseline.

### 4. Evaluation
Models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

Spatial block-based splitting and group cross-validation are used to reduce spatial data leakage and obtain a more realistic estimate of model generalization.

## Project Structure

```text
Mobile_Network_Performance_Tunisia/
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
├── notebooks/
├── src/
├── results/
│   ├── figures/
│   └── README.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies

- Python
- Pandas and NumPy
- GeoPandas
- Rasterio
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Mobile-Network-Performance-Tunisia.git
cd Mobile-Network-Performance-Tunisia
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Project Status

The data integration and initial modeling stages have been completed. The project is currently being extended with cellular infrastructure features from OpenCellID to investigate whether network infrastructure information improves prediction performance.

## Author

**Siwar Machergui**  
Telecommunications Engineering Student  
National Engineering School of Tunis (ENIT)
