# Changelog

## v2026.12.2 (2026-12-15)

- Sample enlarged to 424 rows of 4,712 (9.00 %), drawn by stratum with fixed seed 2612147 (first release: 90 rows). Each channel keeps its own 90 % of the group and its own row identifiers.
- New: `sample.parquet` with the same rows, and aggregates with price statistics computed on all 4,712 rows (cells under 10 rows are left out). The earlier counts and the data dictionary are unchanged.

## v2026.12 (2026-12-08)

- First release: a 90-row sample, counts computed on the full file and the data dictionary.
