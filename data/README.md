# Data Documentation

This project combines four datasets to study mobile network performance across Tunisia.

Raw and processed datasets are excluded from GitHub because of their size and to preserve the original data sources and licensing conditions.

## 1. Ookla Open Data

**Purpose:** Mobile network performance measurements.

- Source: [Ookla Open Data](https://github.com/teamookla/ookla-open-data)
- Dataset: Q1 2026
- Network type: Mobile
- Main variables:
  - Quadkey and tile geometry
  - Average download speed
  - Average upload speed
  - Latency
  - Number of tests
  - Number of devices

**Processing:**
- Select tiles located in Tunisia.
- Convert download speed from kbps to Mbps.
- Retain tiles with at least three tests.
- Exclude upload speed and latency from predictive features to avoid target-related information leakage.

## 2. WorldPop

**Purpose:** Population distribution and demographic indicators.

- Source: [WorldPop](https://www.worldpop.org/)
- Dataset: Global2, R2025A
- Year: 2025
- Resolution: 100 metres
- Format: GeoTIFF

**Processing:**
- Extract population estimates within each Ookla tile.
- Calculate population-related indicators.
- Apply log1p transformation to population totals when appropriate.

## 3. geoBoundaries

**Purpose:** Administrative geographical information.

- Source: [geoBoundaries](https://www.geoboundaries.org/)
- Country: Tunisia
- Administrative level: ADM1 (Governorates)
- Number of governorates: 24

**Processing:**
- Match Ookla tile centroids with governorate polygons.
- Assign each tile to its corresponding governorate.

## 4. OpenCellID

**Purpose:** Mobile cellular infrastructure information.

- Source: [OpenCellID](https://opencellid.org/)
- Country: Tunisia
- MCC: 605
- File: 605.csv.gz

**Main variables:**
- Radio technology (GSM, UMTS, LTE)
- Mobile Network Code (MNC)
- Cell coordinates (longitude and latitude)
- Estimated cell range
- Number of contributing measurements

**Processing:**
- Filter records using their creation date for the Q1 2026 historical analysis.
- Examine the geographical distribution of cellular records.
- Derive infrastructure-related features for Ookla tiles.

**Important limitation:** OpenCellID records are crowdsourced. The creation date indicates when a record first appeared in the database, not necessarily when the cell became operational. Therefore, the dataset does not guarantee a complete historical snapshot of the network during Q1 2026.

## Data Availability and Reproducibility

The raw datasets are not stored in this repository.

To reproduce the project:
1. Download the datasets from their respective sources.
2. Place each dataset in its corresponding `data/raw/` subdirectory.
3. Run the notebooks in the documented order.

Please consult the original providers' terms and licenses before redistributing any dataset.
