# Global Terrorism Analysis (1970 - 2020)

An end-to-end data analysis project that explores **50 years of global terrorism** using the Global Terrorism Database (GTD). The project covers data wrangling in Python and interactive dashboard visualization in Tableau.

> **209,706 incidents | 204 countries | 479K killed | 586K wounded**

![Dashboard](Dashboard.png)

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Data Wrangling](#data-wrangling)
- [Dashboard](#dashboard)
- [Key Findings](#key-findings)
- [Getting Started](#getting-started)
- [Tools & Technologies](#tools--technologies)

---

## Overview

This project analyzes the Global Terrorism Database to uncover patterns, trends, and insights about terrorist activities worldwide from 1970 to 2020. The workflow consists of:

1. **Data Understanding & Wrangling** — Loading, exploring, cleaning, and transforming the raw dataset using Python (Pandas, Matplotlib, Seaborn) in a Jupyter Notebook.
2. **Dashboard Visualization** — Building an interactive Tableau dashboard to present findings visually.

---

## Dataset

**Source:** [Global Terrorism Database (GTD)](https://www.start.umd.edu/gtd/) — START Consortium, University of Maryland

- **Raw file:** `globalterrorismdb_0522dist.xlsx` (~98 MB, 209K+ rows, 133 columns)
- **Cleaned file:** `GTD_Cleaned_For_Tableau.csv` (~46 MB, 209K rows, 21 columns)

> The data files are not included in the repository due to their size. See [Getting Started](#getting-started) for instructions on obtaining the dataset.

---

## Project Structure

```
Global-Terrorism-Tableau/
│
├── GTD_Data_Understanding_and_Wrangling.ipynb   # Data wrangling & EDA notebook
├── Global Terrorism.twb                         # Tableau workbook
├── Dashboard.png                                # Dashboard screenshot
├── .gitignore
└── README.md
```

---

## Data Wrangling

The Jupyter notebook performs the following steps:

| Step | Action | Detail |
|------|--------|--------|
| Column Selection | 133 → 21 columns | Removed 112 sparse/secondary columns |
| Column Renaming | Coded → Readable | e.g., `iyear` → `Year`, `nkill` → `Killed` |
| Null Handling | Fill / Impute | Killed/Wounded → 0, City/Province → "Unknown" |
| Type Correction | Ensured consistency | Integer flags, proper date column |
| Duplicate Check | Verified uniqueness | No duplicate Event IDs found |
| Feature: Total_Casualties | Killed + Wounded | Single impact metric |
| Feature: Decade | Year binning | Enables decade-level aggregation |
| Feature: Date | Proper datetime | Combines Year/Month/Day |
| Feature: Severity | 5-level classification | No Casualties → Severe (100+) |

---

## Dashboard

The Tableau dashboard provides an interactive view of global terrorism patterns through multiple visualizations:

- **Terror Timeline** — Incident trends by region over time (1970–2020)
- **Attacks by Region** — Treemap showing regional distribution of attacks
- **Severity Distribution** — Breakdown of incidents by casualty level
- **Attack Types** — Comparison of bombing, armed assault, assassination, etc.
- **Deadliest Groups** — Top terrorist organizations ranked by fatalities
- **Casualties Over Time** — Temporal trend of people killed per year

---

## Key Findings

1. **Terrorism peaked in 2014** with ~17,000 incidents, driven largely by ISIL and Boko Haram
2. **Middle East & North Africa** leads with ~58,000 incidents (28% of all events)
3. **Iraq** is the single most affected country with 27,521 incidents
4. **Bombing/Explosion** is the dominant attack type, accounting for 47% of all attacks
5. **Taliban** has the most recorded incidents among named groups (11,982)
6. **~88% of attacks are successful**, but success rates vary significantly by type
7. **Suicide attacks** account for only ~3% of incidents but cause disproportionate casualties
8. **Over 1 million total casualties** (479K killed + 586K wounded) across 50 years

---

## Getting Started

### Prerequisites

- **Python 3.8+** with the following packages:
  - `pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`
- **Tableau Desktop** or **Tableau Public** (free)

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Dineth0627/Global-Terrorism-Tableau.git
   cd Global-Terrorism-Tableau
   ```

2. **Download the dataset:**
   - Visit the [GTD website](https://www.start.umd.edu/gtd/) and request access to the database
   - Download `globalterrorismdb_0522dist.xlsx` and place it in the project root

3. **Run the notebook:**
   ```bash
   jupyter notebook GTD_Data_Understanding_and_Wrangling.ipynb
   ```
   This will generate `GTD_Cleaned_For_Tableau.csv`.

4. **Open the Tableau workbook:**
   - Open `Global Terrorism.twb` in Tableau
   - When prompted, point the data source to the generated `GTD_Cleaned_For_Tableau.csv`

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python | Data wrangling and EDA |
| Pandas | Data manipulation and cleaning |
| Matplotlib & Seaborn | Exploratory visualizations |
| Jupyter Notebook | Interactive analysis environment |
| Tableau | Dashboard and interactive visualization |
