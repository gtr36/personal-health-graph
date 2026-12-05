# Standardized Health Assessments — Integration Guide

Scored results from validated clinical instruments: mental health screens (PHQ-9, GAD-7), sleep quality indices (PSQI), pain scales, quality-of-life measures, cognitive screens, and other standardized assessments administered by providers or self-reported.

## Why this matters

Standardized assessments produce comparable scores over time. A PHQ-9 score of 12 in January and 6 in June tells a clear story. These scores cross-reference powerfully with lab trends (such as inflammatory markers), sleep data (wearable HRV, sleep efficiency), supplement changes, and protocol adjustments. Skills like PATTERN_DETECTION and HEALTH_MEMO use assessment trajectories to evaluate whether interventions are working.

## File naming

Name by instrument and date: `phq9_2026-03.md`, `gad7_2026-01.md`, `psqi_2025-12.md`

For assessments administered at a clinical visit, include the provider: `phq9_dr-lee_2026-03.md`

## Common instruments

### Mental Health

| Instrument | Full Name | Measures | Score Range | Frequency |
|-----------|-----------|----------|-------------|-----------|
| **PHQ-9** | Patient Health Questionnaire-9 | Depression severity | 0-27 (0-4 minimal, 5-9 mild, 10-14 moderate, 15-19 moderately severe, 20-27 severe) | Quarterly or at visits |
| **GAD-7** | Generalized Anxiety Disorder-7 | Anxiety severity | 0-21 (0-4 minimal, 5-9 mild, 10-14 moderate, 15-21 severe) | Quarterly or at visits |
| **PHQ-15** | Patient Health Questionnaire-15 | Somatic symptom severity | 0-30 (0-4 minimal, 5-9 low, 10-14 medium, 15-30 high) | As needed |
| **PCL-5** | PTSD Checklist for DSM-5 | PTSD symptom severity | 0-80 (a score at or above a cutoff between 31 and 33 suggests probable PTSD, per the National Center for PTSD; a screen, not a diagnosis) | As clinically indicated |
| **MDQ** | Mood Disorder Questionnaire | Bipolar screening | Positive/Negative screen | Once, or as clinically indicated |
| **AUDIT** | Alcohol Use Disorders Identification Test | Alcohol use risk | 0-40 (the cutoff depends on the version, sex, and age: 8 in the WHO manual, lower for women and older adults in some national versions) | Annually |
| **ASRS** | Adult ADHD Self-Report Scale | ADHD symptom screening | Part A (6 items) + Part B (12 items) | As clinically indicated |

### Sleep

| Instrument | Full Name | Measures | Score Range | Frequency |
|-----------|-----------|----------|-------------|-----------|
| **PSQI** | Pittsburgh Sleep Quality Index | Sleep quality (past month) | 0-21 (>5 poor sleep quality) | Monthly or quarterly |
| **ESS** | Epworth Sleepiness Scale | Daytime sleepiness | 0-24 (>10 excessive sleepiness) | Quarterly |
| **STOP-BANG** | STOP-BANG Questionnaire | Obstructive sleep apnea risk | 0-8 (0-2 low, 3-4 intermediate, 5-8 high risk) | Annually or as indicated |
| **ISI** | Insomnia Severity Index | Insomnia severity | 0-28 (0-7 none, 8-14 subthreshold, 15-21 moderate, 22-28 severe) | Monthly |

### Pain

| Instrument | Full Name | Measures | Score Range | Frequency |
|-----------|-----------|----------|-------------|-----------|
| **BPI** | Brief Pain Inventory | Pain severity and interference | Severity 0-10, Interference 0-10 | As needed |
| **NRS** | Numeric Rating Scale | Pain intensity | 0-10 | Per episode |
| **PCS** | Pain Catastrophizing Scale | Pain-related cognition | 0-52 | As clinically indicated |

### Quality of Life & Functional

| Instrument | Full Name | Measures | Score Range | Frequency |
|-----------|-----------|----------|-------------|-----------|
| **SF-36** | 36-Item Short Form Survey | Health-related quality of life | 8 subscales, 0-100 each | Annually |
| **EQ-5D** | EuroQol 5-Dimension | Health utility | 5 dimensions + VAS 0-100 | Annually |
| **WHO-5** | WHO Well-Being Index | General well-being | 0-25 raw (0-100 scaled; <13 raw suggests depression screening) | Monthly or quarterly |

### Cognitive

| Instrument | Full Name | Measures | Score Range | Frequency |
|-----------|-----------|----------|-------------|-----------|
| **MoCA** | Montreal Cognitive Assessment | Cognitive function | 0-30 (the cutoff varies with education, language, and population) | As advised by a clinician |
| **MMSE** | Mini-Mental State Examination | Cognitive status | 0-30 (24 is a common cutoff; it varies with education) | As clinically indicated |

Both are screening tests, not diagnoses. Record the score with the clinician's interpretation. For adults 65 and older, the USPSTF (2020) found the evidence insufficient to weigh the benefits and harms of routine screening for cognitive impairment (an I statement); check the current recommendation, or your national equivalent, before treating either test as routine.

## PHQ-9 item 9 is a safety flag, not a score

Item 9 asks about thoughts of being better off dead or of hurting yourself over the past two weeks. The severity bands in the table above describe depression symptoms, not suicide risk, so a low total can include a positive item 9. Every skill treats it differently from the rest of the questionnaire:

- **Record it on its own,** as positive (any answer other than "not at all") or negative, with the date and whether a clinician followed up. INTAKE copies the answer exactly as given.
- **Never trend it.** No skill averages, charts, correlates, or reports item 9 as improving. A lower answer later does not mean the risk has passed. Trend the PHQ-9 total instead.
- **A positive answer means a prompt conversation with a qualified clinician, whatever the total score,** who may use a structured tool such as the C-SSRS or ASQ. If you took the questionnaire at home, that means contacting a clinician or a crisis line the same day (in the US and Canada, call or text 988; elsewhere, findahelpline.com lists local lines), and your local emergency number if you are in danger. A recent positive answer, or any positive answer with no record that a clinician followed up, makes every skill stop and follow `skills/SAFETY.md`, which lists crisis lines.

A suicide or self-harm item on any other questionnaire is handled the same way.

## How to record

Many of these assessments are administered during clinical visits; ask your provider for the scored result. Some (PHQ-9, GAD-7, PSQI, ESS, WHO-5) are freely available for self-administration, though clinical administration provides professional context. Scores you take yourself are screening results, not diagnoses, so share them with a clinician. If you take the PHQ-9 at home, read the item 9 section above first.

For each assessment, use the template in `_TEMPLATE.md`. Record the total score, individual item responses if available, the date, who administered it, the version and cutoff used where they vary (AUDIT versions differ in cutoff and in the size of a standard drink, for example), and any clinical notes. A suicide or self-harm item also goes in the template's Safety item line, as described above.

## Cross-referencing with PHG

Assessment scores become powerful when correlated with other data:
- **PHQ-9 or GAD-7 total trend + sleep data + life events:** context for a conversation with a clinician. Do not read a cortisol result as a measure of mood or stress: cortisol varies through the day and rises with stress and exercise, and the test is used to look for conditions such as Cushing syndrome and adrenal insufficiency.
- **GAD-7 spike + calendar density + symptom log:** identifying anxiety triggers
- **PSQI improvement + supplement change + wearable sleep data:** validating sleep interventions
- **WHO-5 trajectory + protocol changes:** measuring overall well-being impact of lifestyle modifications

The PATTERN_DETECTION, SYMPTOM_ANALYSIS, and HEALTH_MEMO skills all read from this directory when available.
