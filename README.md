# Pharmacovigilance Task 4 — Safety Signal Review Capstone

**Track:** Pharmacovigilance
**Source dataset:** `adverse_drug_reactions_sample.csv` (8 case reports, ADR-9001 to ADR-9008)

> **Training only:** all products, people, and cases here are fictional. This is
> not medical advice and must not be used for real safety reporting. No causal
> claim is made in this document.

## What this submission contains

| File | Purpose |
|---|---|
| `README.md` | Signal-review briefing |
| `analysis-summary.csv` | Computed summary behind every number here |
| `adverse_drug_reactions_sample.csv` | Original source, unchanged |

## 1. Dataset overview

- **Structure:** case-level (one row per individual report), 8 rows
- **Columns:** ReportID, PatientAge, PatientGender, SuspectedDrug, Indication, AdverseReaction, ReactionOnsetDays, Severity, Outcome, ReporterType
- **Drugs:** 8 distinct — Amoxicillin, Atorvastatin, Ciprofloxacin, Ibuprofen, Lisinopril, Metformin, Warfarin, Paclitaxel
- **Events:** 8 distinct — no event repeats
- **Total reports:** 8
- **Not available:** date/year of report, dose, route, concomitant medications, country/region, medical history

### Critical structural observation

**Each drug appears exactly once and each event appears exactly once.** Therefore no drug–event pair occurs more than once, and formal disproportionality analysis (PRR, ROR, BCPNN) cannot be computed: every drug's proportion for any event is either 100% or 0%. This review is therefore a **descriptive case-series summary with one candidate pattern**, not a statistical signal-detection exercise.

### Data-quality issues in the source

1. **No date or year field** — a reporting trend over time cannot be computed. This is stated as a limitation rather than substituted with an invented trend.
2. **`Outcome` conflates outcome with seriousness** — "Hospitalized" is a seriousness criterion, not an outcome. Treated here as a seriousness indicator.
3. **`Severity` includes "Life-Threatening"** — this is a seriousness criterion, not an intensity grade. Recorded as supplied but flagged.
4. **No dose, route, concomitant medications, country, or medical history** — confounding by comedication and by region cannot be assessed.

## 2. Descriptive summary

### 2.1 Case-level table

| ReportID | Drug | Indication | Event | Onset (d) | Severity | Outcome | Serious? | Reporter |
|---|---|---|---|---|---|---|---|---|
| ADR-9001 | Amoxicillin | Bacterial Infection | Skin Rash & Hives | 2 | Mild | Recovered | No | Pharmacist |
| ADR-9002 | Atorvastatin | Hyperlipidemia | Severe Muscle Myalgia | 14 | Moderate | Recovering | No | Physician |
| ADR-9003 | Ciprofloxacin | UTI | Tendonitis | 7 | Severe | Hospitalized | Yes — hospitalisation | Physician |
| ADR-9004 | Ibuprofen | Headache | Gastric Ulcer Bleed | 5 | Severe | Hospitalized | Yes — hospitalisation | Patient |
| ADR-9005 | Lisinopril | Hypertension | Persistent Dry Cough | 21 | Mild | Recovered | No | Pharmacist |
| ADR-9006 | Metformin | Diabetes | Nausea & Diarrhea | 1 | Mild | Recovered | No | Patient |
| ADR-9007 | Warfarin | Atrial Fibrillation | Uncontrolled Hemorrhage | 10 | Life-Threatening | Hospitalized | Yes — hospitalisation + life-threatening | Physician |
| ADR-9008 | Paclitaxel | Chemotherapy | Peripheral Neuropathy | 30 | Moderate | Not Recovered | No (no seriousness criterion stated) | Oncologist |

### 2.2 Severity distribution

| Severity | Reports | % |
|---|---|---|
| Mild | 3 | 37.5% |
| Moderate | 2 | 25.0% |
| Severe | 2 | 25.0% |
| Life-Threatening | 1 | 12.5% |

### 2.3 Outcome distribution

| Outcome (as reported) | Reports | % |
|---|---|---|
| Recovered | 3 | 37.5% |
| Recovering | 1 | 12.5% |
| Hospitalized | 3 | 37.5% |
| Not Recovered | 1 | 12.5% |

### 2.4 Seriousness

| Measure | Value |
|---|---|
| Serious cases (hospitalisation or life-threatening) | 3 of 8 (37.5%) — ADR-9003, ADR-9004, ADR-9007 |
| Life-threatening | 1 of 8 (12.5%) — ADR-9007 |
| Fatal | 0 |

### 2.5 Reporter type

| Reporter | Reports |
|---|---|
| Physician | 3 |
| Pharmacist | 2 |
| Patient | 2 |
| Oncologist | 1 |

### 2.6 Onset and demographics

| Measure | Value |
|---|---|
| Onset range | 1–30 days |
| Onset median | 8.5 days |
| Age range | 28–71 years |
| Age mean / median | 52 / 51.5 years |
| Sex | 4 Female, 4 Male |

### 2.7 Reporting trend

