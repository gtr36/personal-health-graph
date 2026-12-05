---
schema_version: "0.4.0"
type: state
created:    # YYYY-MM-DDTHH:MM:SS±HH:MM
updated:    # YYYY-MM-DDTHH:MM:SS±HH:MM
tags: [labs, longitudinal, biomarkers, trends]
---

# Lab History — Consolidated Longitudinal Report

<!--
HOW TO USE THIS FILE:
This is the single most powerful file in your Personal Health Graph for AI analysis. It consolidates
every biomarker from every lab panel you've ever had into one longitudinal table, enabling
trend analysis, flag tracking, and cross-referencing with genetics and supplements.

BUILDING THIS FILE:
Option 1 (AI-assisted): Give all your lab PDFs to an LLM and ask it to extract every biomarker
into the table format below. This is the fastest approach.

Option 2 (Manual): Add rows as you get new results. Each row = one biomarker from one draw date.

UPDATING:
When new lab results come in, add new rows to the appropriate biomarker sections.
Never delete old values — the longitudinal history is the whole point.

TIPS:
- Record each value in the units on the report. Convert only when a fixed, analyte-specific
  factor exists, do it with code, and keep the original value and unit beside it. Never
  convert Lp(a) between mg/dL and nmol/L; track it in the unit the lab reports and note the
  assay.
- The Reference Range column ships blank on purpose. Fill it only from your own report for
  that draw, including any sex-, age-, cycle-phase-, or pregnancy-specific range the report
  gives. Ranges differ between labs and populations, so never flag a value against a range
  from another lab or population. When draws come from different labs, record each draw's
  range in Notes. If a report gives no range, write "not stated."
- Targets are not reference ranges. Any optimal or target value goes in Notes with its
  source, labeled guideline or non-guideline. For example: an Omega-3 Index above 8% is a
  research-proposed target, not a guideline threshold; HOMA-IR has no guideline cutoff, and
  insulin assays differ between labs; hs-CRP risk categories are cardiovascular risk
  categories, not a reference range; and the current Endocrine Society vitamin D guideline
  endorses no specific 25(OH)D target for generally healthy adults. Risk-based goals for
  LDL-C, non-HDL-C, and ApoB come from RISK_ASSESSMENT and the current guideline for your
  region.
- Flag column: H = high, L = low, C = critical as marked by the lab (make sure the ordering
  clinician knows; see skills/SAFETY.md), blank = within the lab's stated range. A value
  with no stated range gets no flag and "not stated" in Notes.
- eGFR is reported in mL/min/1.73 m². Note the equation the lab used (creatinine only, or
  creatinine plus cystatin C). Creatinine-based eGFR can read low with high muscle mass, a
  high-protein diet, or creatine supplements.
- Note the source (provider/lab) for every draw.

VERIFICATION:
Values written by an AI from PDFs, CSVs, or portal exports are UNVERIFIED until checked
against the source document — transcription errors at this step silently poison every
downstream analysis while looking coherent.
- Convention: append ✓ to a value once it has been confirmed against the original document
  (value, unit, reference range, AND draw date), either manually or by a FACT_AUDIT
  foundation-mode pass. Unverified flagged values deserve verification first.
- Every unit conversion should be re-derived from the original, not trusted from memory.
- Resolve INTAKE's "verification needed" items promptly — they are this file's known
  weak points, and MAINTENANCE flags them if they age.
- Log verification passes in the Verification Log at the bottom of this file.
-->

## Draw Dates

<!-- List all draw dates for quick reference -->
| # | Date | Provider | Fasting | Source File |
|---|------|----------|---------|-------------|
| | | | | |

## Metabolic Panel

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| Glucose | | | | mg/dL | | | |
| HbA1c | | | | % | | | |
| Insulin, fasting | | | | µIU/mL | | | |
| HOMA-IR | | | | | | | |
| BUN | | | | mg/dL | | | |
| Creatinine | | | | mg/dL | | | |
| eGFR | | | | mL/min/1.73 m² | | | |
| Sodium | | | | mmol/L | | | |
| Potassium | | | | mmol/L | | | |
| Chloride | | | | mmol/L | | | |
| CO2 | | | | mmol/L | | | |
| Calcium | | | | mg/dL | | | |
| Uric acid | | | | mg/dL | | | |
| ALT | | | | U/L | | | |
| AST | | | | U/L | | | |
| ALP | | | | U/L | | | |
| Bilirubin, total | | | | mg/dL | | | |
| Albumin | | | | g/dL | | | |
| Total protein | | | | g/dL | | | |

