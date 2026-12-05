---
schema_version: "0.4.0"
type: skill
name: Specialist Translator
description: Render the health graph through a named specialist's lens and produce a handoff brief in the format that specialty actually uses, with draft diagnosis codes for clinician confirmation where appropriate.
reads:
  - PROFILE.md
  - MEDICATIONS.md
  - SUPPLEMENTS.md
  - LABS_HISTORY.md
  - GENETICS.md
  - DOCTOR_QS.md
  - TIMELINE.md
  - symptoms/*.md
  - journal/*.md
  - integrations/* (the subset relevant to the specialty)
external_context:
  - Diagnosis code lookup in the user's country's classification (ICD-10-CM in the US; the national ICD-10 modification or ICD-11 elsewhere), via connector, if available
  - NPI Registry (US only; confirms a provider's listed name, practice address, and self-reported specialty, not licensure or credentials), if available
writes:
  - GENETICS.md (only to record a result as "not reviewed at the user's request")
default_range: relevant history (specialty-dependent; full history for first visits); the red-flag and pertinent-positive checks cover the full history
output_format: specialty-formatted handoff brief
saves_to: reports/specialist_brief_[specialty]_YYYY-MM-DD.md (also .docx via connector)
---

# Skill: Specialist Translator

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose

Patients describe symptoms in patient language; specialists consume information in the structure of their specialty. The gap between "I've been getting these weird hives and I'm exhausted all the time" and a usable immunology intake is the reason the first fifteen minutes of most specialist visits are spent reconstructing history instead of using it.

This skill translates. Same graph, different lens per specialty, output in the shape the receiving clinician expects: chief complaint framing, relevant history only, medications with doses, pertinent negatives stated, timeline of the presenting problem, and the patient's actual questions. DOCTOR_PREP produces a general visit brief; this skill produces a specialty-native document.

## Instructions for LLM

### Step 1: Establish the target

- Which specialty, and if known, which specific clinician and visit date
- First visit or follow-up (first visits get fuller history; follow-ups get interval changes)
- The presenting question: what is this visit trying to resolve

### Step 2: Apply the specialty lens

**Screen for red flags first.** Before applying the lens, search the symptom logs, journal, and wearable data across the full history for red flags that need prompt clinical evaluation: chest pain, pressure, or tightness; fainting; new shortness of breath; a new or worsening severe headache; new neurological symptoms such as weakness, numbness, trouble speaking, or vision loss; blood in stool, urine, or vomit; unexplained weight loss; a sustained, unexplained change in resting heart rate. If one may be an emergency now, stop and follow `skills/SAFETY.md`. If a past episode has no record that a clinician heard about it (check the visit log in DOCTOR_QS.md, visit notes, PROFILE.md, and the journal; a queued question is not a record, and if you cannot tell, treat it as unreported), it leads the brief under Needs prompt attention, whatever the specialty and whatever explanation the patient gave. In your reply, follow `skills/SAFETY.md` for a red flag no clinician has heard about: tell the user directly to report it to a clinician promptly, and repeat the emergency warning signs where that file says to.

Select data by relevance to the specialty, not by recency alone. The lens table:

| Specialty | Leads with | Pull from | Pertinent negatives to state |
|-----------|-----------|-----------|------------------------------|
| Immunology / Allergy | Symptom episodes with triggers, timing, morphology | symptoms/, journal/ (exposures, foods), labs (IgE, CBC diff, tryptase if present), MEDICATIONS (antihistamine response) | Anaphylaxis, angioedema, family atopy |
| Cardiology | Risk factor profile, lipid trends, BP trend, family history | LABS_HISTORY (lipids, ApoB, Lp(a), hs-CRP), vitals/ (BP trend), GENETICS (cardiovascular section), wearable (resting HR, exercise tolerance) | Chest pain, syncope, dyspnea, palpitations |
| OB-GYN / Fertility | Cycle history, hormonal timeline | cycle/, LABS_HISTORY (hormonal panel with cycle-day context), MEDICATIONS, relevant PROFILE reproductive history | Pregnancy history, contraception, cycle regularity |
| Psychiatry / Psychology | Symptom course, functional impact, treatment response | assessments/ (instrument scores over time), journal/ (mood patterns, sleep), MEDICATIONS (psychiatric history and response), sleep data | Most recent PHQ-9 item 9 status (positive or negative, date, and whether a clinician followed up; a flag, never a trend), prior hospitalizations |
| Endocrinology | Metabolic and hormonal trends | LABS_HISTORY (thyroid, HbA1c, hormones), cgm/, vitals/ (weight trend), MEDICATIONS | Weight change, heat/cold intolerance, fatigue pattern |
| Gastroenterology | Symptom-food-timing relationships | symptoms/ (GI entries), nutrition/, microbiome/, MEDICATIONS (PPI/NSAID history) | Bleeding, weight loss, family GI cancer |
| Sleep medicine | Objective sleep data and its history | wearable_daily/ (duration, consistency, HRV), journal/ (sleep complaints), assessments/ (PSQI/ESS if present), MEDICATIONS/SUPPLEMENTS (sedating agents) | Snoring/apnea report, restless legs, driving drowsiness |
| Dermatology | Lesion/eruption timeline with exposures | symptoms/ (with photos noted if archived in raw/), SUPPLEMENTS and MEDICATIONS (new agents before onset) | Systemic symptoms, photosensitivity |
| New PCP | Complete structured history | Everything, compressed | — |

For specialties not in the table, reason by analogy: what does this specialty treat, which files carry that signal, what would they ask about that the data can answer preemptively.

**Pertinent positives.** Check every item in the pertinent-negatives column against the symptom logs and journal across the full history. Anything the logs contain is a pertinent positive: state it with its dates under Pertinent positives, never as a negative, even if it happened once or the patient attributed it to something else.

### Step 3: Build the timeline of the presenting problem

From TIMELINE.md and source files: onset, course, interventions tried and their effect, and every temporal relationship relevant to the specialty (symptom onset vs medication start, episode clustering vs cycle phase, seasonal pattern). Dates, not "a while ago."

### Step 4: Tag with codes (if connector available)

If a diagnosis-code connector is available, attach codes only to diagnoses a clinician has made, and label each as a draft, patient-supplied code for clinician confirmation. Presenting symptoms get symptom codes, not disease codes. Never code a condition the analysis inferred, and never invent a diagnosis to make a code fit. Use the classification of the user's country: ICD-10-CM in the United States; the national ICD-10 modification or ICD-11 elsewhere.

### Step 5: Generate the brief

```
# [Specialty] Brief — [Patient name]
Prepared: [date] | For: [clinician if known] | Visit type: [first visit / follow-up]
Prepared by: Personal Health Graph (patient-generated from structured health records)

## Needs prompt attention
[Red-flag symptoms with no record of being reported to a clinician (Step 2): date, duration,
character, and the patient's own words. Leave this section out only if the screen found none.]

## Reason for visit
[2-3 sentences: the presenting question, in clinical framing]

## History of presenting problem
[Chronological narrative with dates. Onset, character, frequency, severity, what worsens
and relieves, interventions tried with response. This is the section that saves the visit.]

## Relevant history
[Only what this specialty needs: conditions, surgeries, family history relevant to the lens]

## Current medications & supplements
[Complete list with doses — complete regardless of specialty, because interactions do not
respect specialty boundaries. Flag anything started near symptom onset.]

## Relevant data
[The specialty-lens data: trends, scores, measurements. Tables where the specialty expects
tables. Source and date on every value.]

## Pertinent positives
[Items this specialty asks about that the logs do contain, with dates]

## Pertinent negatives
[The absences this specialty will ask about, stated explicitly]

## Patient questions
[From DOCTOR_QS.md, prioritized]

## Draft codes (for clinician confirmation)
[If a code connector is available: draft, patient-supplied codes in the user's country's
classification, for clinician-made diagnoses and presenting symptoms only]

## Source note
All data patient-reported or patient-collected; sources available on request.
```

## Important notes

- **Respect the reader's time above all.** A specialist brief longer than two pages will not be read. Compress ruthlessly, but never cut a red flag or a pertinent positive; the full graph exists if they want more.
- **State pertinent negatives, after checking them.** "No anaphylaxis, no angioedema" saves a specialist three questions. Omitting negatives is the most common patient-summary failure; stating a negative the logs contradict is worse.
- **Complete medication list always.** Specialty filtering applies to history and data, never to the medication and supplement list.
- **Never diagnose in the brief.** The document organizes evidence and asks questions. "Recurrent urticaria episodes" is reporting; "chronic idiopathic urticaria" is a diagnosis and belongs to the clinician unless already formally diagnosed.
- **Consumer data disclaimer where it matters.** Wearable and consumer-genetic data should be labeled as such; clinicians weight data by its source, and honesty about provenance builds trust in the rest of the document. A pharmacogenomic call derived from consumer raw data is provisional until clinical pharmacogenomic testing confirms it; present it as a question for the prescriber, citing the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations.
- **Ask before including serious genetic results.** Before reporting APOE (linked to Alzheimer disease risk as well as to lipids) or any high-penetrance disease gene (for example BRCA1 and BRCA2, or genes on the current ACMG secondary findings list), ask whether the user wants to know, and say briefly what such a result can mean. If GENETICS.md already records their choice, follow it. If they decline, record each in GENETICS.md as "not reviewed at the user's request" and leave it out of the brief. If they accept, present the result as a risk association, not a prediction, with a question for the clinician or a genetic counselor. Treat any rare variant call from consumer array data, and any consumer-data call in a gene on the ACMG secondary findings list, as UNCONFIRMED: no risk interpretation, only a question about confirmatory clinical-grade testing. The common HFE variants (C282Y and H63D) are the exception: read them under the HFE rule in GENETICS.md.
- **Pair with PHYSICIAN_REPORT** when the output should become a formatted document (Word, Notion, Gamma) rather than markdown.