**Cannot be computed.** The source contains no date or year field. No trend is reported or inferred.

## 3. Signal identification

**Candidate pattern:** haemorrhagic events (bleeding cluster)

| ReportID | Drug | Class | Event | Onset | Seriousness |
|---|---|---|---|---|---|
| ADR-9007 | Warfarin | Anticoagulant | Uncontrolled Hemorrhage | 10 d | Life-threatening, hospitalised |
| ADR-9004 | Ibuprofen | NSAID | Gastric Ulcer Bleed | 5 d | Severe, hospitalised |

**Why this pair:** it is the only pattern in the dataset that spans more than one case. Two of eight reports (25%) are serious haemorrhagic events, both resulting in hospitalisation, one life-threatening.

**Important qualification:** these are two different drugs with two different mechanisms (anticoagulation vs NSAID-mediated gastrointestinal injury). This is therefore a **class-level pattern**, not a single drug–event disproportionality signal. No formal disproportionality statistic is computable because each drug appears only once.

**Secondary observation, not pursued:** ADR-9003 (Ciprofloxacin → Tendonitis) is consistent with the known fluoroquinolone class effect, but a single case cannot constitute a signal and it is recorded here for completeness only.

## 4. Alternative explanations

The haemorrhagic cluster does **not** establish that either drug caused the event.

1. **Known pharmacological class effects.** Warfarin is an anticoagulant and bleeding is its principal known risk; NSAIDs are associated with gastrointestinal ulceration and bleeding. Both events are consistent with established class effects and would not be "new" findings.
2. **Confounding by indication.** The warfarin patient has atrial fibrillation, a population with baseline bleeding risk and often comorbid disease. The ibuprofen patient reported headache and may have used the NSAID repeatedly without gastroprotection; this cannot be confirmed without dose and duration data.
3. **Age confounding.** The warfarin case is 68 years old, the ibuprofen case 28 — so age is not a shared driver here, but the small number of cases prevents any stratified assessment.
4. **Reporting bias.** Serious events such as haemorrhage and hospitalisation are preferentially reported, while mild events are under-reported. The observed 37.5% serious proportion is therefore likely an overestimate of the true rate.
5. **Chance and small numbers.** Two events out of eight cases, with no denominator (number of patients exposed), cannot support any statistical inference. A single additional report would materially change every proportion.
6. **Data quality.** The dataset conflates outcome with seriousness, provides no date field, and provides no concomitant-medication data. Co-prescription of an NSAID with an anticoagulant — a well-known interaction risk — cannot be assessed.

## 5. Follow-up evidence needed

1. **Case-level review** of ADR-9004 and ADR-9007: dose, duration, INR where relevant, endoscopy findings, concomitant medications, comorbidity.
2. **Literature review** of anticoagulant-associated haemorrhage and NSAID-associated gastrointestinal bleeding — both are extensively documented.
3. **Comparison with other databases** (FAERS, EudraVigilance, VigiBase) to see whether the pattern is replicated at scale.
4. **Denominator data** — how many patients were exposed to each drug in the reporting population.
5. **Label review** — confirm whether bleeding is already a labelled risk for both products (it is expected to be).
6. **Formal disproportionality analysis** on a larger dataset, with adjustment for age, sex, indication, and concomitant medications.

## 6. Risk-minimization questions

Framed as questions, not recommendations:

- Are current labels adequate regarding bleeding risk for these products?
- Should co-prescription of an NSAID with an anticoagulant trigger an automatic review or alert?
- Is additional monitoring warranted in older patients or those with gastrointestinal risk factors?
- What threshold of case volume or severity would trigger a formal regulatory review?

No regulatory action is proposed on the basis of this review.

## 7. Balanced conclusion

Two of eight reports (25%) in this synthetic case series describe serious haemorrhagic events — uncontrolled haemorrhage with warfarin and gastric ulcer bleed with ibuprofen — both resulting in hospitalisation, one life-threatening. Because each drug appears only once, no formal disproportionality analysis is possible, and this pattern is **hypothesis-generating only**. It does not establish that either drug caused the event. Both events are consistent with well-established pharmacological class effects, and confounding by indication, reporting bias, chance from very small numbers, and data-quality limitations all remain plausible alternative explanations. Confirmation would require case-level review, denominator data, literature and label assessment, comparison with larger databases, and ideally a formal epidemiological study. No regulatory action is proposed.

## 8. Limitations

1. The dataset is **synthetic** and unsuitable for real safety decision-making.
2. **n = 8, each drug once, each event once** — no disproportionality statistic is computable.
3. **No date/year field** — reporting trends cannot be assessed.
4. **No dose, route, concomitant medications, country, or medical history** — key confounders cannot be evaluated.
5. **Outcome and severity columns conflate outcome with seriousness criteria.**
6. No denominator (exposed population) is available.
7. **No causality assessment** is possible from aggregate or case-series data of this size.

## 9. Files

- `analysis-summary.csv` — computed summary behind every number in this briefing
- `adverse_drug_reactions_sample.csv` — original source, unchanged
