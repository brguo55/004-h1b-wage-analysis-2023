# H-1B Wages, Cost of Living and Where the Jobs Are, FY2017 to FY2022

Group project for STOR 320 (Introduction to Data Science) at UNC Chapel Hill. Six fiscal years of Department of Labor H-1B application data, adjusted for state taxes and regional prices, then compared with housing costs and tracked over time.

## Questions

1. Where are certified H-1B positions, and what do they pay by state?
2. How does the ranking change once wages are adjusted for state taxes and regional prices?
3. Does adjusted pay keep up with housing costs?
4. Which occupation groups pay the most, and where is each one concentrated?
5. How fast have real wages grown, by occupation group and by state?

## Data

| File | What it is | Source |
|---|---|---|
| `LCA_FY_2017.csv` to `LCA_FY_2022.csv` | Labor Condition Application disclosure data, one per fiscal year, one row per application | U.S. Department of Labor, Office of Foreign Labor Certification |
| `SOC_Title.csv` | Maps each SOC occupation title to its major group | Built from the BLS Standard Occupational Classification |
| `Tax-burden 2022, tax foundation.csv` | Effective state and local tax rate by state | Tax Foundation, 2022 |
| `Regional Price Parities, 2021, bea.csv` | Price level by state, U.S. average = 100 | Bureau of Economic Analysis, 2021 |
| `median_house_price_redfin_2023_sep.csv` | Median sale price by state | Redfin, September 2023. North Dakota and Wyoming from Bankrate |
| `state_abbreviation.csv` | State name to two-letter code | |

The LCA files are large and are not committed. Download them from the OFLC disclosure data page and place them in the repository root. The five lookup files are small and are included.

The LCA files are expected to carry these columns. `Visa_Class`, `Case_Status`, `Wage_Rate_Of_Pay`, `Prevailing_Wage`, `Unit_Of_Pay`, `Full_Time_Position`, `Quarter`, `SOC_Title`, `Job_Title`, `Employer_Name`, `Worksite`.

## Method

Certified H-1B applications only. Wage is the offered rate, or the prevailing wage when no offer is recorded, converted to an hourly figure on a 2,080 hour year. Duplicate applications from the same employer for the same job at the same wage are dropped.

Adjusted wage is take-home pay deflated by the state's price level.

```
adjusted = hourly_wage x (1 - effective tax rate) / (RPP / 100)
```

Wage growth is the slope from regressing log adjusted wage on year within each occupation group or state, across all applications, then exponentiated to give an annualised percentage change.

## Repository layout

```
.
├── h1b_wages.ipynb                              # the analysis, R kernel
├── SOC_Title.csv
├── Tax-burden 2022, tax foundation.csv
├── Regional Price Parities, 2021, bea.csv
├── median_house_price_redfin_2023_sep.csv
├── state_abbreviation.csv
└── LCA_FY_2017.csv ... LCA_FY_2022.csv          # not committed, see Data
```

## Running it

Requires R 4.3 or newer and the IRkernel.

```r
install.packages(c("tidyverse", "gridExtra", "usmap", "RColorBrewer",
                   "ggrepel", "scales", "IRkernel"))
IRkernel::installspec()
```

Open `h1b_wages.ipynb` and select the R kernel. The six LCA files run to several hundred thousand rows each, so the import cell takes a few minutes.

## Caveats

- A certified LCA is an application, not a visa. Employers file more applications than they use and lottery selection comes afterwards, so counts overstate actual H-1B employment.
- Wages lean toward the bottom of any offered range, since the offered rate or prevailing wage is used.
- One year of tax rates (2022) and one year of price parities (2021) are applied to all six fiscal years.
- Growth rates are pooled within a group and do not hold the mix of jobs constant, so a state whose H-1B workforce shifted toward software will show growth that is partly composition.
- Housing cost is a single September 2023 snapshot.

## Credits

STOR 320 Group 6. Add member names here.
