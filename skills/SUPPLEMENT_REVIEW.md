---
schema_version: "0.4.0"
type: skill
name: Supplement Review
description: Evaluate current supplement stack efficacy against lab results, symptom trends, and protocol goals.
reads:
  - SUPPLEMENTS.md
  - MEDICATIONS.md
  - GENETICS.md
  - integrations/labs/*.md
  - integrations/genetics/*.md
  - symptoms/*.md
  - journal/*.md
  - PROTOCOLS.md
  - PROFILE.md
  - integrations/wearable_daily/*.md
  - LABS_HISTORY.md
  - DOCTOR_QS.md (visit log and queued questions, to find clinician-directed supplements and avoid duplicate questions)
writes:
  - DOCTOR_QS.md (questions for a clinician or pharmacist)
  - GENETICS.md (only to record a result as "not reviewed at the user's request")
external_context:
  - Natural Medicines Database (evidence grades)
  - Examine.com (effect size summaries)
  - ConsumerLab (third-party testing, contamination reports)
  - PubMed / Cochrane Library (systematic reviews, RCTs)
default_range: 180 days (or since supplement start date, whichever is shorter)
output_format: efficacy assessment with keep/adjust/drop recommendations and evidence grades
saves_to: reports/supplement_review_YYYY-MM-DD.md (also .html)
---

# Skill: Supplement Review

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Assess whether each active supplement is delivering measurable value based on available lab data, symptom trends, wearable metrics, and user observations. Recommend keep, adjust dose, or discontinue for each item. A supplement a clinician started or dosed, or one taken for a diagnosed condition, a documented deficiency, or pregnancy, is never marked for dropping or a dose change; it goes to the clinician as a question.

## Instructions for LLM

### Step 1: Gather data
1. `SUPPLEMENTS.md` — full active stack with doses, start dates, reasons, linked labs
2. `integrations/labs/*.md` — all available lab panels, focusing on markers relevant to each supplement
3. `symptoms/*.md` — symptom entries for the review period, especially types the supplement targets
4. `journal/*.md` — user notes on perceived effects, side effects, or changes
5. `integrations/wearable_daily/*.md` — sleep, HRV, recovery trends for the review period
6. `PROTOCOLS.md` — to understand the user's goals and context for supplementation
7. `MEDICATIONS.md`, `PROFILE.md`, and the visit log in `DOCTOR_QS.md`: medications (prescription and over-the-counter), diagnosed conditions, pregnancy, life stage, and which supplements a clinician started or dosed

### Step 2: Evaluate each supplement

**Clinician-directed supplements first.** Before grading anything, find each supplement that a clinician started or dosed, or that is taken for a diagnosed condition, a documented deficiency, or pregnancy (for example, iron for iron-deficiency anemia, or folic acid before or during pregnancy). Check the Reason field in SUPPLEMENTS.md, PROFILE.md, and the visit log in DOCTOR_QS.md, and ask the user when it is unclear. Never mark one of these DROP or ADJUST: mark it KEEP PENDING CLINICIAN, assess it below like any other, and put any question about it in DOCTOR_QS.md. This verdict overrides the others, including the 60-day INSUFFICIENT DATA default.

**Over-the-counter medicines are medications.** If the stack includes one (for example, low-dose aspirin), give it no verdict. Include it in the interaction check, and put any question about it in DOCTOR_QS.md for the prescriber or pharmacist.

For each active supplement, assess across six evidence dimensions:

**A. Genetic rationale (from GENETICS.md):**
- Serious genetic results, only with consent: report APOE or a high-penetrance disease gene result (for example BRCA1 or BRCA2) only if the user chose to receive it. If GENETICS.md records no choice, ask first and say briefly what such a result can mean (if you cannot ask, leave it out); if they decline, record "not reviewed at the user's request" there and leave it out. Present an accepted result as a risk association, not a prediction, with a question for a clinician or genetic counselor. Any rare variant call from consumer array data, and any call in a gene on the current ACMG secondary findings list, is UNCONFIRMED: never interpret risk from it or tell the user they carry a rare pathogenic variant on array data alone, and list it only as a question about confirmatory clinical-grade testing. The common HFE variants (C282Y and H63D) are the exception: read them under the HFE rule in GENETICS.md.
- Does GENETICS.md hold a variant offered as a reason for this supplement? Name it by rsID and effect allele, and grade that reason like any other evidence. Common candidate-gene variants (MTHFR, COMT, PEMT, VDR, FADS1, and similar) are research associations with no established clinical action: they are context, never the basis for a supplement or a dose. Clinical significance comes from expert-curated sources (ClinGen, ClinVar expert-panel classifications, CPIC, and ACMG statements), in their current versions.
- Example: an MTHFR C677T variant is not a reason to choose methylfolate over folic acid (CDC). If folate status matters, homocysteine and folate levels say more than the genotype.
- Example: HFE C282Y homozygous with raised transferrin saturation and ferritin. An iron-containing multivitamin or a vitamin C supplement works against the genetic and lab picture, so flag it for the clinician. A genetic finding can argue against a supplement as well as for one.
- A measured biomarker outranks a genotype-based prediction.
- If no genetic data is available, note this as a gap, not a negative

**B. Lab evidence (from LABS_HISTORY.md and integrations/labs/):**
- Is there a relevant biomarker being tracked? (e.g., Vitamin D → 25-OH Vitamin D)
- Has the marker improved since the supplement was started?
- Is the marker at, above, or below a target the user's clinician set? Label any target by its source (guideline or non-guideline); a lab's reference range is not a target.
- When was the marker last tested?
- Is the dose achieving the lab response the clinician wanted? (e.g., 2,000 IU of vitamin D moved 25(OH)D from 28 to 35 ng/mL. Compare that against the clinician's target, if one was set: the current Endocrine Society vitamin D guideline endorses no specific 25(OH)D target for generally healthy adults.)

**C. Symptom evidence (from symptoms/):**
- What symptoms was this supplement intended to address?
- Have those symptoms improved, stayed the same, or worsened since starting?
- Are there symptom entries that correlate with missed doses?

**D. Wearable evidence (from integrations/wearable_daily/):**
- For sleep-related supplements (e.g., magnesium): has sleep quality, HRV, or recovery changed?
- For energy-related supplements: has daytime strain or workout performance changed?

**E. User observations (from journal/):**
- Has the user noted any perceived benefits or side effects?
- Has the user expressed doubt or satisfaction about this supplement?

**F. Published evidence (external context):**
For each supplement, assess the quality of the evidence supporting its use for the stated purpose:

**Evidence levels (this project's own scale, not GRADE):**
- **Level A — Strong:** Supported by ≥ 2 well-designed RCTs or a systematic review/meta-analysis with consistent findings. Effect size is clinically meaningful.
- **Level B — Moderate:** Supported by 1 well-designed RCT, or multiple well-designed observational studies with consistent findings. Effect size is meaningful but may have limitations (small sample, short duration, surrogate endpoints).
- **Level C — Weak:** Supported only by observational studies, case series, mechanistic reasoning, or expert opinion. Effect may be real but evidence is insufficient to be confident.
- **Level D — Insufficient/Conflicting:** No published evidence for the specific use, or evidence is conflicting with no clear direction.

Lower a level for risk of bias, inconsistency, indirectness (including a surrogate outcome, such as a blood level, standing in for a health outcome), imprecision, or publication bias. When a systematic review gives a GRADE certainty rating (high, moderate, low, or very low) for the outcome in question, report that rating next to the level.

Assign each supplement a level for the outcome it is meant to change, and cite the basis. Example: "Vitamin D3 for a documented low 25(OH)D: raising the blood level is reliable, but that is a lab response, not a health outcome. For preventing cancer, cardiovascular events, or death in generally healthy adults, large RCTs (VITAL, D-Health) found no benefit, so grade that use accordingly and name the current Endocrine Society vitamin D guideline."

**Bioavailability and form assessment:**
- Is the user taking a form with evidence for the stated purpose? (e.g., ubiquinol vs. ubiquinone, magnesium glycinate vs. oxide). Do not treat methylfolate as superior to folic acid: folic acid is the only form shown to prevent neural tube defects, and an MTHFR variant is not a reason to avoid it (CDC).
- Are absorption factors addressed? (fat-soluble vitamins taken with meals, mineral competition avoided, etc.)
- Note if the specific brand/form has third-party testing (NSF, USP, ConsumerLab verified)

**Interaction check:**
- Supplement-supplement interactions (e.g., calcium impairs iron and zinc absorption; vitamin C enhances iron absorption)
- Supplement-medication interactions (check MEDICATIONS.md for active and PRN medications, products taken without a prescription, and over-the-counter medicines in the stack). An interaction is a question for the prescriber or pharmacist in DOCTOR_QS.md; never suggest changing the medication.
- **Supplement-lab interference:** flag supplements known to distort lab results. Biotin can interfere with some immunoassays, including troponin tests and some hormone tests such as thyroid tests (FDA). Creatine can raise serum creatinine and so lower creatinine-based eGFR. Do not read an affected result as a real change in what the test measures, or as evidence for or against the supplement. Remind the user to tell the lab and their clinician about these supplements before blood tests. Check interference against current guidance from the regulator or the testing laboratory.
- Supplement-gene interactions from GENETICS.md, each with its evidence grade. Most rest on single-SNP associations and are hypotheses (see A), so never present one as a reason to start, stop, or change a supplement on its own.
- Are any supplements redundant (targeting the same pathway at similar doses)?
- **Nutrient totals:** for every nutrient in the active stack, whether it comes from one product or several (a multivitamin, a B-complex, and a magnesium-B6 blend can each add the same nutrient), compute the daily total with code and compare it with the tolerable upper intake level from the user's national authority (such as the US National Academies or EFSA), in its current version and for their life stage. Say whether each mineral dose is elemental or compound weight; if the label does not say, record that instead of guessing. A total above an upper level is a question for a clinician or pharmacist in DOCTOR_QS.md.

### Step 3: Generate output

#### Format
```
## Supplement Review
Generated: [date]
Review period: [start] to [end]
Active supplements: [count]

### Stack Summary
[1-2 paragraph overview: what's working, what's unclear, what's potentially unnecessary]

### Per-Supplement Assessment

#### [Supplement Name]: [KEEP / KEEP PENDING CLINICIAN / ADJUST / DROP / INSUFFICIENT DATA]
- **Current dose:** [dose, form, brand]
- **Duration on stack:** [X months]
- **Clinician-directed:** [no, or who started or dosed it, or the condition, deficiency, or pregnancy it is for]
- **Genetic rationale:** [relevant variants with evidence grade, or "no genetic data"]
- **Lab evidence:** [summary of relevant markers and trends]
- **Symptom evidence:** [summary of relevant symptom trends]
- **Wearable evidence:** [relevant sleep/recovery/strain trends]
- **User observations:** [any relevant notes]
- **Published evidence level:** [A/B/C/D on the project scale]: [basis, and any GRADE certainty rating a systematic review gives]
- **Form/bioavailability:** [whether the form fits the stated purpose on human evidence, and why]
- **Recommendation:** [specific recommendation with rationale; for KEEP PENDING CLINICIAN, the question added to DOCTOR_QS.md]
- **Next validation point:** [when to reassess, e.g., "review the symptom log after 8 more weeks." Suggest a lab recheck only where the clinician wants one: the current Endocrine Society guideline advises against routine follow-up 25(OH)D testing in generally healthy adults]

### Interaction Notes
[Any notable supplement-supplement, supplement-medication, or supplement-lab interactions, and any nutrient total above its upper intake level]

### Gaps in Evidence
[Supplements that lack lab markers, sufficient time on stack, or relevant symptom data to evaluate]

### Suggested Stack Changes
[Prioritized list of changes the user might consider, with rationale. Clinician-directed supplements and over-the-counter medicines appear here only as questions added to DOCTOR_QS.md.]
```

## Important notes
- Never recommend starting new supplements. Only assess what's currently active. (For gap identification, use the MASTER_ANALYSIS skill.)
- For "DROP" recommendations, explain clearly why — the user invested money and belief in this supplement.
- "INSUFFICIENT DATA" is a valid and honest assessment. Don't force conclusions.
- Reference specific lab values with dates, not vague trends.
- If a supplement has been active for less than 60 days, default to "INSUFFICIENT DATA" unless lab evidence is clear.
- **Do not confuse mechanism with evidence.** A plausible biochemical mechanism (e.g., "CoQ10 supports mitochondrial electron transport") does not constitute evidence that a supplement works for a specific clinical purpose. Always look for human trial data for the stated purpose and dose range.
- **Grade the outcome, not the blood level.** Grade evidence for the outcome the supplement is meant to change, not for its ability to raise its own blood level. When good trials consistently show no benefit for the stated purpose, say so plainly.
- **Prescription omega-3 and fish oil are different interventions.** The REDUCE-IT benefit belongs to prescription icosapent ethyl at 4 g/day in statin-treated patients with cardiovascular disease, or diabetes plus risk factors, and raised triglycerides, measured against a mineral oil placebo that itself raised LDL-C and inflammatory markers. STRENGTH (high-dose EPA plus DHA) and VITAL (1 g/day, primary prevention) found no cardiovascular benefit, and omega-3 trials show more atrial fibrillation, especially above 1 g/day. Do not cite REDUCE-IT as evidence for a fish oil supplement; grade fish oil for cardiovascular prevention against the current ACC/AHA dyslipidemia guideline (or the user's regional equivalent), and flag atrial fibrillation risk at higher doses.
- **Dose matters.** Many supplements have evidence at specific doses but not others. A mineral dose also depends on whether the label gives elemental or compound weight: 200 mg of magnesium glycinate (compound weight) holds much less magnesium than 200 mg of elemental magnesium. Forms differ too: magnesium glycinate and magnesium oxide are not interchangeable in terms of clinical evidence or bioavailability.
- **Reference databases:** When evidence grades are uncertain, consult Natural Medicines Database (evidence grades), Examine.com (effect size summaries), and ConsumerLab (product testing for contents and contamination).
- **Connector enhancements:** If PubMed, Consensus, or Scholar Gateway are connected (see `CONNECTORS.md`), run the RESEARCH_ENRICHMENT workflow to validate evidence grades with primary literature citations. If Notion or Gamma are connected, deliver the review as a formatted report via the PHYSICIAN_REPORT workflow.