## Lipid Panel

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| Total cholesterol | | | | mg/dL | | | |
| LDL-C | | | | mg/dL | | | |
| HDL-C | | | | mg/dL | | | |
| Triglycerides | | | | mg/dL | | | |
| ApoB | | | | mg/dL | | | |
| Lp(a) | | | | nmol/L or mg/dL | | | |
| LDL-P | | | | nmol/L | | | |
| sdLDL-C | | | | mg/dL | | | |
| OxLDL | | | | U/L | | | |
| TC/HDL ratio | | | | | | | |

## Complete Blood Count (CBC)

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| WBC | | | | x10³/µL | | | |
| RBC | | | | x10⁶/µL | | | |
| Hemoglobin | | | | g/dL | | | |
| Hematocrit | | | | % | | | |
| MCV | | | | fL | | | |
| MCH | | | | pg | | | |
| MCHC | | | | g/dL | | | |
| RDW | | | | % | | | |
| Platelets | | | | x10³/µL | | | |
| MPV | | | | fL | | | |

## Iron Panel

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| Iron, serum | | | | µg/dL | | | |
| Ferritin | | | | ng/mL | | | |
| TIBC | | | | µg/dL | | | |
| Transferrin sat | | | | % | | | |

## Thyroid

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| TSH | | | | µIU/mL | | | |
| Free T4 | | | | ng/dL | | | |
| Free T3 | | | | pg/mL | | | |
| TPO antibodies | | | | IU/mL | | | |

## Inflammation

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| hs-CRP | | | | mg/L | | | |
| ESR | | | | mm/hr | | | |
| Homocysteine | | | | µmol/L | | | |
| Fibrinogen | | | | mg/dL | | | |

## Vitamins & Minerals

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| Vitamin D (25-OH) | | | | ng/mL | | | |
| Vitamin B12 | | | | pg/mL | | | |
| Folate | | | | ng/mL | | | |
| Magnesium, RBC | | | | mg/dL | | | |
| Zinc | | | | µg/dL | | | |
| Selenium | | | | µg/L | | | |
| Copper | | | | µg/dL | | | |
| Omega-3 Index | | | | % | | | |
| EPA | | | | % | | | |
| DHA | | | | % | | | |

## Hormones

| Biomarker | [Date 1] | [Date 2] | [Date 3] | Unit | Reference Range | Flag | Notes |
|-----------|----------|----------|----------|------|-----------------|------|-------|
| Testosterone, total | | | | ng/dL | | | |
| Testosterone, free | | | | pg/mL | | | |
| SHBG | | | | nmol/L | | | |
| Estradiol | | | | pg/mL | | | |
| DHEA-S | | | | µg/dL | | | |
| Cortisol, AM | | | | µg/dL | | | |
| IGF-1 | | | | ng/mL | | | |

## Additional Markers
<!-- Add sections for any biomarkers not covered above. -->
<!-- Common additions: heavy metals, allergy panels, tumor markers, autoimmune panels, -->
<!-- coagulation studies, etc. Some marketed panels have no validated clinical use, such as -->
<!-- IgG food sensitivity panels and provoked (post-chelator) urine metal tests. If you -->
<!-- record them, label them non-validated, and change no diet or treatment on them without -->
<!-- a clinician. -->

---

## Annotations

<!--
Use this section to add clinical context to specific results. Link to GENETICS.md for
gene-lab concordances, MEDICATIONS.md and SUPPLEMENTS.md for intervention tracking, and
symptoms/ for symptom correlations. List possible contributors as questions to check, not
as explanations.

Examples (invented values):
- **ALT elevated (58 U/L, Sep 2025):** Isolated; AST, bilirubin, and albumin normal.
  Possible contributors to check: daily cetirizine (see what NIH LiverTox and the drug
  label actually report) and heavy lifting two days before the draw, since strenuous
  exercise raises ALT, AST, and CK for a week or longer.
  Next step: repeat ALT, AST, and CK after at least a week without strenuous exercise, and
  raise it with the clinician if it persists.
  Linked: MEDICATIONS.md (cetirizine entry), journal/ (training log).

- **Transferrin saturation 51% (Sep 2025):** Above the level where current hemochromatosis
  guidelines start evaluation. HFE H63D heterozygosity alone does not explain it.
  Next step: repeat fasting iron studies with ferritin and discuss with the clinician.
  Linked: GENETICS.md (HFE H63D heterozygous), PROFILE.md (no hemochromatosis diagnosis).
-->

## Verification Log

<!--
One entry per verification pass (manual or FACT_AUDIT foundation mode):

### YYYY-MM-DD | [full | flagged rows + sample] | [method and model]
- **Rows verified:** N (✓ applied) against [panel files / raw PDFs]
- **Discrepancies:** [none | per row: biomarker, date, recorded vs source value, resolution]
- **Unverifiable:** [rows with no panel file or raw document behind them]
- **Next verification due:** [after next intake / date]
-->
