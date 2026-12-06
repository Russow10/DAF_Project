# Is Earthquake Occurrence Associated with Lunar Phase?

**Data Analysis for Finance (`221TMT001`) — M.Tech Financial Engineering Microproject**  
*An exposure-weighted, nonparametric, and spatiotemporally declustered statistical audit of global M4.5+ earthquakes (`2000–2025`, UTC).*

## 1. Research Question

> Do global earthquakes of magnitude 4.5 and above (`M4.5+`, `2000–2025` UTC) occur disproportionately across primary lunar phases (`New Moon`, `First Quarter`, `Full Moon`, `Last Quarter`) when benchmarked against exact astronomical phase exposure time rather than naive equal-count assumptions?

This study evaluates **statistical association rather than physical causation**, pairing an exposure-adjusted null model ($E_i = N \times T_i / T$) with effect-size metrics (Cohen's $w$), spatiotemporal declustering, and cycle-level nonparametric checks.

## 2. Repository Structure

```text
DAF_Project/
├── data/
│   ├── raw/
│   │   ├── usgs/                 # 312 monthly USGS M4.5+ CSV extracts (2000–2025)
│   │   └── usno/                 # 28 annual USNO Moon phase JSON files (1999–2026)
│   └── processed/
│       ├── cleaned_earthquakes_2000_2025.csv
│       ├── lunar_phase_intervals_1999_2026.csv
│       └── earthquakes_with_lunar_phases_2000_2025.csv
├── notebooks/
│   ├── 01_Data_Collection_and_Audit.ipynb       # USGS & USNO pulls + 20k API cap audit
│   ├── 02_Data_Cleaning_and_Preprocessing.ipynb # UTC filter, scope check, deduplication
│   ├── 03_Phase_Classification_and_Exposure.ipynb # Midpoint intervals & binary-search mapping
│   ├── 04_Descriptives_and_Dispersion.ipynb     # Module 1 descriptives, Chebyshev, overdispersion
│   ├── 05_ChiSquare_and_Sensitivity.ipynb       # Exposure-weighted chi2, slices, declustering
│   ├── 06_SignTest_Proportions_and_Kruskal.ipynb # 95% Wilson CIs, Sign test, Kruskal-Wallis
│   └── 07_Final_Summary_and_Report_Export.ipynb # Master synthesis + report.md export
├── results/                      # 17 audit logs and statistical summary CSVs
├── figures/                      # Publication PNG charts (fig01 – fig07)
├── report.md                     # Full compiled statistical report
├── requirements.txt              # Python package dependencies
├── .gitignore
├── LICENSE
└── README.md
```

## 3. Key Findings Summary

Across all primary, declustered, and nonparametric checks, **no meaningful association is found between lunar phase and global M4.5+ earthquake occurrence**. While the raw event-level $\chi^2$ test is statistically significant due to massive sample size ($N = 181,600$) and severe aftershock overdispersion ($\text{Variance}/\text{Mean} = 63.67$), its effect size is negligible ($w = 0.01234$) and significance disappears completely once local aftershocks are removed or cycles are tested independently.

| Statistical Test | Sample Unit | Statistic | $p$-value | Effect / Magnitude |
| :--- | :--- | :--- | :--- | :--- |
| **Exposure-Weighted $\chi^2$ (Baseline M4.5+)** | $N = 181,600$ quakes | $\chi^2 = 27.6607$ ($df=3$) | $4.28 \times 10^{-6}$ | Cohen's $w = 0.01234$ (negligible) |
| **Exposure-Weighted $\chi^2$ (3d, 100 km Declustered)** | $N = 111,127$ mainshocks | $\chi^2 = 3.2674$ ($df=3$) | $0.3522$ | Cohen's $w = 0.00542$ |
| **Exposure-Weighted $\chi^2$ (7d, 100 km Declustered)** | $N = 95,626$ mainshocks | $\chi^2 = 4.4499$ ($df=3$) | $0.2168$ | Cohen's $w = 0.00682$ |
| **Syzygy Proportion $z$-Test (95% Wilson CI)** | $N = 181,600$ quakes | $z = -3.4305$ | $0.000602$ | $\text{diff} = -0.00403$; CI $[0.49368, 0.49827]$ |
| **Paired Sign Test (Syzygy vs. Quadrature)** | $321$ synodic cycles | $k^+ = 157 / 321$ | $0.7378$ | Median diff $= -0.0721$ events/day |
| **Kruskal–Wallis $H$ (Interval Daily Rates)** | $1,288$ phase intervals | $H = 0.5844$ ($df=3$) | $0.9000$ | Equal median rates across 4 phases |
| **Kruskal–Wallis $H$ (Earthquake Magnitudes)** | $N = 181,600$ quakes | $H = 1.3992$ ($df=3$) | $0.7057$ | Equal median magnitudes across 4 phases |

For complete tables, methodology, sensitivity slices, and embedded figures (`fig01`–`fig07`), see [`report.md`](report.md).

## 4. Dataset & Provenance

- **Earthquake Catalog — USGS FDSN Event Web Service:** Collected in 312 monthly UTC windows (`2000-01` through `2025-12`) with `minmagnitude = 4.5` and `eventtype = earthquake`. Peak monthly count was `2,401` (`2011-03`), confirming zero hits on the `20,000`-row API cap. Cleaning retained `181,600` of `181,601` raw records (`0` duplicate IDs; magnitude range `4.50–9.10`).
- **Lunar Ephemeris — USNO Phases of the Moon API:** Collected `1,386` primary lunar phase instants across `1999–2026` UTC to construct `1,288` contiguous midpoint-to-midpoint intervals (`322` per phase) clipped cleanly to `[2000-01-01, 2026-01-01)` UTC, summing to exactly `9,497.000000` exposure days with zero gaps or unmapped events.

## 5. Methodology & Course Alignment (`221TMT001`)

- **Module 1 (Descriptives & Dispersion):** Summary statistics, Chebyshev bounds, skewness/kurtosis, and synodic-cycle overdispersion diagnostics (`Var/Mean = 63.67`).
- **Module 2 (Sampling Distributions & CIs):** Large-sample proportion inference and 95% Wilson confidence intervals benchmarked against exact exposure shares.
- **Module 3 (Hypothesis Testing & Nonparametric Tests):** Exposure-weighted one-sample $\chi^2$ goodness-of-fit, spatiotemporal aftershock declustering (100 km great-circle radius with 3-day and 7-day windows), paired two-sample Sign test across synodic cycles, and $K$-sample Kruskal–Wallis $H$ tests (chosen over parametric one-way ANOVA due to heavy right-skew and overdispersion).

## 6. Reproducibility & Setup

```bash
git clone https://github.com/Russow10/DAF_Project.git
cd DAF_Project
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Run notebooks sequentially from `notebooks/01_Data_Collection_and_Audit.ipynb` through `notebooks/07_Final_Summary_and_Report_Export.ipynb` (Note: `data/processed/` and `results/` are already included, so notebooks `04`–`07` can be re-executed directly without re-querying the USGS/USNO APIs).

## License

This project is released under the [MIT License](https://www.google.com/search?q=LICENSE).
