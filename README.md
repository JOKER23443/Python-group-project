# Community-level electoral and socioeconomic changes

## Deliverable

`left_electoral_analysis.xlsx` contains **one worksheet** (`Community_Changes`) and **one Excel table** (`CommunityChangesTable`). The table has **836 data rows and 14 columns**:

- 19 autonomous communities/cities, including Ceuta and Melilla;
- four electoral comparisons;
- three electoral outcomes and eight socioeconomic predictors per comparison.

There is **no `Nacional` row**. National totals were used only to validate the community aggregation. The earlier raw, multi-sheet, and broad-left workbooks are not part of this deliverable.

## How to read the table

Each row represents one **community × comparison × variable**. Use the table filters to select a community, comparison, role, or variable.

| Column | Meaning |
|---|---|
| `Role` | `y` is the left electoral outcome; `right` and `others` are the other electoral outcomes; `predictor` identifies socioeconomic data. |
| `Start value` / `End value` | The value at the beginning and end of the comparison. |
| `Change` | **End value minus start value**. Electoral changes are percentage points (pp); predictor units are stated in `Unit`. |
| `Latest complete period` / `Latest complete value` | The latest fully observed period for that predictor. This can be earlier than the election comparison end date. These columns are blank for electoral rows. |
| `Coverage / notes` | Source limitations, partial periods, bloc definitions, and whether a change could be calculated. |

The four comparisons are:

1. April 2019 → July 2023
2. November 2019 → July 2023
3. July 2023 → provisional 2026
4. November 2019 → provisional 2026

Both 2019 general elections are retained as separate baselines. **2026 is provisional.** Positive electoral changes mean an increased vote share; negative changes mean a decreased vote share.

## Electoral outcome definitions

All electoral values are **votes as a percentage of valid votes in that community**, not seat shares. The classifications are analytical groupings, not official electoral categories.

- **Left / `y`:** PSOE and its socialist labels, plus SUMAR/PODEMOS, Más País, Compromís, and explicit coalition labels containing those named allies. In provisional 2026, the mixed lists `COMPROMIS-EUPV-PODEM-ERPV` and `NC-BC, PODEMOS, IU, SUMAR` are counted as left because they explicitly include those allies; their component votes cannot be separated from the published list totals.
- **Right:** PP, VOX, Ciudadanos/Cs, SALF, UPN/NA+, PP-FORO, and explicit related right-wing coalition labels. This includes `UPN-PP` in provisional 2026.
- **Others:** pro-independence parties and explicit related labels, including ERC, **Junts/JxCat**, EH Bildu, BNG, CUP-PR, standalone ERPV, PDeCAT-E-CiU, and Front Republicà. Junts is therefore included in `others`, not in the left outcome.
- Regional or unclear parties such as EAJ-PNV, Coalición Canaria, FA, and unclear fronts are not silently added to any of these three blocs. The mixed-coalition exception above is stated explicitly rather than hidden in a broad-left total.

## Socioeconomic predictors

| Predictor | What is included | Coverage and transformation |
|---|---|---|
| Home ownership (%) | Housing tenure: ownership share | Annual values through 2025. This is **not a house-price series**. |
| Market rent (%) | Housing tenure: market-rent share | Annual values through 2025. This is **not a house-price series**. |
| General CPI index (not core) | All-items general CPI index from `IPC.xlsx` | Monthly source data through 2025M12; annual values are averages of the 12 monthly observations. **Not underlying/core inflation.** |
| General CPI annual % (not core) | All-items general CPI annual variation | Annual average of the monthly year-on-year rates through 2025. **Not underlying/core inflation.** |
| Housing-related CPI index (not house prices) | CPI group 04: housing, water, electricity, gas, and other fuels | Monthly source data through 2026M11; annual values are averages of observed months. 2026 uses **11 months and is flagged partial**. This is **not a house-price index**. |
| Housing-related CPI annual % (not house prices) | Annual variation for CPI group 04 | Same coverage and partial-2026 warning as the housing-related CPI index. |
| Net migration (people) | Total migration balance | Semester values are summed. The source ends at **2022S1**; 2022 has only one observed semester and is not complete. The latest complete year is **2021**. |
| Inequality (S80/S20) | Income inequality ratio | Annual values through 2025; changes are in ratio points. |

For monthly CPI series, a complete year requires 12 observed months. For migration, a complete year requires both semesters. Partial values are never presented as complete in the `Latest complete` columns. Missing election-aligned values and changes remain **blank**; no values are fabricated or backfilled. In particular, migration changes for the four election comparisons are unavailable because the source does not cover their 2023 or 2026 end points.

**Still needed for the exact requested analysis:** an actual house-price index by autonomous community and an underlying/core inflation series by autonomous community. The included general CPI and housing-related CPI are explicitly labeled proxies/limitations, not substitutes presented as those missing series.

## Validation

- Exactly one worksheet and one Excel table; 836 data rows and 14 columns.
- Every output cell passed read-back comparison with its calculated value.
- All output rows are community-level; no national row is present.
- For every election, community votes, seats, and valid votes reconcile to the national source totals for each classified bloc. Detailed provisional-PDF party rows were also reconciled before classification.
- Duplicate uploaded series and CERA subset rows were not double-counted.
- XLSX ZIP integrity passed. SHA-256: `92e4e0db78aa289d72ea9740d8de7080acd5c6f66c4052363d872a369023c167`.
