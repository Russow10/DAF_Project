# Is Earthquake Occurrence Associated with Lunar Phase?

An exploratory statistical study of global M4.5+ earthquakes (`2000-2025`, UTC) using exposure-weighted lunar phase intervals (`USNO`) and seismic catalog records (`USGS`).  
**Course:** Data Analysis for Finance (`221TMT001`)

## Repository Structure

```text
DAF_Project/
├── data/
│   ├── raw/
│   │   ├── usgs/        # 312 monthly USGS M4.5+ CSV extracts (2000-2025)
│   │   └── usno/        # 28 annual USNO Moon phase JSON files (1999-2026)
│   └── processed/
│       ├── cleaned_earthquakes_2000_2025.csv
│       ├── lunar_phase_intervals_1999_2026.csv
│       └── earthquakes_with_lunar_phases_2000_2025.csv
├── notebooks/
│   ├── 01_Data_Collection_and_Audit.ipynb
│   ├── 02_Data_Cleaning_and_Preprocessing.ipynb
│   ├── 03_Phase_Classification_and_Exposure.ipynb
│   ├── 04_Descriptives_and_Dispersion.ipynb
│   ├── 05_ChiSquare_and_Sensitivity.ipynb
│   ├── 06_SignTest_Proportions_and_Kruskal.ipynb
│   └── 07_Final_Summary_and_Report_Export.ipynb
├── results/             # Audit logs and statistical summary CSVs
├── figures/             # Publication PNG charts (fig01 - fig07)
├── report.md            # Full compiled statistical report
└── README.md
```

## Key Findings

- **Sample Size:** `181,600` deduplicated global `M4.5+` earthquakes (`2000-2025` UTC) mapped to `1,288` contiguous midpoint-to-midpoint lunar phase intervals.
- **Exposure-Weighted Goodness-of-Fit:** Baseline $\chi^2 = 27.6607$ ($df = 3$, $p = 4.279e-06$), with negligible effect size **Cohen's $w = 0.01234$**.
- **Nonparametric & Cycle-Level Checks:** Paired synodic-cycle Sign test ($p = 0.7378$) and Kruskal-Wallis tests across phases ($p = 0.9$ for daily rates; $p = 0.7057$ for magnitudes) confirm no meaningful association with lunar phase.

For full tables, methodology, and figures, see [`report.md`](report.md).
