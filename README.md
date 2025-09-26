# Dose-Response Curve Analysis for SKF96365

## Project Objective

This project analyzes experimental plate reader data to determine the dose-response relationship and calculate the IC50 value for the compound SKF96365. The analysis involves data cleaning, normalization, aggregation, and fitting a four-parameter logistic (4PL) model to the data. 

---

## Data Source


The dataset was obtained from the supplementary materials of the following scientific publication. Proper citation is essential for acknowledging the original work.

-   **Paper Title:** Side-by-side comparison of published small molecule inhibitors against thapsigargin-induced store-operated Ca2+ entry in HEK293 cells.
-   **Authors:** Norman K, Hemmings KE, Shawer H, Appleby HL, Burnett AJ, et al.
-   **Journal:** PLoS ONE 19(1): e0296065 (Published: 2024).
-   **DOI Link:** [https://doi.org/10.1371/journal.pone.0296065](https://doi.org/10.1371/journal.pone.0296065)

The specific data file used in this analysis is `pone.0296065.s021.xlsx`.

---

## Repository Structure

The project is organized into the following directories and files:

dose-response-analysis/
├── data/
│   └── raw/
│       └── pone.0296065.s021.xlsx
├── results/
│   ├── figures/
│   │   └── SKF96365_Dose_Response_Curve_Final.png
│   └── stats/
│       ├── SKF96365_aggregated_data.csv
│       └── SKF96365_fit_summary.csv
├── analysis.ipynb
├── requirements.txt
└── README.md
