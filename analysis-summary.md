# Analysis Summary — Pharmacovigilance Task 4

Companion to `README.md`. Every number in the briefing traces back to this table.

## Overview

| Section | Key | Value | Notes |
|---|---|---|---|
| Overview | Total reports | 8 | One row per case |
| Overview | Distinct drugs | 8 | Each drug appears exactly once |
| Overview | Distinct events | 8 | No event repeats |
| Overview | Time period | Not available | No date or year column in source |
| Overview | Age range | 28–71 years | Mean 52; median 51.5 |
| Overview | Gender split | Female 4 / Male 4 | |
| Overview | Onset range | 1–30 days | Median 8.5 |

## Severity

| Severity | Reports | % | Notes |
|---|---|---|---|
| Mild | 3 | 37.5% | |
| Moderate | 2 | 25.0% | |
| Severe | 2 | 25.0% | |
| Life-Threatening | 1 | 12.5% | Seriousness criterion rather than intensity |

## Outcome

| Outcome (as reported) | Reports | % | Notes |
|---|---|---|---|
| Recovered | 3 | 37.5% | |
| Recovering | 1 | 12.5% | |
| Hospitalized | 3 | 37.5% | Seriousness criterion rather than outcome |
| Not Recovered | 1 | 12.5% | |

## Seriousness

| Measure | Reports | % | Notes |
|---|---|---|---|
| Serious (hospitalisation or life-threatening) | 3 | 37.5% | ADR-9003, ADR-9004, ADR-9007 |
| Life-threatening | 1 | 12.5% | ADR-9007 |
| Fatal | 0 | 0.0% | |

## Reporter type

| Reporter | Reports |
|---|---|
| Physician | 3 |
| Pharmacist | 2 |
| Patient | 2 |
| Oncologist | 1 |

## Signal candidate

| Measure | Value | Notes |
|---|---|---|
| Bleeding cluster | 2 of 8 (25%) | ADR-9007 Warfarin–Uncontrolled Hemorrhage; ADR-9004 Ibuprofen–Gastric Ulcer Bleed |
| Both serious | 2 of 2 | Both hospitalised; 1 life-threatening |
| Formal disproportionality | Not computable | Each drug has n=1 |
| Reporting trend | Not computable | No date or year field in source |
