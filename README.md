# 🌍 Earthquake Pattern Analyzer – Past 30 Days Data

**Analyze earthquake frequency, magnitude distribution, depth, and detect significant events using Python, Pandas, NumPy, SciPy, Matplotlib, and Seaborn.**

---

## 📌 Project Description
This project processes and analyzes earthquake data from the **USGS All Earthquakes – Past 30 Days** dataset.  
It provides insights into earthquake patterns, including:

- Daily earthquake frequency  
- Magnitude distribution  
- Depth vs magnitude relationship  
- Detection of significant earthquakes using statistical anomaly detection  

---

## 📁 Dataset
- Source: [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php)  
- File: **All Earthquakes – Past 30 Days (CSV)**  
- Important columns used:  
  `time`, `latitude`, `longitude`, `depth`, `mag`, `place`, `date`  

---

## 🛠️ Libraries / Technologies Used
- Python 3.x  
- Pandas  
- NumPy  
- SciPy  
- Matplotlib  
- Seaborn  

---

## ⚙ Methodology
1. Load dataset using Pandas  
2. Clean and preprocess data (remove missing values, convert time to datetime, add `date`)  
3. Analyze **daily earthquake frequency**  
4. Plot **magnitude distribution**  
5. Plot **depth vs magnitude scatter plot**  
6. Detect **significant earthquakes** using Z-score  
7. Export cleaned data and significant earthquakes as CSV  

---

## 📊 Visualizations
1. **Daily Earthquake Frequency** – Line plot showing earthquakes per day  
2. **Magnitude Distribution** – Histogram + KDE for magnitude counts  
3. **Depth vs Magnitude** – Scatter plot with magnitude as color  
4. **Significant Earthquakes** – Table and CSV of strongest earthquakes  

---

## 🚀 How to Run
1. Clone or download the repository  
2. Install required libraries:
```bash
pip install pandas numpy scipy matplotlib seaborn
