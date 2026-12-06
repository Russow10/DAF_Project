# Is Earthquake Occurrence Associated with Lunar Phase?

**An Exploratory Statistical Study of Global M4.5+ Earthquakes (2000-2025)**  
**Course:** Data Analysis for Finance (`221TMT001`)

## 1. Executive Summary

This study investigates whether global earthquake occurrence (`M4.5+`, `2000-01-01` to `2025-12-31` UTC) is statistically associated with primary lunar phases (`New Moon`, `First Quarter`, `Full Moon`, `Last Quarter`). Rather than assuming equal 25% phase durations, each earthquake is assigned to exact midpoint-to-midpoint lunar phase intervals derived from U.S. Naval Observatory (USNO) primary phase instants (`1999-2026`), and expected counts are weighted by exact phase exposure durations ($E_i = N \times T_i / T$).

Across all primary and sensitivity analyses—including exposure-weighted $\chi^2$ goodness-of-fit, 3-day and 7-day spatiotemporal declustering (100 km radius), 95% Wilson proportion confidence intervals, paired synodic-cycle Sign tests, and Kruskal-Wallis tests—**no meaningful association is found between lunar phase and global M4.5+ earthquake occurrence**. Effect sizes remain negligible across every subset (baseline Cohen's $w = 0.01234$), demonstrating that large-sample count fluctuations are dominated by aftershock clustering rather than lunar tidal forcing.

## 2. Data Sources and Audit Pipeline

1. **Earthquake Catalog (USGS FDSN Event Web Service):** Pulled in 312 monthly UTC windows (`2000_01` through `2025_12`) with `minmagnitude = 4.5` and `eventtype = earthquake`. Peak monthly volume was `2,401` events (`2011_03`), well below the `20,000`-row API cap.
2. **Lunar Phase Ephemeris (USNO Phases of the Moon API):** Pulled annual primary lunar phase timestamps for `1999-2026` (`1,386` instants) so boundary intervals around `2000-01-01` and `2025-12-31` clip cleanly with zero gaps.

### Cleaning Audit Log

| step | rows_remaining | rows_removed |
| --- | --- | --- |
| 01_merged_monthly_csvs | 181601 | 0 |
| 02_valid_utc_window_2000_2025 | 181601 | 0 |
| 03_event_type_mag45_and_nonnull_core | 181600 | 1 |
| 04_deduplicate_by_event_id | 181600 | 0 |

## 3. Descriptive Statistics and Dispersion (Module 1)

### Continuous Variables (Magnitude and Depth)

| variable | n | mean | sd | cv | median | iqr | skewness | excess_kurtosis |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| magnitude_mw_mb | 181600 | 4.8288 | 0.3856 | 0.0798 | 4.7000 | 0.4000 | 2.2576 | 7.7612 |
| depth_km | 181600 | 64.0992 | 112.0425 | 1.7480 | 30.0000 | 46.9600 | 3.4267 | 11.9510 |

### Synodic-Cycle Over-Dispersion Check

Because major mainshocks trigger dense aftershock sequences within the same synodic cycle, cycle-level earthquake counts exhibit substantial over-dispersion ($\text{Variance} / \text{Mean} > 1$), violating naive Poisson variance assumptions and motivating cycle-level nonparametric and declustered sensitivity checks.

| metric | n_cycles | mean | variance | var_to_mean_ratio | max_cycle_count |
| --- | --- | --- | --- | --- | --- |
| cycle_total_quakes | 323 | 562.229 | 35795.395 | 63.667 | 2350 |
| cycle_count_new_moon | 323 | 138.269 | 2399.769 | 17.356 | 390 |
| cycle_count_first_quarter | 323 | 143.034 | 9142.797 | 63.920 | 1397 |
| cycle_count_full_moon | 323 | 140.582 | 4656.424 | 33.122 | 636 |
| cycle_count_last_quarter | 323 | 140.344 | 3641.077 | 25.944 | 657 |

![Annual M4.5+ Earthquakes](figures/fig01_annual_earthquake_counts.png)

![Magnitude and Depth Distributions](figures/fig03_mag_depth_distributions.png)

## 4. Exposure-Weighted Phase Distribution and Chi-Square Tests

### Baseline Phase Exposure and Residuals (`M4.5+`, 2000-2025)

| phase | observed | expected | exposure_share | diff_obs_exp | pct_diff | std_residual |
| --- | --- | --- | --- | --- | --- | --- |
| New Moon | 44661 | 45489.9390 | 0.2505 | -828.9390 | -1.8222 | -3.8866 |
| First Quarter | 46200 | 45451.1974 | 0.2503 | 748.8026 | 1.6475 | 3.5123 |
| Full Moon | 45408 | 45310.0145 | 0.2495 | 97.9855 | 0.2163 | 0.4603 |
| Last Quarter | 45331 | 45348.8491 | 0.2497 | -17.8491 | -0.0394 | -0.0838 |

![Daily Rate by Lunar Phase](figures/fig02_phase_daily_rate.png)

![Baseline Standardized Residuals](figures/fig04_baseline_standardized_residuals.png)

### Magnitude, Depth, and Declustering Sensitivity

| slice | n_earthquakes | chi2_stat | p_value | cohens_w | max_abs_std_resid |
| --- | --- | --- | --- | --- | --- |
| baseline_m45_all | 181600 | 27.66067 | 0.00000 | 0.01234 | 3.88656 |
| mag_m50_plus | 46463 | 15.41897 | 0.00149 | 0.01822 | 2.94542 |
| mag_m55_plus | 12848 | 3.86212 | 0.27674 | 0.01734 | 1.34690 |
| mag_m60_plus | 3874 | 2.39855 | 0.49391 | 0.02488 | 1.17660 |
| shallow_depth_le_70km | 143587 | 28.83923 | 0.00000 | 0.01417 | 3.79155 |
| deep_depth_gt_70km | 38013 | 4.84043 | 0.18386 | 0.01128 | 1.65920 |
| declustered_3d | 111127 | 3.26736 | 0.35221 | 0.00542 | 1.36783 |
| declustered_7d | 95626 | 4.44995 | 0.21680 | 0.00682 | 1.66789 |

![Sensitivity Cohen's w](figures/fig05_sensitivity_cohens_w.png)

## 5. Proportion Confidence Intervals, Paired Sign Test, and Kruskal-Wallis (Modules 2 & 3)

### 95% Wilson Confidence Intervals for Phase Proportions

| category | observed_count | observed_prop | exposure_expected_prop | diff_prop | ci95_low | ci95_high | null_inside_ci95 | p_value_two_sided |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| New Moon | 44661 | 0.24593 | 0.25050 | -0.00456 | 0.24396 | 0.24792 | False | 0.00001 |
| First Quarter | 46200 | 0.25441 | 0.25028 | 0.00412 | 0.25241 | 0.25641 | False | 0.00005 |
| Full Moon | 45408 | 0.25004 | 0.24950 | 0.00054 | 0.24806 | 0.25204 | True | 0.59517 |
| Last Quarter | 45331 | 0.24962 | 0.24972 | -0.00010 | 0.24763 | 0.25162 | True | 0.92291 |
| Syzygy (New + Full) | 90069 | 0.49597 | 0.50000 | -0.00403 | 0.49368 | 0.49827 | False | 0.00060 |

![Proportion 95% CIs vs Exposure](figures/fig06_proportion_ci95_vs_exposure.png)

### Paired Sign Test (Syzygy vs. Quadrature Across Complete Synodic Cycles)

| complete_synodic_cycles | cycles_syzygy_gt_quadrature | cycles_syzygy_lt_quadrature | ties | effective_n | share_syzygy_gt_quadrature | median_diff_rate_per_day | sign_test_p_value |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 321 | 157 | 164 | 0 | 321 | 0.4891 | -0.0721 | 0.7378 |

### Kruskal-Wallis Nonparametric Tests Across Lunar Phases

| test_target | groups | total_observations | kruskal_H | df | p_value |
| --- | --- | --- | --- | --- | --- |
| interval_events_per_day | 4 | 1288 | 0.5844 | 3 | 0.9000 |
| earthquake_magnitude | 4 | 181600 | 1.3992 | 3 | 0.7057 |

| phase | n_intervals | median_rate | iqr_rate |
| --- | --- | --- | --- |
| New Moon | 322 | 17.5661 | 5.3251 |
| First Quarter | 322 | 17.6073 | 5.9660 |
| Full Moon | 322 | 17.3398 | 5.4812 |
| Last Quarter | 322 | 17.8453 | 5.6197 |

![Kruskal-Wallis Interval Daily Rates](figures/fig07_kruskal_interval_rates_boxplot.png)

## 6. Consolidated Hypothesis Test Synthesis

| test_name | sample_unit | statistic | p_value | effect_or_magnitude |
| --- | --- | --- | --- | --- |
| Exposure-Weighted Chi-Square (Baseline M4.5+) | N = 181,600 earthquakes | chi2 = 27.6607 (df=3) | 0.0000 | Cohen's w = 0.01234 |
| Exposure-Weighted Chi-Square (7-Day, 100 km Declustered) | N = 95,626 mainshocks | chi2 = 4.4499 (df=3) | 0.2168 | Cohen's w = 0.00682 |
| Syzygy Proportion vs. Exposure Share (95% CI) | N = 181,600 earthquakes | z = -3.4305 | 0.0006 | diff = -0.00403 (95% CI: [0.49368, 0.49827]) |
| Paired Sign Test (Syzygy vs. Quadrature Rate) | 321 complete synodic cycles | k+ = 157 / 321 | 0.7378 | median diff = -0.0721 events/day |
| Kruskal-Wallis Test (Interval Daily Rates) | 1,288 phase intervals | H = 0.5844 (df=3) | 0.9000 | Nonparametric median rate equality across 4 phases |
| Kruskal-Wallis Test (Earthquake Magnitudes) | N = 181,600 earthquakes | H = 1.3992 (df=3) | 0.7057 | Nonparametric magnitude equality across 4 phases |

## 7. Conclusion and Methodological Takeaways

1. **No Practical Lunar Phase Effect:** Observed earthquake counts across `New Moon`, `First Quarter`, `Full Moon`, and `Last Quarter` track their exact astronomical exposure durations ($T_i / T$) within fractions of a percent, with negligible Cohen's $w$ effect sizes across all magnitude and depth cuts.
2. **Importance of Exposure Weighting & Declustering:** Elliptical lunar orbit variations cause primary phase intervals to differ slightly in cumulative duration, making exposure-weighted expected counts ($E_i = N T_i / T$) essential. Furthermore, aftershock clustering inflates raw $\chi^2$ statistics at large sample sizes ($N > 180,000$), underscoring why effect sizes, spatiotemporal declustering, and cycle-level nonparametric tests are critical to avoid false-positive claims.
