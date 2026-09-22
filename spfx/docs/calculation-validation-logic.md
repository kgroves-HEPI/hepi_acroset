# Calculation and validation logic

Current build: `1.0.0.1` (2026-09-22). Source: `src/features/acrosetForm/config/runtimeConfig.ts`, `validation/`, and `calculation/compute.ts`.

## Measurement entry

Two sets are selected by default. One-set mode requires only Set 1. Each active set requires two non-negative measurements per torque row. Pair differences must not exceed 0.010 in or 0.25 mm. Row averages must stay equal or decrease as torque rows advance. Display precision is three decimals for Imperial and two for Metric.

## Retainer check

Measured thickness remains required. Delta is measured thickness minus the selected model's nominal retainer thickness.

| Delta (in) | Display | Submission behavior |
| --- | --- | --- |
| -0.010 through +0.010 | Good | Allowed |
| -0.030 through below -0.010 | Warning; double-check measurement | Allowed |
| Below -0.030 | Error; check entry and reusability criteria | Allowed for undersized retainer |
| Above +0.010 | Error | Blocked |

Metric retainer thresholds are the inch values multiplied by 25.4. These differ from the independently configured measurement-pair tolerance.

## Regression and selection

1. Average each measurement pair and subtract measured retainer thickness.
2. If there are at least five points, omit the first two and the final point from regression. Input validation still covers all rows.
3. Fit torque (ft-lb) against corrected measurement displacement. Shim thickness is the x-intercept minus lookup preload.
4. Require R² >= 0.95, average absolute torque error <= 5 ft-lb, and maximum absolute torque error <= 10 ft-lb.
5. In one-set mode, accept Set 1 only; Set 2 and Combined are marked `Not entered`.
6. In two-set mode, rank passing candidates by lowest maximum error, then lowest average error, then highest R², with Combined preferred on a tie.

A failed calculation produces no shim recommendation. The submission flow still attempts to save its CSVs and list record for review. Displayed result tolerance is ±0.001 in or ±0.03 mm.
