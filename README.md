# Spain community summary

## Open and edit

`left_electoral_analysis.xlsx` is the **only workbook** in this deliverable. It contains **one worksheet** (`Community_Summary`) and **one Excel table** (`CommunitySummaryTable`).

The layout is the transpose of the uploaded example: **communities are rows** and variables are columns. There are **19 community/city rows and 12 columns**. The instruction banner is in rows 1–4, the filterable header is row 6, and editable data are in rows 7–25. The first column and header are frozen, and the table has filters.

## Columns included

- **Four left/y election results:** April 2019, November 2019, July 2023, and provisional 2026. Values are left vote as a percentage of valid votes in each community.
- **Four derived election changes:** April 2019→July 2023, November 2019→July 2023, July 2023→provisional 2026, and November 2019→provisional 2026. Each is **end value minus start value**, in percentage points (pp).
- **Core inflation:** intentionally blank and marked **data needed**.
- **IPV house prices:** intentionally blank and marked **data needed**.
- **Net migration 2021:** total migration balance in people, using 2021S1 + 2021S2. This is the latest complete year in the supplied source.

The four elections are the ones already supplied and validated for this project. The example's `Elección 2018` label was treated as a typo; there is no 2018 general-election series in the supplied data.

## Left/y definition

Left/y includes PSOE and its socialist labels, SUMAR/PODEMOS, Más País, Compromís, and explicit coalition labels containing those named allies. In provisional 2026, `COMPROMIS-EUPV-PODEM-ERPV` and `NC-BC, PODEMOS, IU, SUMAR` are counted as left because they explicitly include those allies; their component votes cannot be separated from the published list totals.

Per the latest request, the workbook no longer includes right/others outcomes, housing tenure, general CPI, housing-related CPI, inequality, a national row, or the previous long-format table.

## Data still needed

- **Underlying/core inflation by autonomous community**, with the desired period and unit.
- **Actual IPV house-price index by autonomous community**, with the desired period and base. The uploaded `79541.xlsx` contains IPV **weights**, not the index.
- If migration analysis must extend beyond 2021, a newer complete migration series is also needed. The supplied source ends at **2022S1**, and 2022 is only partial.

No general-CPI or housing-CPI proxy has been substituted for core inflation or IPV. Blank cells mean **unavailable/data needed, not zero**; no values are fabricated or backfilled.

## Validation

- Exactly one worksheet and one Excel table; 19 community rows and 12 columns.
- Every output cell passed read-back comparison with its calculated value.
- All four derived changes were independently checked as end minus start.
- Core-inflation and IPV cells are blank; net-migration values are complete 2021 community totals.
- No `Nacional` row is present.
- XLSX ZIP integrity passed. SHA-256: `90cc476b0222c2c6d8ad5fb4775d3275476ba5e43e7a5002a082253634a43fed`.
