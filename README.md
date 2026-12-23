# India CPI Inflation, 2013 to August 2026

An Excel analysis of India's consumer price index (base 2024 = 100). It covers national inflation since 2013, the 12 spending categories, 358 items and 36 states and union territories. The workbook loads four CSV files with Power Query, cleans them, computes every result with live formulas, tests the data and the guide's numbers, and ends in an interactive dashboard. A one-page memo sums up what drove inflation in the last 12 months.

![Dashboard overview: headline, rural and urban inflation, and the monthly trend since 2014](images/dashboard-overview.png)

## Deliverables

| File | What it is |
|---|---|
| [`CPI_Inflation_Analysis.xlsx`](CPI_Inflation_Analysis.xlsx) | The workbook: Raw → Clean → Calc → Pivots → Tests → Dashboard |
| [`CPI_Memo.pdf`](CPI_Memo.pdf) | One-page memo: *What drove inflation in the last 12 months?* |
| [`data/`](data) | The four source CSV files the workbook refreshes from |
| [`PROJECT_GUIDE.md`](PROJECT_GUIDE.md) | The project brief: questions, cleaning steps, tests and expected numbers |
| [`DATA_PROFILE.md`](DATA_PROFILE.md) | Column-by-column profile of the four CSV files |

## Key findings

- **Headline inflation is 4.82% in August 2026**, back inside the RBI's 2% to 6% band and close to the 4% target. Rural is 5.23% and urban 4.31%.
- **It has risen every month since the low of 0.04% in October 2025**, which was below the 2% floor. A year earlier, in August 2025, it was 2.01%.
- **Food, transport and restaurants did most of the rising.** From January to August 2026, food went from 2.1% to 5.7% (onion +48%, garlic +44%, ginger +74%), transport from 0.1% to 4.6% and restaurants from 2.9% to 8.4%.
- **Gold and silver keep "Personal care & misc." far above the rest**, at 15.2%. Silver jewellery is up 107% and gold jewellery 36%. Health (1.3%) and recreation (1.7%) are the lowest.
- **Only 2 of 36 states are above 6%:** Telangana (6.3%) and Dadra-Daman (6.2%). Mizoram (2.4%), Delhi (2.6%) and Meghalaya (2.7%) are the lowest.
- **Rural and urban move together** (r = 0.86). Since 2014 rural has run only 0.14 points higher on average, which is not a real difference (paired t-test, p = 0.09).
- **2020 to 2022 was a high-inflation period:** 6.2% on average against 3.7% in 2017 to 2019 (t-test, p < 0.001).
- **Food prices swing about 3 times as much as other prices.** The median item's standard deviation is 1.49 points against 0.47 (Levene test, p = 5E-09).

## Dashboard

Pick a sector (Combined, Rural, Urban) and a month to update the category, item and state charts. The Category buttons filter the top-10 items, and the State buttons, which list all 36 states and union territories, filter the state chart. Click the picture to see it at full size.

![Full dashboard: cards, trend, yearly averages, categories, top items, states and the rural-urban gap](images/dashboard.png)

## How the pipeline works

```mermaid
flowchart LR
    A["data/<br>4 CSV files"] --> B["Raw<br>Power Query loads<br>national, categories,<br>states, items"]
    B --> C["Clean<br>real dates, short names,<br>fixed state names,<br>6% and 2% flags, ranks"]
    C --> D["Calc<br>live formulas:<br>headline numbers,<br>year table, tests"]
    C --> E["Pivots<br>category, state,<br>top items, by year"]
    D --> F["Tests<br>15 data checks,<br>4 statistical tests,<br>43 guide numbers"]
    D --> G["Dashboard<br>6 cards, 6 charts,<br>4 sets of buttons"]
    E --> G
    G --> H["CPI_Memo.pdf"]
```

| Sheet | What happens there |
|---|---|
| **Raw** | Power Query loads the four CSV files from the `data` folder. The comment line at the top of each file is skipped. |
| **Clean** | `national_clean` (164 months) and `breakdown` (10,020 rows of categories, items and states) with real dates, the period as `yyyy-mm`, short category names, fixed state names (for example *NCT of Delhi* → *Delhi*), the above-6% flag and the rankings for the latest month. |
| **Calc** | Every number the dashboard and memo use, as formulas: the latest month, the peak and the low, the year-by-year table, inflation recomputed from the index, the rankings and the four statistical tests. The settings in B6 to B9 (6% band, 2% band, 4% target, data folder) can be changed. |
| **Pivots** | The pivot tables behind the dashboard charts and buttons. |
| **Tests** | Checks that the data loaded completely and cleanly, the statistical tests, and every number in the project guide against the workbook. |
| **Dashboard** | The cards, charts and buttons shown above. |

## Quality checks

The Tests sheet shows **15 of 15 data checks passed and 43 of 43 guide numbers matched**, all as live formulas. The workbook has no formula errors, and the results are the same after a full refresh from the CSV files.

![Tests sheet: data checks and statistical tests](images/quality-checks.png)

Things the data shows that are worth knowing:

- Published and recomputed inflation differ by up to 0.17 points. MoSPI computes the rate from its unrounded linked series, so a recompute from 2-decimal index values is close but not exact.
- There are 2,140 state rows, not 2,160, because Chandigarh has no rural series.
- Category and item rates start in January 2026, because 2025 is the first year of the 2024-base series. The 96 blank state rates are all in 2025 (Arunachal Pradesh, Ladakh and Dadra-Daman).

## The memo

<a href="CPI_Memo.pdf"><img src="images/memo.png" width="620" alt="One-page memo: what drove inflation in the last 12 months"></a>

Click the page to open the PDF.

## How to open and use the workbook

1. Download `CPI_Inflation_Analysis.xlsx` and the `data` folder, and keep them together:
   ```
   CPI_Inflation_Analysis.xlsx
   data/
       cpi-national.csv
       cpi-categories.csv
       cpi-states.csv
       cpi-items.csv
   ```
2. Open the workbook in Excel 2019 or later on Windows. Every result is already calculated, so you can read it straight away.
3. On the **Dashboard**, click the Sector, Month, Category and State buttons. Hold Ctrl to pick more than one.
4. To reload the data, choose **Data → Refresh All**. Allow the data connection if Excel asks. The queries, pivots, charts and tests all update, and the Tests sheet shows whether everything still passes.
5. To change the inflation band or the target, edit Calc B6 to B8. To read the CSV files from another folder, change Calc B9.

The workbook uses only functions that Excel 2019 has (INDEX/MATCH, AVERAGEIFS, COUNTIFS, MAXIFS, T.TEST), and the rankings are done in Power Query, so it does not need Microsoft 365.

## Repository layout

```
.
├── CPI_Inflation_Analysis.xlsx   workbook
├── CPI_Memo.pdf                  one-page memo
├── data/                         source CSV files
├── images/                       screenshots used in this README
├── PROJECT_GUIDE.md              project brief
├── DATA_PROFILE.md               column profile
└── LICENSE
```

## Data source

Ministry of Statistics and Programme Implementation (MoSPI), consumer price index, base 2024 = 100, via IndiaInflation.com. National series from January 2013, categories, items and states from January 2025, to August 2026.

Analysis and workbook by KyRo7777.
