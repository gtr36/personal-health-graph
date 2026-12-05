# Imaging & Scans — Integration Guide

## What goes here
Results from any medical imaging or body composition testing: DEXA scans, MRI, CT, ultrasound, X-rays, coronary calcium scoring (CAC), whole-body MRI, retinal imaging, etc.

## How to structure an imaging result file

Name the file by type and date: `dexa_2026-01-15.md`, `cac_score_2025-11-20.md`, `whole_body_mri_2026-03-08.md`

```markdown
---
schema_version: "0.4.0"
type: integration
tier: summary
source: "[Provider / Facility]"
scan_date: YYYY-MM-DD
scan_type: DEXA | MRI | CT | ultrasound | X-ray | CAC | retinal | other
tags: [imaging, scan-type, YYYY-MM]
---

# [Scan Type] — [Facility], [Date]

## Scan Info
- **Type:** [DEXA, MRI, CT, CAC, full-body MRI, retinal scan, etc.]
- **Facility:** [Name and location]
- **Ordering provider:** [If applicable]
- **Reason:** [Screening, follow-up, symptom investigation, baseline]
- **Source file:** raw/imaging/[filename].pdf

## Results

### [Category — e.g., Body Composition (DEXA)]
<!-- Structure depends on scan type. Examples below. -->

#### DEXA Scan
| Metric | Value | Prior | Change |
|--------|-------|-------|--------|
| Total body fat % | | | |
| Lean mass (lbs) | | | |
| Visceral fat (g) | | | |
| Android/Gynoid ratio | | | |

<!-- Bone density: one row per site, each value exactly as printed on the report. Under the current ISCD official positions, bone density is classified from a dedicated DXA of the lumbar spine, total hip, or femoral neck (or the one-third radius in some cases), not from whole-body values on a body-composition scan. ISCD uses T-scores for postmenopausal women and men 50 and older, and Z-scores, not T-scores, for women before menopause and men under 50. -->
| Site | BMD (g/cm²) | T-score | Z-score | Prior BMD | Change |
|------|-------------|---------|---------|-----------|--------|
| Lumbar spine | | | | | |
| Total hip | | | | | |
| Femoral neck | | | | | |
| Whole body (not used for diagnosis) | | | | | |

#### Coronary Calcium Score (CAC)
- **Agatston score:**
- **Percentile for age/sex:**
- **Clinical interpretation:**

#### MRI / CT / Ultrasound
- **Area scanned:**
- **Findings:** [Radiologist's summary]
- **Incidental findings:** [If any]
- **Recommendations:** [Follow-up imaging, referrals, etc.]

## Linked Files
- PROFILE.md → relevant conditions
- integrations/labs/ → related lab work
- DOCTOR_QS.md → follow-up questions

## Notes
<!-- Context: symptoms at time of scan, reason for ordering, comparison to prior imaging -->
```

## How to get your data

### DEXA scan providers (DexaFit, BodySpec, etc.)
1. Request your full report (not just the summary card)
2. Most providers email a PDF — store in `raw/imaging/`

### Whole-body MRI screening services
1. Download the full radiology report from the service's portal, not just the summary
2. Store it in `raw/imaging/`
3. Read "Scans without symptoms" below before acting on anything in it

### Hospital / clinic imaging (Epic MyChart, etc.)
1. Navigate to Imaging Results in your patient portal
2. Download the radiology report
3. For DICOM images, request a CD or digital transfer
4. Store reports in `raw/imaging/`

### Coronary Calcium Scoring
1. Get the report from the ordering cardiologist or imaging center
2. The key number is the Agatston score. Capture it prominently, with the scan date and, if the report gives one, the age- and sex-matched percentile (RISK_ASSESSMENT uses the score and the percentile)

## Scans without symptoms: read this first

The American College of Radiology has stated there is not enough evidence to recommend whole-body MRI for people without symptoms, risk factors, or a relevant family history, and radiology bodies in Canada and in Australia and New Zealand also advise against it outside defined high-risk groups. Most people scanned have at least one finding; most findings are harmless but can lead to further tests. When you record one of these reports:
- Record the radiologist's report as written, including the exact wording of each finding.
- Treat incidental findings as questions for a clinician (add them to DOCTOR_QS.md), not as diagnoses.
- Never present a clear scan as ruling out disease.
- Whole-body MRI has established uses in some inherited cancer predisposition syndromes; that surveillance is ordered and interpreted by a specialist.

## Notes
- Imaging results often require radiologist interpretation. Always capture both the raw measurements and the radiologist's clinical interpretation.
- For serial monitoring (e.g., annual DEXA), include prior values in the table so trends are immediately visible.
- Store actual DICOM images in `raw/imaging/` if you have them — they can be useful for second opinions.
