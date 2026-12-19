# Python-group-project

## Workbooks

- `merged_workbook.xlsx` preserves all original uploads in one stacked worksheet with source labels.
- `spain_electoral_analysis.xlsx` contains normalized electoral, survey, and socioeconomic tables for filtering, pivot tables, and exploratory analysis.

## Start with the analysis workbook

1. Read `LEEME` for definitions, methodology, and limitations.
2. Use `Resultados_Comunidad` for official party results by year and autonomous community. It includes both 2019 general elections and clearly labeled provisional 2026 results.
3. Use `Socioeconomico_Anual` for annual predictors with aggregation and completeness fields.
4. Use `Analysis_Ready` for exact year/community outcome–predictor pairs.
5. Use `Correlaciones` for exploratory pooled and within-election associations, including sample sizes and adjusted q-values.
6. Use `Provisional_2026` for the separate descriptive 2026 view; it is not included in the correlation sample.

The workbook also includes detailed socioeconomic and survey tables, sample figures, voting by survey segment, January–February 2025 comparisons, party mappings, and source notes.

## Method and limitations

- Joins use exact year and autonomous community. Incomplete predictor years are excluded from `Analysis_Ready`.
- Migration semesters are summed; monthly CPI values are averaged, except year-to-date metrics, which use the latest observed month.
- Duplicate source representations are flagged and excluded from annual and correlation tables.
- CERA rows are subsets of ordinary electoral totals and are not added again.
- January/February 2025 survey files are national cross-tabulations, not official results, and have no autonomous-community field.
- Provisional 2026 results are kept separate from final results through 2023.
- Correlations are ecological and observational. They show associations, not causal impact.

## Verification

- All 14 workbook sheets passed read-back row-count and value-fingerprint checks.
- All 57,802 numeric survey response cells matched the source workbooks.
- The two independent 2023 sources matched for every community/party vote total, turnout, electorate, valid votes, null votes, and blank votes.
- XLSX archive integrity passed.
