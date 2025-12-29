# Data Folder – Crime Analytics Dashboard

## Overview
This folder contains the datasets used for the **Crime Analytics Dashboard** project. The data supports exploratory analysis and visualization of crime trends across London boroughs.

Due to **GitHub file size limitations (25 MB)** and data handling best practices, **some large datasets are not uploaded directly** to this repository. Instead, this folder documents the structure, purpose, and usage of each dataset.

---

## Data Contents

```
Data/
│
├── Q1.csv
├── Q2.csv
├── London_Borough_Population_Cleaned_2018_2022.csv
```

---

## Dataset Descriptions

### 1. Q1.csv
**Description:**
Contains annual crime data used to analyze overall crime trends in London.

**Purpose:**
- Used to answer Question 1:
  *"How has the total number of crimes in London evolved between 2015 and 2025?"*

---

### 2. Q2.csv
**Description:**
Contains crime data aligned with population figures to calculate **per capita crime rates**.

**Purpose:**
- Used to answer Question 2:
  *"What is the average per capita crime rate across London boroughs?"*

---

### 3. London_Borough_Population_Cleaned_2018_2022.csv
**Description:**
Cleaned population data for London boroughs between 2018–2022.

**Purpose:**
- Used to normalize crime data
- Enables fair borough-level comparison

---

## File Size Notice

Some datasets may exceed GitHub’s 25MB upload limit. If a file is missing:

- It is intentionally excluded to comply with GitHub limits
- The dataset can be regenerated using the original public data sources

---

## Data Sources

All datasets were derived from publicly available London crime and population data.

Sources include:
- UK Open Data portals
- London Metropolitan Police public datasets

---

## Usage Notes

- All CSV files are pre-cleaned and formatted
- Files are directly compatible with the dashboard’s HTML and JavaScript components
- No preprocessing is required before use

---

## Disclaimer

This data is used solely for academic and educational purposes.

---

## Author

**Ritika Bajaj**  
MSc Data Science

