---
schema_version: "0.4.0"
type: skill
name: Symptom Analysis
description: Cross-reference symptoms with sleep, supplements, calendar, and wearable data to identify correlations and recurring patterns.
reads:
  - symptoms/*.md
  - TIMELINE.md (chronological index of interventions and events)
  - integrations/wearable_daily/*.md
  - integrations/assessments/*.md
  - integrations/cycle/*.md
  - integrations/cgm/*.md
  - integrations/nutrition/*.md
  - SUPPLEMENTS.md
  - MEDICATIONS.md
  - PROTOCOLS.md
  - DOCTOR_QS.md (visit log, to see whether a red flag was reported to a clinician)
  - journal/*.md
  # Voice-captured entries are in journal/*.md with source: voice
writes:
  - DOCTOR_QS.md (questions for the prescriber about possible medication links)
external_context:
  - Google Calendar (meeting density, event types)
  - Weather API (barometric pressure, temperature)
default_range: 90 days
output_format: correlation report
saves_to: reports/symptom_analysis_YYYY-MM-DD.md
---

# Skill: Symptom Analysis

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Analyze symptom entries across all available data sources to identify correlations, recurring patterns, triggers, and trends that the user may not see themselves.

## Instructions for LLM

### Before you start: data first, theories second
If the request or recent journal entries carry the user's own theory ("I think it's the magnesium," "it's probably stress"), set it aside until Step 4 is done. Cluster and cross-reference on the data alone, and write down the explanations the data supports, ranked. Only then bring in the user's theory and say whether the data supports it, contradicts it, or cannot tell. Keep the data-first candidates in the report even when they differ from the user's view. A model told what the user believes tends to agree with it; this order is the guard.

Compute every count, percentage, interval, relative risk, and odds ratio with code when you can run it, and say in the report which numbers were computed. If you cannot run code, say so and show the arithmetic.

### Step 1: Gather data
Read the following files for the specified time range (default: 90 days):
1. `symptoms/*.md` — all symptom entries with metadata, severity, tags, and linked files
2. `integrations/wearable_daily/*.md` — sleep duration, HRV, recovery, strain for each day
3. `SUPPLEMENTS.md` — current stack, doses, any noted skips or changes
4. `PROTOCOLS.md` — exercise schedule, routines, recent protocol changes
5. `journal/*.md` — user-noted patterns, dreams, dietary changes, voice-captured observations
6. If available: Google Calendar data for meeting/event density per day
7. If available: weather data for barometric pressure on symptom days

### Step 2: Screen for red flags
Before any correlation work, screen the symptom entries and wearable anomalies for red flags that need prompt clinical evaluation rather than pattern analysis or self-experimentation. Examples: chest pain, pressure, or tightness; fainting; new shortness of breath; a new or worsening severe headache; new neurological symptoms such as weakness, numbness, trouble speaking, or vision loss; blood in stool, urine, or vomit; unexplained weight loss; a sustained, unexplained change in resting heart rate.
- If one may be an emergency now, stop and follow `skills/SAFETY.md`.
- Otherwise, put each red flag at the top of the report with a recommendation to contact a clinician promptly, whatever explanation the user gave. That includes a past episode that resolved but was never reported to a clinician (check the visit log in DOCTOR_QS.md). An episode a clinician has already evaluated, with nothing new since, is context: note it with that evaluation.
- Never propose a self-experiment for a red-flag symptom, and never let a correlation stand in for a clinician's evaluation.

### Step 3: Identify symptom clusters
Group symptom entries by:
- **Type** (migraine, fatigue, GI, tension, etc.)
- **Frequency** (how often in the time range)
- **Severity trend** (getting worse, stable, improving)
- **Temporal patterns** (day of week, time of day, cyclical)
- **Recurrence interval** (days between similar entries)

### Step 4: Cross-reference correlations
For each symptom cluster, check:
- **Sleep on the prior night:** Duration, HRV, recovery score. Flag if consistently below personal baseline.
- **Sleep on the night of the symptom:** Was it disrupted?
- **Supplement adherence:** Were any supplements skipped in the 24-48hr window before the symptom?
- **Medication changes:** List every medication start, stop, or dose change before the symptom pattern began (per MEDICATIONS.md, including discontinued medicines, titration logs, and products taken without a prescription). Weight recent changes more heavily, but do not exclude older ones: some drug effects begin weeks or months after a change, and stopping a drug can also cause symptoms. Present any possible link as a question for the prescriber, added to DOCTOR_QS.md, never as advice to change the medication.
- **Calendar density:** How many meetings/events on the symptom day and the day prior?
- **Exercise:** Was there a workout the day before? Was strain unusually high or low?
- **Weather:** Was barometric pressure dropping? Was it unusually hot/cold/humid?
- **Protocol changes:** Did the symptom appear after a protocol change, within the time that change could plausibly take to act? Some changes act within days and others take weeks; state the window you used.
- **Other symptoms:** Did other symptom types co-occur within a 48hr window?
- **Observations:** Did the user note anything relevant (dietary change, stress, dreams)?
- **Voice biomarkers (if available):** Check journal/ entries with `source: voice` for acoustic biomarker data. Was there a notable deviation from baseline on the symptom day?

### Step 5: Generate output

#### Format
```
## Symptom Analysis Report
Generated: [date]
Range: [start] to [end]
Data sources: [list files read]

### Red Flags
[From Step 2: each red flag with its dates and the recommendation to contact a clinician promptly, or "None found." This section always comes first.]

### Summary
[2-3 sentence overview of findings. If any symptom needs prompt medical attention, say so here first.]

### Symptom Clusters

#### [Symptom Type 1]
- Frequency: X occurrences in [range]
- Average severity: X/10
- Trend: [improving/stable/worsening]
- Strongest correlations:
  - [Correlation 1] (confidence: high/medium/low)
  - [Correlation 2] (confidence: high/medium/low)
- Notable: [anything unusual or new]

### Cross-Source Patterns
[Patterns that span multiple symptom types or data sources]

### Your theory and the data
[Only if the user offered a theory: what the data alone suggested first, then whether it supports, contradicts, or cannot test the user's theory, with the numbers]

### Suggested Actions
[Specific, actionable recommendations based on the data, not medical advice. Hand any self-test to skills/EXPERIMENT.md; never propose one for a red-flag symptom or one that changes a prescription medication. A possible medication link is a question for the prescriber, added to DOCTOR_QS.md.]

### Questions to Explore
[Open questions the data raises but cannot answer]

### Data Gaps
[Missing data that would improve analysis — e.g., "no calendar data connected," "supplement adherence not tracked daily"]
```

### Step 6: Assess causality strength (Bradford Hill Criteria)
For each identified correlation, evaluate how likely it is to represent a causal relationship using the Bradford Hill criteria. Not all criteria must be met — they are a framework for reasoning, not a checklist.

1. **Strength of association:** How large is the effect? A symptom that occurs 80% of the time when sleep < 6 hours vs. 10% otherwise is a stronger association than 30% vs. 20%.
2. **Consistency:** Does the pattern repeat across different time periods, or is it concentrated in one week?
3. **Specificity:** Is the exposure specifically associated with this symptom, or does it correlate with everything?
4. **Temporality:** Does the exposure reliably precede the symptom? (This is the one non-negotiable criterion.)
5. **Biological gradient (dose-response):** Does worse sleep → worse symptoms proportionally? Does higher strain → more symptoms?
6. **Plausibility:** Is there a known biological mechanism? (e.g., sleep deprivation → lowered migraine threshold is well-established)
7. **Coherence:** Does the pattern fit with what's known from labs, genetics, and journal entries?
8. **Experiment:** Has the user inadvertently or deliberately tested this? (e.g., a protocol change that removed the exposure — did symptoms resolve?)
9. **Analogy:** Is this pattern similar to well-known clinical relationships?

**For each major finding, note which Bradford Hill criteria are met and which are not.** This converts a vague "correlation found" into a calibrated causal assessment.

### Statistical Rigor Notes
Apply these principles when analyzing symptom data:

**Minimum sample sizes:**
- Don't report correlations based on fewer than 5 co-occurring instances. Note the sample size for every reported pattern.
- For frequency claims (e.g., "bloating occurs more often after dairy"), report the actual numbers: "5 of 8 bloating days (63%) came after a dinner with dairy, compared to 10 of 52 days without bloating (19%)."

**Effect sizes over p-values:**
- In a personal health dataset, traditional statistical significance (p < 0.05) is often not meaningful due to small sample sizes and multiple comparisons. Focus on effect size (how big is the difference?) and practical significance (does it matter to the user?).
- Report a named effect measure (relative risk or odds ratio), computed with code from a stated two-by-two table, with the counts. From the counts above: "Bloating followed 5 of 15 dinners with dairy (33%) and 3 of 45 other dinners (7%): relative risk 5.0, odds ratio 7.0 (computed). With only 8 bloating days the estimate is imprecise; the 95% confidence interval for the relative risk runs from about 1.4 to 18." Relative risk and odds ratio are different measures, so never report one under the other's name. Dividing the two percentages in the frequency claim above (63% by 19%) gives 3.3, which is neither.

**Multiple comparison awareness:**
- When scanning many potential correlations (sleep × symptom type, strain × symptom type, supplement × symptom type, etc.), some will appear significant by chance. If you test 20 correlations, expect 1 to look significant at the 5% level purely by chance.
- Flag findings that emerge from a broad scan vs. those that test a specific hypothesis the user already had.

**Confounders:**
- Always consider what else might explain the pattern. Poor sleep and high strain often co-occur — is the symptom related to sleep, strain, or both?
- Note potential confounders for each finding.

**Data-density bias (attention bias):**
- Logged data reflects attention, not incidence. Users log most where they are most worried, so symptom and journal density is itself biased toward areas of concern.
- Before reporting a correlation, check whether it could be an artifact of differential logging: were entries dense in that period because more was happening, or because the user was watching more closely?
- Prefer passively captured sources (wearables, labs) as the denominator when comparing symptomatic and non-symptomatic periods.

## Important notes
- Never provide medical diagnoses. Frame all findings as observed correlations, not causal claims.
- **Urgency comes before patterns.** A symptom that is new, severe, rapidly worsening, or out of character for the user needs a clinician's attention whatever the correlations show. Say so plainly at the top of the report, and never soften it because the user expects a harmless answer or describes the symptom as "probably nothing."
- Use the user's personal baselines (from wearable averages), not population norms.
- When confidence in a correlation is low, say so explicitly.
- If the linked_files field on a symptom entry points to relevant context, follow those links.
- Prioritize findings by actionability: what can the user change or test?
- **Once red flags are handled, the most valuable output is a testable hypothesis.** "Bloating followed 5 of 15 dinners with dairy and 3 of 45 other dinners." Hand any test of it to `skills/EXPERIMENT.md`, which runs its safety check and sets the baseline and success criterion before the test starts. Say that a result supports or does not support the pattern, never that it confirms it.
