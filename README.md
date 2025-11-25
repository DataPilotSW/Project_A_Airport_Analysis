# 📡**Global Airport Analysis — Data Visualization & Spatial Clustering**

This project analyzes **45,000+ global airports** using Python, Pandas, Plotly, Seaborn, and Scikit-Learn.
It includes **geospatial visualizations, data cleaning, reverse geocoding, clustering**, and a polished **portfolio-ready** dataset.



## 🚀**Project Overview**

This project demonstrates practical **AI / Data Engineering** skills by cleaning, enriching, and analyzing a real-world aviation dataset.

**Key Skills Demonstrated**
- Data cleaning & preprocessing
- Geospatial visualization (Plotly)
- Exploratory Data Analysis (EDA)
- Reverse geocoding (lat/lon → country → continent)
- K-Means clustering
- Feature engineering
- Python, Pandas, Matplotlib, Seaborn
- Jupyter Notebook workflow



## 📁 **Dataset**

**Source**: Global Aviation Hub - Dataset of Airports Worldwide

**Contains**:
- 45,000+ airports worldwide
- Airport types (heliport, small, medium, large, seaplane bases, etc.)
- Geographic coordinates
- Country, region, municipality
- Elevation
- Scheduled service availability
- IATA / ICAO codes



## 🧹 **Data Cleaning & Enrichment**
**Main steps:**
- Loaded the raw airports.csv file
- Removed irrelevant or unusable airport types (e.g., closed)
- Standardized column names and formats
- Identified 19,495 airports missing continent information
- Created a new continent_filled column:
     * Use original continent when available
     * Otherwise reverse-geocode coordinates → country → continent
- Saved a clean and enriched dataset for analysis



## 🗺️ **Visualizations**
1. **Global Airport Locations (All Types)**

Worldwide distribution of all airports.

![Global Airport Locations](images/01_global_airports_raw.png)


2. **Active Airports Only (Small, Medium, Large)**

Filtered to airports with real aviation activity.

![Active Airports Filtered](images/02_active_airports_filtered.png)

3. **K-Means Clustering (Spatial Patterns)**


Clustered airports into geographic groups using latitude and longitude.

![K-Means Clustering](images/03_kmeans_clusters.png)

4. **Elevation Distribution by Airport Type**


Boxplot comparing airport elevations by category.

![Elevation Distribution](images/04_elevation_by_type.png)


5. **Number of Airports per Continent (Corrected)**

Using enriched continent_filled.

![Airports by Continent (Corrected)](images/05_airports_by_continent.png)


6. **Airport Type Distribution**

Pie chart summarizing airport types globally.

![Airport Type Distribution](images/06_airport_type_distribution.png)



## 📊 **Key Insights**
✈️ 1. **North America dominates airport count**

With ~19,400 airports, NA accounts for nearly half of global airports.

🌍 2. **Small airports make up 88% of all airports**

This matches real-world general aviation trends.

🗺️ 3. **K-Means clustering reveals strong geographical patterns**

Notable dense clusters in:
- United States
- Europe
- Southeast Asia
- Australia

🏔️ **4. Small airports show the widest elevation range**

Some are located at very high altitudes in remote or mountainous areas.



## 🛠️ **Tech Stack**
| Category        | Tools Used                   |
|-----------------|------------------------------|
| Language        | Python 3.11                  |
| Environment     | Conda, Jupyter               |
| Data            | Pandas, NumPy                |
| Visualization   | Plotly, Seaborn, Matplotlib  |
| ML Clustering   | scikit-learn (KMeans)        |
| Geocoding       | reverse_geocoder             |
| Editor          | VS Code                      |



## 📂 **File Structure**

```txt
project_a_airport_analysis/
│
├── data/
│   └── airports.csv
│
├── images/
│   ├── 01_global_airports_raw.png
│   ├── 02_active_airports_filtered.png
│   ├── 03_kmeans_clusters.png
│   ├── 04_elevation_by_type.png
│   ├── 05_airports_by_continent_corrected.png
│   └── 06_airport_type_distribution.png
│
├── notebooks/
│   └──airport_analysis.ipynb
│
└── README.md
```



## ✅ **Summary**

This project showcases:
- Real-world data cleaning
- Geospatial analysis
- ML clustering
- Insights from complex aviation datasets
- Professional documentation

It is designed to demonstrate **AI/ML Engineer–ready skills** to recruiters and hiring managers.