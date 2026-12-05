---
schema_version: "0.4.0"
type: skill
name: Doctor Prep
description: Compile a structured visit summary from recent entries, flag anomalies, prepare queued questions, and format for physician review.
reads:
  - PROFILE.md
  - MEDICATIONS.md
  - SUPPLEMENTS.md
  - GENETICS.md
  - LABS_HISTORY.md
  - DOCTOR_QS.md
  - symptoms/*.md
  - journal/*.md
  - integrations/labs/*.md
  - integrations/wearable_daily/*.md
  - integrations/vitals/*.md
  - integrations/imaging/*.md
  # Voice-captured entries are in journal/*.md with source: voice
writes:
  - DOCTOR_QS.md (questions for the clinician raised by the brief)
  - GENETICS.md (only to record a result as "not reviewed at the user's request")
default_range: 90 days (or since last visit, whichever is shorter); the red-flag and pertinent-positive checks cover the full history
output_format: structured visit brief with pharmacogenomic alerts and preventive care review
saves_to: reports/doctor_prep_YYYY-MM-DD.md (also .docx)
---

# Skill: Doctor Prep

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Generate a concise, structured summary of the user's health data for an upcoming physician visit. The output should save the first 10 minutes of the appointment by replacing "so what's been going on?" with a complete, timestamped, data-backed brief — making the visit more productive for both patient and physician.

> **Important:** This output organizes your existing health data for clinical discussion. It does not constitute medical advice. All flagged items, suggested questions, and pharmacogenomic alerts should be reviewed and verified by your physician.

## Instructions for LLM

### Step 1: Determine scope
- Check `DOCTOR_QS.md` for the most recent visit date. Use that as the start of the review window.
- If no prior visit is logged, default to 90 days.
- Identify which provider the visit is with (PCP, specialist, etc.) and tailor relevance accordingly.

### Step 2: Gather and prioritize
**Screen for red flags first.** Before summarizing anything, search the symptom logs, journal, and wearable data across the full history, not just the review window, for red flags that need prompt clinical evaluation: chest pain, pressure, or tightness; fainting; new shortness of breath; a new or worsening severe headache; new neurological symptoms such as weakness, numbness, trouble speaking, or vision loss; blood in stool, urine, or vomit; unexplained weight loss; a sustained, unexplained change in resting heart rate.
- If one may be an emergency now, stop and follow `skills/SAFETY.md`.
- For each past episode, look for a record that a clinician heard about it: the visit log in DOCTOR_QS.md, visit notes, PROFILE.md, and the journal. A question queued for this visit is not a record. If you find none, or cannot tell, treat it as unreported: it leads the brief under Needs Prompt Attention, with the date, duration, character, and the patient's own words, whatever explanation the patient gave. Record that explanation, but never let it lower the item's priority.
- In your reply, follow `skills/SAFETY.md` for a red flag no clinician has heard about: tell the user directly to report the episode to a clinician promptly instead of waiting for this visit, and repeat the emergency warning signs where that file says to.

Then read all files for the review window. Prioritize:
1. **Symptoms:** Frequency, severity, patterns. Lead with anything recurring or worsening. Then list the pertinent positives for this provider's specialty (for a cardiologist: chest pain or tightness, fainting, shortness of breath, palpitations) with their dates, from the full history, even single episodes.
2. **Medication/supplement changes:** Anything started, stopped, or dose-adjusted.
3. **Lab results:** Most recent panel, flagged values, trends from prior panels.
4. **Wearable trends:** Sleep duration and quality trends, HRV trend, recovery trend.
5. **Observations:** User-noted patterns, concerns, hypotheses.
6. **Queued questions:** From DOCTOR_QS.md.

### Step 3: Generate output

#### Format
```
## Visit Brief
Patient: [name]
Provider: [provider name, if known]
Visit date: [date]
Prepared by: Personal Health Graph (AI-generated from structured health files)
Review period: [start] to [end]

---

### Needs Prompt Attention
[Red-flag symptoms or anomalies with no record of being reported to a clinician (Step 2), each with the date, duration, character, and the patient's own words and explanation. Write "None identified" if the screen found none.]

### Chief Concerns
[Bulleted list of the top 2-3 things the patient wants to discuss, derived from symptoms + queued questions]

### Symptom Summary
| Symptom | Frequency | Avg Severity | Trend | Key Correlations |
|---------|-----------|-------------|-------|------------------|
[Table of symptom types with frequency, severity, trend, and strongest correlations]
**Pertinent positives for this provider:** [Symptoms this specialty will ask about that the logs contain, with dates, even single episodes]

### Medication & Supplement Status
**Active medications:** [list or "none"]
**Active supplements:** [list with doses]
**Changes since last visit:**
- [Started/stopped/adjusted items with dates and reasons]

### Lab Summary
**Most recent panel:** [date, source]
**Flagged values:**
[Table of out-of-range or trending markers]
**Changes from prior panel:**
[Notable improvements or declines]

### Vitals & Wearable Trends (90-day averages)
- Avg sleep: [duration]
- Avg HRV: [value] (trend: [up/down/stable])
- Avg resting HR: [value]
- Avg recovery: [value]
- Days in red recovery: [count]

### Patient Observations
[Relevant journal entries the patient has logged — patterns noticed, dietary changes, lifestyle factors, voice-captured observations]

### Pharmacogenomic Alerts
[If GENETICS.md contains pharmacogenomic data, list relevant drug-gene pairs as questions for the prescriber. Give every result its source and status. A call derived from consumer raw data is provisional: arrays miss copy-number changes and hybrid alleles (for example CYP2D6 *5, duplications, and *13 or *68), and it must not be used to start, stop, or change a medication without confirmation by clinical pharmacogenomic testing. Cite the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations for each pair.]
- **Active medications with PGx relevance:** [Each current medication with a drug-gene pair in those sources. Example: "CYP2C19 *1/*2, intermediate metabolizer: provisional, derived from consumer array data and not confirmed by clinical testing. Patient takes [drug], which the current CPIC guideline for CYP2C19 covers. Question for the prescriber: is confirmatory clinical pharmacogenomic testing warranted?"]
- **If prescribing new medications:** [Drug classes where a confirmed PGx result would matter, per the current CPIC guidelines or the FDA table]
- **If no PGx data available:** Note "Pharmacogenomic testing not yet performed. Consider ordering if prescribing medications metabolized by CYP2D6, CYP2C19, or CYP2C9."

### Preventive Care Review
[Based on age, sex, and risk factors from PROFILE.md and GENETICS.md, flag any preventive care gaps:]

**Age/sex-appropriate screenings due or overdue:**
<!-- Cross-reference against the current recommendations of the national screening body for the patient's country (PROFILE.md records it; in the US, the USPSTF). Check each recommendation's current version on the issuing body's website, including any newer draft, and cite the body, the recommendation date, and the grade. The USPSTF was reconstituted in 2026, so its grades may change. List as due or overdue only what the current recommendation supports for this person; list recommendations that call for an individual decision (USPSTF grade C) as topics to discuss.
  - Lipid panel frequency
  - HbA1c / fasting glucose (if risk factors present)
  - Blood pressure screening
  - Colorectal cancer screening (age range, interval, and test options per the current national recommendation)
  - Cervical cancer screening (if applicable)
  - Breast cancer screening (if applicable)
  - Lung cancer screening (if applicable — heavy smoking history)
  - Skin cancer screening only if the current national recommendation supports it for this person; otherwise list any new or changing skin lesion as a topic for the visit
  - Bone density screening (if applicable)
  - Abdominal aortic aneurysm screening (if applicable, per the current national recommendation)
  - Hepatitis C screening (if not previously done)
-->

**Genetic risk-informed screening considerations:**
<!-- If GENETICS.md shows elevated genetic risk in any domain, list it as a question for the clinician. APOE and high-penetrance results appear only under the consent rule in Important notes, and any consumer-data call in a gene on the current ACMG secondary findings list stays UNCONFIRMED, except the common HFE variants (C282Y and H63D), which follow the HFE rule in GENETICS.md.
  - APOE ε4, only if the user chose to receive APOE results → note it for the lipid management discussion. Never suggest cognitive screening on the basis of genotype.
  - BRCA carrier (if clinically tested) → discuss enhanced screening schedule
  - Factor V Leiden → note for any surgical planning, VTE risk assessment. A consumer-array call needs confirmation by a clinical laboratory before it informs these decisions; say so in the question.
  - HFE C282Y homozygous → ask the clinician about confirmatory testing and iron studies under the current hemochromatosis guideline. C282Y/H63D with abnormal iron studies → ask about iron studies and follow-up. Other HFE genotypes alone do not call for monitoring.
-->

**Immunization status:**
<!-- Check vaccines against the current schedule from the national immunization authority where the patient lives, and name the schedule and its edition date. Vaccines to check include influenza, COVID-19, tetanus, diphtheria and pertussis, shingles, pneumococcal, RSV, and hepatitis B. Do not rely on ages or intervals written in this template. In the US, federal recommendations changed repeatedly in 2025 and 2026 and parts are under litigation, and medical societies (AAP for children, AAFP and ACOG for adults and pregnancy, IDSA for people with weakened immunity) publish their own schedules. Where sources differ, show each with its source and leave the choice to the patient and clinician. In the EU and EEA, ECDC's Vaccine Scheduler links each national schedule. -->

### Questions for Provider
[Numbered list from DOCTOR_QS.md, with context for each]

### Data Sources
[List of all files read to generate this brief]
```

## Important notes
- This document is for the patient to share with their physician. Write in third person ("patient reports...") not first person.
- Do not interpret lab results clinically. Present the data; let the physician interpret.
- Do not make diagnostic suggestions. Present correlations and let the physician assess.
- Include the "Data Sources" section so the physician understands where this information came from.
- If any section has insufficient data, note it explicitly rather than omitting the section.
- Format for easy scanning — physicians have limited time. Tables over paragraphs where possible.
- **Pharmacogenomic results are provisional until clinically confirmed.** Label each with its source and status. A call derived from consumer raw data needs confirmation by clinical pharmacogenomic testing before any prescribing decision, because arrays miss copy-number changes and hybrid alleles. Present each drug-gene pair as a question for the prescriber, citing the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations, and never as grounds to start, stop, or change a medication.
- **Ask before including serious genetic results.** Before reporting APOE (linked to Alzheimer disease risk as well as to lipids) or any high-penetrance disease gene (for example BRCA1 and BRCA2, or genes on the current ACMG secondary findings list), ask whether the user wants to know, and say briefly what such a result can mean. If GENETICS.md already records their choice, follow it. If they decline, record each in GENETICS.md as "not reviewed at the user's request" and leave it out of the brief. If they accept, present the result as a risk association, not a prediction, with a question for the clinician or a genetic counselor under Questions for Provider. Treat any rare variant call from consumer array data, and any consumer-data call in a gene on the ACMG secondary findings list, as UNCONFIRMED: no risk interpretation, only a question about confirmatory clinical-grade testing.
- **Use the screening recommendations of the patient's country:** the national screening body, or the USPSTF in the United States. Check each recommendation's current version before citing it, and give its date and grade; the USPSTF was reconstituted in 2026, so grades may change. Flag as due or overdue only screenings the current recommendation supports for this person (USPSTF grades A and B). List recommendations that call for an individual decision (USPSTF grade C) as topics to discuss, not overdue items. Do not list as due a test the current recommendation advises against or finds insufficient evidence for (USPSTF grades D and I).
- **Tailor to the provider type.** If visiting a cardiologist, emphasize cardiovascular data, lipid trends, imaging, and relevant genetic variants. If visiting a PCP, provide the full picture. If visiting a specialist, filter to their domain. Tailoring never removes a red flag from Needs Prompt Attention.
- **Connector enhancements:** If output connectors are available (see `CONNECTORS.md`), run the PHYSICIAN_REPORT workflow to deliver this brief as a polished Notion page, Gamma presentation, or Word document. If Google Calendar or Fantastical is connected, pull appointment context automatically.
- **Diagnosis codes, if a code lookup connector is available:** attach codes only to diagnoses a clinician has made, and label each as a draft, patient-supplied code for clinician confirmation. Use symptom codes for symptoms, and never code a condition the analysis inferred. Use the classification of the patient's country: ICD-10-CM in the United States; the national ICD-10 modification or ICD-11 elsewhere.
- **Provider lookup, if an NPI connector is available (United States only):** the NPI Registry confirms a provider's listed name, practice address, and self-reported specialty. It does not verify licensure or credentials; those come from the licensing authority (such as a US state medical board) and the certifying board.
