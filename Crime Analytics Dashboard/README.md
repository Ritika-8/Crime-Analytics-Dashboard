# Crime Analytics Dashboard

## Project Overview
This project presents a **Crime Analytics Dashboard** developed as part of an academic submission. The dashboard provides an interactive and visual analysis of crime trends across London boroughs using structured datasets and web-based visualisation techniques.

The project focuses on understanding:
- Long-term crime trends
- Borough-level crime distribution
- Crime subtype patterns over time

This repository is designed to clearly present analytical outputs, datasets, and visualisations without exposing large or sensitive raw data.

---

## Project Objectives

The dashboard answers the following analytical questions:

### 1. How has crime evolved in London over time?
Analyzes annual crime trends to identify increases or declines across different years.

### 2. What is the average per-capita crime rate across London boroughs?
Normalizes crime counts by population to enable fair borough-level comparisons.

### 3. How have crime subtypes changed across high-crime boroughs?
Examines the most frequent crime categories in the top 10 boroughs and their trends over time.

---

## Folder Structure

```
Ritika_Final_Submission/
│
├── Data/
│   ├── Q1.csv                          # Annual crime data
│   ├── Q2.csv                          # Per-capita crime data
│   ├── London_Borough_Population.csv  # Population data
│
├── Ritika final submission/
│   ├── avg_crime_per_borough.csv
│   ├── borough_subtypes_all_years.csv
│   ├── top_10_boroughs_summary.csv
│   ├── heatmap_data.csv
│   ├── index.html                     # Main dashboard page
│   ├── drilldown.html                 # Detailed view
│   ├── script.js                      # Interactive logic
│   ├── style.css                      # Styling
│
├── Ritika Bajaj DV.pdf                 # Visualisation documentation
├── README.md
```

---

## Data Description

### Input Datasets

- **Q1.csv** – Annual crime counts by borough
- **Q2.csv** – Per capita crime statistics
- **London_Borough_Population.csv** – Population reference data
- **avg_crime_per_borough.csv** – Aggregated averages
- **borough_subtypes_all_years.csv** – Crime subtype breakdowns

All datasets are preprocessed and cleaned prior to visualization.

---

## Dashboard Features

- Interactive charts and tables
- Borough-level comparison
- Crime trend visualization over time
- Drill-down functionality for deeper insights

The dashboard is fully client-side and requires no backend services.

---

## How to Run the Dashboard

1. Download or clone this repository
2. Open the folder `Ritika final submission`
3. Double-click on `index.html`
4. The dashboard will open in your default web browser

No additional setup is required.

---

## Tools and Technologies Used

- HTML5
- CSS3
- JavaScript
- Microsoft Excel (data preparation)

---

## Key Insights

- Crime trends vary significantly across boroughs
- Certain boroughs consistently show higher crime density
- Per-capita normalization provides more accurate comparisons

---

## Limitations

- Static datasets (no real-time updates)
- Analysis limited to available historical data
- No predictive modeling included

---

## Future Enhancements

- Add predictive crime forecasting
- Integrate live data APIs
- Enhance accessibility and interactivity

---

## Author

**Ritika Bajaj**  
MSc Data Science

---

## License

This project is intended for academic and educational use only.

