# 5100 final project: data centers & commercial electricity demand

DSAN 5100 final project. RQ: do states with more data center growth have faster growth in commercial electricity demand, and how will Virginia's demand and prices change in the future?

two parts:
- cross-state part = hypothesis tests, state is the unit (51 rows, 50 states + DC)
- Virginia part = monthly time series + forecasts

all cleaning is in `data_cleaning.qmd`. run it top to bottom and it spits out the two clean files.

---

## folders

- `Data/raw/` = original downloads, don't edit these
- `Data/clean/` = cleaned/merged files the analysis uses
- `data_cleaning.qmd` = all the cleaning + merging

---

## raw datasets

### sales_revenue.xlsx (EIA-861M)
- source: https://www.eia.gov/electricity/data/eia861m/
- monthly retail electricity sales/revenue by state + sector, Jan 2010 to Aug 2026
- we only keep commercial sector cols (cols 9-12 in the sheet)
- vars we use: year, month, state (2-letter code), com_revenue (thousand $), com_sales (MWh), com_price (cents/kWh)
- heads up: top 3 rows are headers, and there are footnote rows at the bottom that read in as NA year. also has Puerto Rico rows, we drop those
- "price" is really avg revenue per kWh, EIA doesn't collect actual rates
- 2026 months are preliminary

### CPIAUCSL.csv (FRED)
- source: https://fred.stlouisfed.org/series/CPIAUCSL
- monthly CPI, 1947 to 2026
- vars: observation_date, CPIAUCSL
- used to adjust prices for inflation (everything in 2025 dollars)
- heads up: Oct 2025 is missing (BLS never published it bc of the gov shutdown). we filled it with the avg of Sep and Nov 2025

### epri_dc_share_2023.csv (EPRI)
- source: EPRI "Powering Intelligence" (May 2024), Table A1. https://www.epri.com/research/products/3002028905
- pulled straight from the PDF, 44 states
- vars: state (full name), dc_share_2023 (% of the state's electricity used by data centers in 2023, so 25.59 = 25.59%)
- states not in EPRI's table (AK, AR, DE, MS, VT, WV, DC) get set to 0
- only one year, so we use it as a label/intensity measure, not a time series
- note: EPRI's 2030 projections use the same growth rate for every state, so they're useless for "capacity growth". that's why we use the 2023 share instead

### state_cooling_2019/2025.csv + state_heating_2019/2025.csv (NOAA)
- source: NOAA Climate at a Glance, statewide mapping. https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/
- annual (12-month, ending Dec) cooling + heating degree days by state
- vars we use: Name (full state name), Value
- only covers the 48 contiguous states, so AK, HI, DC are NA
- has a few metadata lines at the top, the import function skips them

### va_cooling.csv + va_heating.csv (NOAA)
- source: NOAA Climate at a Glance, statewide time series, Virginia, 1-month
- monthly CDD/HDD for Virginia, 1895 to 2026
- vars: Date (like 201006 = June 2010), Value
- same metadata lines at the top

---

## cleaning steps (in order)

1. EIA: drop footnote rows (NA year), keep 50 states + DC only, make a first-of-month date col
2. state lookup table: 2-letter code + full name + census region (built-in R state lists, DC added by hand as South). needed bc EIA uses codes and EPRI/NOAA use names
3. CPI: rename cols, fill Oct 2025, make an annual avg version, save the 2025 avg as the base year
4. EPRI: left_join onto the 51-state lookup by name, missing states = 0
5. climate (state): join the 4 files by state name, compute cdd_change + hdd_change (2025 minus 2019)
6. EIA annual: filter to 2019 + 2025, sum sales + revenue per state per year. annual price = revenue / sales * 100 (cents/kWh), so heavy months count more. checked every state has 12 months
7. inflation: real_price = price * CPI_2025 / CPI_that_year
8. pivot wider to 1 row per state, compute sales_growth + price_growth (% change 2019 to 2025)
9. final state table: lookup + EPRI + growth + climate. added dc_heavy (Yes if share >= 5%, 12 states) and high_growth (Yes if sales growth > median, 25 states)
10. Virginia: filter EIA to VA from Jan 2010, join monthly CPI + VA CDD/HDD by date, compute real_price. checked no gaps, no NAs
11. save both clean files

---

## clean datasets

### Data/clean/state_level.csv (51 rows, 18 cols)
for the hypothesis tests (paired t-test, two-sample t-test, ANOVA by region, chi-square, bootstrap CI for correlation)
- state, state_name, region (census region, R calls Midwest "North Central")
- dc_share_2023
- sales_2019, sales_2025 (MWh, annual commercial)
- real_price_2019, real_price_2025 (cents/kWh, 2025 $)
- sales_growth, price_growth (% change 2019 to 2025)
- cdd_2019, cdd_2025, hdd_2019, hdd_2025, cdd_change, hdd_change (NA for AK, HI, DC)
- dc_heavy, high_growth (Yes/No)
- heads up: region, dc_heavy, high_growth come back as text when you read the csv, convert them to factors before ANOVA/chi-square

### Data/clean/va_monthly.csv (200 rows, 7 cols)
for the Virginia time series + forecasts, Jan 2010 to Aug 2026
- date, sales (MWh), price (cents/kWh, nominal), cpi, cdd, hdd, real_price (cents/kWh, 2025 $)

---

## known limitations
- EPRI share is just a 2023 snapshot, so it misses states that started building after 2023 (IN, OH). probably makes our results conservative
- ND and WY growth is partly crypto mining, not just data centers
- some big data centers get billed as industrial, not commercial
- climate controls missing for AK, HI, DC
