[README.md](https://github.com/user-attachments/files/35615282/README.md)# Energy-Demand Forecasting for Argentina

**Course:** Energy Systems Modeling  
**Exercise topic:** Econometrics  
**Author:** Mohammad Mehdi Malekian  
**Software:** Stata and Microsoft Excel

## Project overview

This coursework examines the relationship between Argentina's energy consumption and selected
macroeconomic variables. The analysis uses annual data beginning in 1970 and studies the
relationship between logged energy consumption (`ln_EC`), logged GDP (`ln_GDP`), logged oil
prices (`ln_OilP`), logged population (`ln_population`), logged imports (`ln_IMP`), and logged
exports (`ln_EXP`).

The report discusses the economic disruptions around the 1989 and 2002 GDP collapses and
presents descriptive trends, correlation analysis, regression estimates, time-series diagnostics,
an ARDL model, and long-term forecast comparisons.

## Repository structure

```text
Argentina-Energy-Demand-Forecasting/
├── README.md
├── Code/
│   └── HW4_MALEKIAN.do
├── Data/
│   ├── HW4_MALEKIAN.dta
│   ├── HW4_MALEKIAN_Workbook.xlsx
│   ├── hw4_Workbook_Alternate.xlsx
│   └── HWW4_MALEKIAN_Alternate.dta
└── Report/
    └── HW4_MALEKIAN_Report.pdf
```

The alternate Excel workbook and alternate Stata dataset were supplied separately. They are
retained as alternate copies; compare them with the main files before choosing which one to use.
The original supplied files have not been edited.

## Variables

The Stata do-file creates the following natural-log variables:

| Variable | Description in the project |
|---|---|
| `ln_EC` | Natural logarithm of energy consumption (`EC`) |
| `ln_GDP` | Natural logarithm of GDP (`GDP`) |
| `ln_OilP` | Natural logarithm of oil price (`OilP`) |
| `ln_population` | Natural logarithm of population (`population`) |
| `ln_IMP` | Natural logarithm of imports (`IMP`) |
| `ln_EXP` | Natural logarithm of exports (`EXP`) |

The Excel workbook also contains `IMP%` and `EXP%` columns. The do-file uses the `IMP` and
`EXP` variables in the Stata dataset when creating the logged series.

## Methodology and workflow

The submitted Stata do-file follows this sequence:

1. Declare the annual time variable with `tsset year`.
2. Generate natural logarithms of energy consumption, oil prices, population, imports, exports,
   and GDP.
3. Plot the logged series and calculate pairwise correlations with significance levels.
4. Estimate an OLS regression of `ln_EC` on `ln_GDP`, `ln_OilP`, and `ln_EXP`.
5. Run the heteroskedasticity and Durbin–Watson tests, followed by a Prais–Winsten AR(1)
   regression as an autocorrelation correction exercise.
6. Apply Augmented Dickey–Fuller (ADF) tests to the logged series and test the residuals from
   the long-run regression for a unit root.
7. First-difference the logged energy-consumption, GDP, and export series and apply ADF tests
   to the differenced variables.
8. Estimate ARDL specifications with a maximum lag order of one, including an error-correction
   representation and a bounds test.
9. Run the Breusch–Godfrey serial-correlation test and the heteroskedasticity test.

## Main results reported in the coursework

The report presents the following OLS and ARDL comparison:

| Indicator | OLS | ARDL |
|---|---:|---:|
| R-squared | 0.9506 | 0.9887 |
| Root MSE | 0.0733 | 0.0347 |
| F-statistic | 326.83 | 1075.96 |
| Number of observations | 55 | 54 |

The report also gives the OLS long-run specification as:

```text
ln(EC) = -6.995 + 0.277 ln(GDP) + 0.206 ln(EXP)
```

For the ARDL discussion, the report presents a dynamic specification with lagged energy
consumption, current and lagged GDP, and current exports. It reports short-run and long-run
elasticity interpretations for GDP and exports.

## Forecasting exercise

The Excel workbook contains forecast-related calculations and a comparison of the OLS and
ARDL energy-consumption projections. The report's forecast discussion extends to **2048** and
states that the ARDL projection is slightly higher than the OLS projection over the forecast
period.

The report also describes an adjusted export-growth scenario based on an export target of
USD 30 billion by 2030, continued growth through 2040, and a subsequent slowdown. These are
scenario assumptions described in the coursework, not guaranteed outcomes.

## Important interpretation note

The report records that the ARDL bounds test in Section 3.3 is rejected at the selected
critical-value comparison, but proceeds with the subsequent analysis by assuming the results
are usable for the exercise. This qualification should be kept in mind when interpreting the
reported ARDL estimates and forecasts; the reported fit statistics alone do not establish that
the model's long-run relationship is valid.

## How to run

1. Open Stata.
2. Set the working directory to the folder containing the project data.
3. Open `Code/HW4_MALEKIAN.do`.
4. Ensure the dataset loaded in Stata contains the variables referenced by the do-file
   (`year`, `EC`, `OilP`, `population`, `IMP`, `EXP`, and `GDP`).
5. Run the do-file from top to bottom.

The do-file includes `ssc install ardl` to install the user-written ARDL command if it is not
already available in the Stata installation.

## Source files

The PDF in `Report/` is the submitted coursework report. The `.do`, `.dta`, and `.xlsx` files
are the accompanying Stata code, dataset, and Excel workbooks. Descriptions and numerical
results in this README are transcribed from those project materials.

