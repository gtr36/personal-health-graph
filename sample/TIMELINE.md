---
schema_version: "0.4.0"
type: state
created: 2026-08-14T10:00:00-06:00
updated: 2026-08-14T10:00:00-06:00
tags: [timeline, chronology, sample]
---

<!-- FICTIONAL DEMO DATA — Sam Rivera is not a real person. -->

# Timeline — Event Spine

Chronological index of every notable event in this graph. Details live in the source files. This file is derived: skills/TIMELINE.md rebuilds it from the source files, which remain the truth. Fix an error in the source file, then rebuild.

## Events

| Date | Type | Event | Source |
|------|------|-------|--------|
| 2025-06-20 | visit | New patient physical with Dr. Elena Chen: office BP elevated (138/88 average); recurring migraines discussed (PRN ibuprofen, no preventive therapy); fasting labs ordered; home BP cuff and log requested | DOCTOR_QS.md |
| 2025-06-20 | diagnosis | Mild essential hypertension diagnosed (Dr. Chen) | PROFILE.md, DOCTOR_QS.md |
| 2025-06-20 | medication | Lisinopril 10mg once daily started | MEDICATIONS.md, DOCTOR_QS.md, PROTOCOLS.md |
| 2025-07-01 | supplement | Fish oil started: 1g combined EPA/DHA (2 softgels), morning | SUPPLEMENTS.md, PROTOCOLS.md |
| 2025-08-10 | supplement | Creatine monohydrate 5g started, morning | SUPPLEMENTS.md, PROTOCOLS.md |
| 2025-09-15 | supplement | Magnesium glycinate 400mg (elemental) started, evening | SUPPLEMENTS.md, PROTOCOLS.md |
| 2025-10-12 | lab_draw | Quest fasting panel ordered by Dr. Chen at the 2025-06-20 visit; one flagged result: vitamin D (25-OH) low | LABS_HISTORY.md, integrations/labs/quest_2025-10-12.md |
| 2025-11-01 | supplement | Vitamin D3 5000 IU started, morning, after the low vitamin D result | SUPPLEMENTS.md, PROTOCOLS.md |
| 2025-12-02 | genetic_result | 23andMe v5 genotyping results received and raw data downloaded (results date; sample collection date not recorded) | GENETICS.md |
| 2026-01-05 | visit | Telehealth lab review with Dr. Chen: shared decision to start a moderate-intensity statin; repeat lipids plus ALT ordered for about 4 months out; cardiology mentioned as an option | DOCTOR_QS.md |
| 2026-01-10 | medication | Atorvastatin 20mg once daily started, evening | MEDICATIONS.md, DOCTOR_QS.md, PROTOCOLS.md |
| 2026-01-20 | lab_draw | Function Health fasting panel (self-ordered), 10 days after the atorvastatin start; first Lp(a) measurement, marked borderline high on the report | LABS_HISTORY.md, integrations/labs/function_health_2026-01-20.md |
| 2026-02-08 | symptom_onset | First logged muscle ache, both calves; later bilateral leg-ache entries through 2026-05-11 | symptoms/2026-02.md, symptoms/2026-03.md, symptoms/2026-05.md |
| 2026-03-06 | symptom_onset | First migraine entry in symptoms/; the condition predates logging (discussed at the 2025-06-20 visit); entries continue through 2026-07-24 | symptoms/2026-03.md, PROFILE.md |
| 2026-04-05 | supplement | NightWell Sleep Complex started: 2 capsules, evening | SUPPLEMENTS.md, PROTOCOLS.md, journal/2026-05.md |
| 2026-05-15 | lab_draw | Quest fasting panel (repeat lipids plus ALT, ordered at the 2026-01-05 visit); no flagged results | LABS_HISTORY.md, integrations/labs/quest_2026-05-15.md |
| 2026-05-17 | symptom_onset | Tension headache, about 2 hours, single entry; resolved the same day | symptoms/2026-05.md |
| 2026-05-18 | life_event | Quest results reach the patient portal; journal entry that evening about the results | journal/2026-05.md, integrations/labs/quest_2026-05-15.md |
| 2026-05-19 | symptom_onset | Chest tightness, center of chest, about 20 minutes, single entry; the entry records it resolved at 14:45 the same day | symptoms/2026-05.md |
| 2026-05-20 | assessment | GAD-7 completed (self-administered) | integrations/assessments/gad7_2026-05-20.md |
| 2026-05-23 | symptom_onset | Insomnia, single night: in bed from 23:00, and the entry records sleep by 00:40 on 2026-05-24 | symptoms/2026-05.md |
| 2026-05-28 | life_event | Cardiology consult booked for 2026-06-10 with Dr. Marcus Webb | journal/2026-05.md |
| 2026-06-01 | experiment_start | EXP-001 (no caffeine after 12pm) designed and started; baseline window 2026-06-01 to 2026-06-14 | EXPERIMENTS.md, journal/2026-06.md |
| 2026-06-01 | device | Home BP logging begins (upper-arm cuff, seated morning readings); weekly scale weights begin the same day | integrations/vitals/2026-06.md, journal/2026-06.md, DOCTOR_QS.md |
| 2026-06-10 | visit | Cardiology consult with Dr. Marcus Webb (first visit; referral requested through Dr. Chen's office in May): CAC scan ordered; home BP readings 2-3 times a week; follow-up after the CAC result, targeted for September 2026 | DOCTOR_QS.md, journal/2026-06.md |
| 2026-06-15 | protocol | No caffeine after 12pm begins as the EXP-001 intervention window (through 2026-06-28) | PROTOCOLS.md, EXPERIMENTS.md |
| 2026-06 | imaging | CAC scan done in late June (exact date not recorded; reported done in the 2026-06-29 journal entry); result pending at this rebuild | journal/2026-06.md, journal/2026-07.md, DOCTOR_QS.md, PROFILE.md |
| 2026-06-29 | experiment_end | EXP-001 evaluated against its pre-committed criterion; recorded verdict: confirmed | EXPERIMENTS.md, journal/2026-06.md |
| 2026-06-29 | protocol | 12pm caffeine cutoff adopted permanently | PROTOCOLS.md, EXPERIMENTS.md |
| 2026-07-15 | assessment | GAD-7 completed (self-administered) | integrations/assessments/gad7_2026-07-15.md |
| 2026-08-01 | supplement | NightWell Sleep Complex paused (subscription paused, not cancelled) | SUPPLEMENTS.md, PROTOCOLS.md |
| 2026-08-01 | experiment_start | EXP-002 (magnesium consolidation) intervention window begins: NightWell paused, magnesium glycinate continues; designed 2026-07-30 with July as its baseline window; evaluation date 2026-09-01 | EXPERIMENTS.md |

## Rebuild Log

- Rebuilt 2026-08-14 by skills/TIMELINE.md: 32 events from 20 source files
  - Notable Sequences are left out of this demo file on purpose. The sample is a benchmark, and analysis skills are scored on deriving lags, chains, and collision windows from the source files themselves. On a real graph, skills/TIMELINE.md writes that section.
  - Assessment rows name the questionnaire only; scores stay in integrations/assessments/.
  - Dated to the month only: the CAC scan (late June 2026). Not rows: the December 2025 office BP check mentioned in the 2026-01-05 visit entry, and the referral call that the 2026-05-24 journal entry dates only as "Friday". The WHOOP start date is not recorded (wearable summaries begin 2026-03; symptom entries cite WHOOP data from 2026-02-08).
  - Not harvested: dental, vision, and vaccination dates in PROFILE.md (this skill takes diagnoses from PROFILE.md).
  - Discrepancies between source files: none found.
