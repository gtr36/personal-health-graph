---
schema_version: "0.4.0"
type: skill
name: Baseline Report
description: First-run comprehensive assessment. Establishes personal baselines, identifies data gaps, and creates a prioritized roadmap for health optimization.
reads:
  - reports/baseline_report_*.md (prior baselines, for tracking trajectory)
  - PROFILE.md
  - MEDICATIONS.md
  - LABS_HISTORY.md
  - GENETICS.md
  - SUPPLEMENTS.md
  - PROTOCOLS.md
  - DOCTOR_QS.md (to avoid duplicating queued questions)
  - integrations/labs/*.md
  - integrations/genetics/*.md
  - integrations/wearable_daily/*.md
  - integrations/healthkit/*.md
  - integrations/microbiome/*.md
  - integrations/imaging/*.md
  - integrations/assessments/*.md
  - integrations/cycle/*.md
  - integrations/vitals/*.md
  - integrations/cgm/*.md
  - integrations/nutrition/*.md
  - symptoms/*.md
  - journal/*.md
  - EXPENSES.md
writes:
  - DOCTOR_QS.md (questions for clinicians raised by the report)
  - GENETICS.md (only to record a result as "not reviewed at the user's request")
default_range: all available data
output_format: baseline assessment with gap analysis and 90-day roadmap
saves_to: reports/baseline_report_YYYY-MM-DD.md (also .docx or .pdf)
---

# Skill: Baseline Report

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Generate a comprehensive "state of the union" assessment when a user first sets up their Personal Health Graph or when they want a fresh starting point. Unlike ongoing analysis skills (Symptom Analysis, Pattern Detection), this skill is designed for the moment when you're looking at your data for the first time as a complete picture and asking: "Where do I stand, what's missing, and what should I do next?"

## When to use
- First time populating your Personal Health Graph with data
- Starting a new health optimization phase
- Annual reset / comprehensive review
- After a major life change (new diagnosis, significant weight change, medication change, lifestyle shift)

## Instructions for LLM

Compute every baseline, average, range, count, and completeness score with code when you can run it, and note in the Data Sources appendix which numbers were computed. If you cannot run code, say so and show the arithmetic so a reader can check it.

### Step 1: Data census
Before any analysis, inventory everything that exists and everything that's missing. This is the most important step — an honest assessment of data completeness determines the quality of everything that follows.

**For each data source, assess:**

| Source | Status | Coverage | Quality |
|--------|--------|----------|---------|
| PROFILE.md | Empty / Partial / Complete | — | Are demographics, conditions, meds, family history filled? |
| Lab panels | None / 1 panel / 2+ panels | Date range | Single provider or multiple? Fasting status noted? |
| Genetics | None / Summary only / Raw file available | — | Platform known? Build verified? |
| Wearable data | None / < 30 days / 30-90 days / 90+ days | Date range | Continuous or gaps? Device noted? |
| HealthKit | None / Partial / Daily | Date range | Which metrics populated? |
| Symptoms | None / < 10 entries / 10-30 / 30+ | Date range | Severity tracked? Context included? |
| Observations | None / Sparse / Regular | Date range | — |
| Microbiome | None / 1 test / 2+ tests | — | Method noted? |
| Imaging | None / Available | — | Types? |
| Supplements | None / Listed / Detailed | — | Doses, timing, brands, rationale? |
| Protocols | None / Partial / Detailed | — | Exercise, nutrition, sleep documented? |
| Assessments | None / 1 instrument / Tracked over time | Date range | Which instruments (PHQ-9, GAD-7, PSQI, etc.)? |
| Cycle tracking | None / Partial / Monthly | Date range | Ovulation markers tracked? (if applicable) |
| Medications | None / Listed / Detailed | — | Doses, prescribers, indications, start/stop history? |
| Home vitals | None / Sparse / Regular | Date range | BP protocol consistent? Weight trend? |
| CGM | None / 1 wear period / Recurring | Date range | Wear periods noted? Target range stated? |
| Nutrition | None / Phases only / Tracked | Date range | Macro exports or dietary phase context? |

**Red-flag screen.** Before computing any baseline or correlation, screen symptom entries, journal entries, and wearable anomalies for red flags that need prompt clinical evaluation. Examples: chest pain, pressure, or tightness; fainting; new shortness of breath; a new or worsening severe headache; new neurological symptoms such as weakness, numbness, trouble speaking, or vision loss; blood in stool, urine, or vomit; unexplained weight loss; a sustained, unexplained change in resting heart rate. If one may be an emergency now, follow `skills/SAFETY.md`. If a past episode resolved but was never reported to a clinician, put it at the top of the report and recommend telling a clinician promptly, whatever explanation the user gave. Never build a roadmap item or self-experiment around a red-flag symptom.

### Step 2: Establish baselines
For every metric with sufficient data (minimum 14 days for wearable data, 1 panel for labs), establish a personal baseline:

**Lab baselines:**
- For each biomarker with at least one measurement: current value, reference range, flag status
- For biomarkers with 2+ measurements: the direction and size of the change, computed with code
- Call a change a trend only when the values come from comparable methods and the change exceeds the analyte's reference change value, computed with code from within-person biological variation (for example from the EFLM Biological Variation Database) and the lab's analytical variation. If the methods differ, say the values cannot be compared directly; otherwise, describe a smaller change as within expected variation. This applies to "in range" values moving toward a boundary too.

**Wearable baselines (if ≥ 14 days available):**
- Sleep: mean duration, standard deviation, percentage of nights below 7 hours
- HRV: mean, standard deviation, measurement method (RMSSD vs. SDNN — do NOT mix)
- Resting HR: mean, trend
- Recovery/readiness: mean score, percentage of days in "red" or below threshold
- Activity/strain: mean daily strain, workout frequency

**Symptom baselines (if ≥ 10 entries):**
- Types logged, frequency per week/month
- Average severity by type
- Most common co-occurring factors

**Body composition (if DEXA or equivalent):**
- Body fat %, lean mass, visceral fat
- Bone density only from a dedicated hip and spine DXA report, read under the current ISCD positions. Do not classify bone health from whole-body values on a body composition scan.

### Step 3: Risk and opportunity scan
Based on available data, identify:

**Raise with a clinician soon** (add each resulting question to DOCTOR_QS.md):
- Red flags from the Step 1 screen (these also open the report)
- Lab values well outside the reference range. A value flagged critical, panic, or alert, or any value or symptom that may need urgent care, follows `skills/SAFETY.md` first.
- Possible drug-gene interactions (if genetic data is available), each written as a question for the prescriber that cites the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations. A call from consumer raw data is provisional: arrays miss copy-number changes and hybrid alleles (for example CYP2D6 *5, duplications, and *13 or *68), so it needs confirmation by clinical pharmacogenomic testing, and no medication is started, stopped, or changed on this basis.
- Symptom patterns worth clinical evaluation, described by what was logged (type, frequency, severity, dates) without naming a condition
- Nutrient totals above an upper level: compute each nutrient's total daily intake from all supplement sources with code (mineral doses stated as elemental or compound weight) and compare it with the tolerable upper intake level from the user's national authority (for example the US and Canadian Dietary Reference Intakes from the National Academies, or EFSA), in its current version and for the user's life stage. A total above an upper level is a question for a clinician or pharmacist.
- Serious genetic results, only with consent: report APOE or a high-penetrance disease gene result (for example BRCA1 or BRCA2) only if the user chose to receive it. If GENETICS.md records no choice, ask first and say briefly what such a result can mean (if you cannot ask, leave it out); if they decline, record "not reviewed at the user's request" there and leave it out. Present an accepted result as a risk association, not a prediction, with a question for a clinician or genetic counselor. Any rare variant call from consumer array data, and any call in a gene on the current ACMG secondary findings list, is UNCONFIRMED: never interpret risk from it or tell the user they carry a rare pathogenic variant on array data alone, and list it only as a question about confirmatory clinical-grade testing. The common HFE variants (C282Y and H63D) are the exception: read them under the HFE rule in GENETICS.md.

**Monitoring priorities (track closely):**
- Biomarkers with a real trend (Step 2) toward a range boundary
- Wearable metrics trending unfavorably
- Symptoms increasing in frequency or severity

**Optimization opportunities (improve what's already okay):**
- Lab values inside the reference range where a stricter target may apply. Name the source of every "optimal" or "longevity-oriented" target and label it guideline or non-guideline; a lab's reference range is not a target.
- Sleep metrics with room for improvement
- Possible supplement gaps supported by a documented deficiency or a clinician's recommendation, framed as questions for a clinician. Genetic variants alone do not establish a gap.
- Protocol improvements supported by the data

### Step 4: Gap analysis
What data is missing that would materially improve the analysis?

Prioritize gaps by impact:
- **Critical gaps:** Data whose absence makes important conclusions impossible (e.g., no lipid panel for someone on a statin, no HbA1c with family history of diabetes)
- **High-value gaps:** Data that would significantly deepen the analysis (e.g., a complete medication list for someone with a complex supplement stack, wearable data for someone tracking sleep-related symptoms)
- **Nice-to-have gaps:** Data that would add nuance but isn't blocking actionable conclusions

### Step 5: Generate the report

#### Format
```
# Baseline Report
**Subject:** [Name], [Age], [Sex]
**Date:** [date]
**Prepared by:** Personal Health Graph (AI-generated from structured health files)

[If the Step 1 red-flag screen found anything, or skills/SAFETY.md applies, state it here first: what, when, and the next step. Otherwise omit this line.]

---

## Data Completeness Score
[X / N] — where N is the number of rows in the Step 1 census table that apply to this user. Mark non-applicable sources (e.g., cycle tracking, CGM never worn) as N/A and exclude them from the denominator, so the score reflects coverage of what is actually collectible.

[1-2 sentences explaining the score and its implications for analysis quality.]

### Coverage Matrix
| Source | Status | Coverage | Action Needed |
|--------|--------|----------|---------------|
[Populated from Step 1]

---

## Personal Baselines

### Lab Baselines
[Table of all measured biomarkers with: current value, reference range, flag, trend (only if 2+ comparable measurements and the change exceeds the reference change value; otherwise "within expected variation" or "methods differ"), and any target with its source, labeled guideline or non-guideline]

### Wearable Baselines
[Table or prose summary of sleep, HRV, resting HR, recovery, activity baselines with means and standard deviations]

### Symptom Baselines
[Summary of symptom types, frequency, severity, and top correlations]

### Body Composition
[If available: current DEXA or equivalent measurements. Bone density only from a dedicated hip and spine DXA report.]

---

## Key Findings

### Raise With a Clinician Soon
[Numbered list with specific values and dates, each with the question to ask or the clinician to contact. Drug-gene items are questions for the prescriber.]

### Monitoring Priorities
[Items to track, with retest timing for lab items framed as a question for a clinician]

### Optimization Opportunities
[Evidence-based suggestions for improving metrics that are currently acceptable. Name each target's source and label it guideline or non-guideline.]

---

## Gap Analysis

### Critical Gaps
[What's missing and why it matters]

### High-Value Gaps
[What would significantly improve the analysis]

### Tests to Discuss With a Clinician
[Each test with the decision it would change. No prices.]

---

## 90-Day Roadmap

### Month 1: Foundation
[Specific actions: tests to discuss with a clinician, data to start tracking, supplements to review against the evidence, protocols to establish]

### Month 2: Optimize
[Adjustments based on Month 1 data: supplement and protocol refinements, and follow-up tests to discuss with a clinician. Anything involving a prescription medication appears only as a question for the prescriber in DOCTOR_QS.md.]

### Month 3: Assess
[Re-run Baseline Report or Pattern Detection to evaluate progress. Specific milestones to check.]

---

## Appendix: Data Sources
[Complete list of files read]
```

## Important notes
- This skill is designed to be honest about uncertainty. A sparse dataset should produce a short report with a clear gap analysis, not a padded report that overstates confidence.
- The Data Completeness Score should be genuinely informative — a 3/10 should make the user want to add data, not feel judged.
- The 90-Day Roadmap is the most actionable section. Make it specific, time-bound, and achievable. It never tells the user to start, stop, or change the dose of a prescription medication, or to drop or re-dose a supplement that a clinician started or dosed or that treats a diagnosed condition, pregnancy, or a documented deficiency: any such item becomes a question for the prescriber or clinician in DOCTOR_QS.md.
- Save the completed report to `reports/baseline_report_YYYY-MM-DD.md` (the `saves_to:` location). Reports always go in `reports/`, which the template's `.gitignore` protects from accidental commits. Never save reports to the repo root.
- Recommend re-running this skill at 6-month intervals or after any major health event.
