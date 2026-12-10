# DBSCAN Clustering on Indian Air Quality Data

Density-based clustering (DBSCAN) of Indian cities by air pollution, using daily readings from 2015 to 2020.

## Files

| File | Description |
|---|---|
| `DBSCAN_Air_Quality_India.ipynb` | Main notebook (code and outputs) |
| `city_day.csv` | Dataset (or `city_day_csv.zip`) |
| `plots/` | PNG plots exported from the notebook |
| `README.md` | This file |

## Dataset

**Air Quality Data in India (2015-2020)**, `city_day.csv`: https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india

- 29,531 daily records, 26 cities
- Columns: City, Date, PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Benzene, Toluene, Xylene, AQI, AQI_Bucket
- Features used for clustering: **PM2.5, PM10, NO2, SO2, CO, O3** (the most complete columns)

## What the notebook does

1. **Quick EDA**: missing values, mean AQI by city, correlation heatmap.
2. **City-level clustering**: one row per city (mean pollutants), standardised, DBSCAN, comparison with K-Means.
3. **City-day clustering**: one row per city-day, `log1p` transform and scaling, `eps` sweep, cluster profiles, noise analysis by city and month, top anomalous days, comparison with K-Means.

## Parameters used

| Level | `eps` | `min_samples` |
|---|---|---|
| City | 1.5 | 2 |
| City-day | 1.171 (auto elbow) | 20 |

The notebook finds the elbow of each k-distance graph automatically (the point farthest from the line joining the first and last points). At city-day level the elbow (`eps = 1.171`) is used directly. At city level the elbow is 2.081, but that merges nearly everything into one cluster, so 1.5 was chosen from the parameter sweep instead (2 clusters, 6 noise cities). Results are sensitive to both values.

## Results

**City level:** 2 clusters and 6 noise cities.
- Cluster 0: 16 cities with moderate pollution
- Cluster 1: Jorapokhar and Talcher (high PM10 and SO2)
- Noise: Delhi, Gurugram, Patna, Ahmedabad, Aizawl, Kochi

**City-day level:** 4 clusters, 371 noise days (2.3%).
- One cluster holds about 96% of days
- The three small clusters each come from a single city (Ahmedabad, Aizawl, Talcher), which may indicate station-specific profiles or sensor issues
- Most noise days come from Ahmedabad, Talcher and Aizawl

## Setup

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook DBSCAN_Air_Quality_India.ipynb
```

Place `city_day.csv` (or `city_day_csv.zip`) in the same folder as the notebook, then run all cells.

## Limitations

- Rows with any missing pollutant are dropped (about 45% of the data), which also removes some cities.
- DBSCAN struggles when clusters have very different densities. HDBSCAN or OPTICS are possible extensions.
