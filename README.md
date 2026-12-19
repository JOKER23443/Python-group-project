# Cross-year left electoral analysis

## Deliverable

`left_electoral_analysis.xlsx` contains **one worksheet** (`Left_Changes`) and **one Excel table** (`LeftChangesTable`) with **20 rows and 17 columns**. Each row is an autonomous community, plus a `Nacional` reference row. The earlier multi-sheet and raw-data workbooks were removed from this branch to keep only the relevant analysis.

## What y means

The electoral outcome is the **broad-left vote share of valid votes**, not seats. The table shows that vote share for four elections and then calculates **y as cross-year change in percentage points (pp)**:

- April 2019 → July 2023
- November 2019 → July 2023
- July 2023 → provisional 2026
- November 2019 → provisional 2026

Both 2019 general elections remain visible as separate baselines. Positive values mean the left vote share increased; negative values mean it decreased.

The broad-left classification is analytical, not official. It includes PSOE and its regional socialist labels; SUMAR/PODEMOS, Más País, Compromís and related coalitions; ERC, EH Bildu and BNG; and explicitly identified left regional parties and fronts such as CUP-PR, Geroa Bai, Nueva Canarias, Adelante Andalucía, En Marea, Frente Amplio/FA, Ara-Més/Aramés, AxSÍ, ERPV, El Pi and related labels. The 2026 FA total is aligned with its regional front labels. Minor or unclear labels are not included unless they can be reconciled with the source totals.

## National result

| Election | Broad-left vote share |
|---|---:|
| April 2019 | 49.85% |
| November 2019 | 49.75% |
| July 2023 | 48.56% |
| Provisional 2026 | 43.72% |

The corresponding national changes are **−1.29 pp** from April 2019 to 2023, **−1.19 pp** from November 2019 to 2023, **−4.84 pp** from 2023 to provisional 2026, and **−6.03 pp** from November 2019 to provisional 2026.

## Predictor changes

The table emphasizes changes rather than raw predictor levels:

- Home ownership, market rent, inequality and housing CPI: November 2019 → July 2023.
- Housing CPI index and annual CPI change: July 2023 → provisional 2026.

Migration is not shown as a change because 2023 and 2026 values are unavailable. Home ownership, rent and inequality changes to 2026 are also left blank because exact 2026 values are unavailable. Provisional 2026 CPI uses **11 observed months**. No missing values are backfilled.

## Verification

- Exactly one worksheet and one Excel table.
- 20 community rows and 17 columns.
- Every output cell passed read-back comparison with the calculated value.
- National left votes, seats and valid votes reconcile with the sum of community rows for every election.
- Changes are calculated as **end value minus start value**.
