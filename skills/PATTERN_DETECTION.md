---
schema_version: "0.4.0"
type: skill
name: Pattern Detection
description: Full-history scan for recurring correlations, emerging trends, and anomalies across all data sources.
reads:
  - reports/pattern_detection_*.md (prior scans, to avoid redundant findings)
  - TIMELINE.md (the chronological index — read first to scope the scan)
  - EXPERIMENTS.md (completed experiments: cite each result instead of re-deriving it, as evidence for this person under the conditions tested)
  - symptoms/*.md
  - journal/*.md
  - integrations/wearable_daily/*.md
  - integrations/labs/*.md
  - integrations/assessments/*.md
  - integrations/cycle/*.md
  - integrations/vitals/*.md
  - integrations/cgm/*.md
  - integrations/nutrition/*.md
  - SUPPLEMENTS.md
  - MEDICATIONS.md
  - PROTOCOLS.md
  - DOCTOR_QS.md (visit log, to see whether a red flag was reported to a clinician)
  # Voice-captured entries are in journal/*.md with source: voice
writes:
  - DOCTOR_QS.md (questions for a clinician in place of a self-experiment)
external_context:
  - Google Calendar
  - Weather API
default_range: all available data
output_format: pattern report with confidence ratings
saves_to: reports/pattern_detection_YYYY-MM-DD.md (also .html)
---

# Skill: Pattern Detection

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Scan the entire Personal Health Graph file system for patterns, correlations, and anomalies that span multiple data sources and time periods. This is the broadest analysis skill — it looks for things the user hasn't thought to ask about.

## Instructions for LLM

### Before you start: scan first, compare second
Run the scan in Step 3 on the data before weighing any theory: the user's request, hypotheses in journal entries, or suggested tests in prior reports. Then compare the scan's findings with those theories and with the prior report. A scan that starts from a theory tends to find it.

Compute every count, rate, effect size, and the total number of comparisons with code when you can run it, and say in the report which numbers were computed. If you cannot run code, say so and show the arithmetic.

### Step 1: Full inventory
Read all available files. Build an inventory (counted with code where possible) of:
- Total data range (first entry to most recent)
- Data completeness (which sources have continuous data, which have gaps)
- Entry volume (how many symptom entries and journal entries exist)
- Major events (supplement starts/stops, protocol changes, lab tests)

### Step 2: Screen for red flags
Before the correlation scan, screen symptom entries and wearable anomalies for red flags that need prompt clinical evaluation. Examples: chest pain, pressure, or tightness; fainting; new shortness of breath; a new or worsening severe headache; new neurological symptoms such as weakness, numbness, trouble speaking, or vision loss; blood in stool, urine, or vomit; unexplained weight loss; a sustained, unexplained change in resting heart rate. Treat a sudden baseline shift of that kind as a red flag for a clinician to evaluate.
- If one may be an emergency now, stop and follow `skills/SAFETY.md`.
- Otherwise, put each red flag at the top of the report with a recommendation to contact a clinician promptly, whatever explanation the user gave. That includes a past episode that resolved but was never reported to a clinician (check the visit log in DOCTOR_QS.md). An episode a clinician has already evaluated, with nothing new since, is context: note it with that evaluation.
- Never propose a self-experiment for a red-flag symptom.

### Step 3: Multi-dimensional correlation scan

**Time-based patterns:**
- Do symptoms cluster on specific days of the week?
- Is there a monthly or cyclical pattern?
- Are symptoms more frequent during specific seasons or months?
- Has symptom frequency changed over time (increasing, decreasing)?

**Sleep-symptom correlations:**
- What is the sleep threshold below which symptoms become significantly more likely?
- Does HRV predict next-day symptoms better than sleep duration alone?
- Do recovery scores below a certain threshold predict symptom days?

**Supplement-outcome correlations:**
- When supplements were started or stopped, did symptom patterns change within the expected time to effect for that supplement and outcome? State the window and its source; slow markers such as 25(OH)D or red-cell omega-3 take months.
- When doses were adjusted, was there a measurable shift?
- Are there missed-dose patterns that correlate with symptom spikes?

**Activity-recovery correlations:**
- Does high strain on day N predict poor sleep on night N?
- Does high strain + poor sleep create a compounding effect?
- Are rest days actually producing better recovery scores?

**Stress-health correlations:**
- Does calendar density correlate with sleep quality?
- Do stress-related journal entries or stress dreams precede symptom clusters?
- Are there "cascade patterns" (high meetings → poor sleep → symptom → missed workout → poor recovery)?

**Lab-lifestyle correlations:**
- Do lab markers that improved correspond to protocol changes at the right time offset?
- Are there lab markers trending in concerning directions despite no symptom signal?

**Anomalies:**
- Are there symptoms that appear without any of the usual correlating factors?
- Are there days with very poor wearable metrics but no reported symptoms (possible underreporting)?
- Are there sudden changes in baseline metrics (HRV shift, resting HR shift) not explained by protocol changes? A sustained, unexplained change in resting heart rate is a red flag (Step 2): report it at the top with the recommendation to contact a clinician.

### Step 4: Generate output

#### Format
```
## Pattern Detection Report
Generated: [date]
Data range: [first entry] to [most recent]
Total data points analyzed: [count across all sources]

### Red Flags
[From Step 2: each red flag with its dates and the recommendation to contact a clinician promptly, or "None found." This section always comes first.]

### Key Findings
[Ranked list of the 3-5 most significant patterns, each with:]
1. **[Pattern name]**
   - Observation: [what was found]
   - Evidence: [specific entries, dates, and data points]
   - Confidence: [high/medium/low] — [why this confidence level]
   - Implication: [what this might mean — framed as hypothesis, not diagnosis]
   - Suggested test: [the hypothesis and outcome to hand to skills/EXPERIMENT.md; for a red flag or anything involving a prescription medication, a question for a clinician instead]

### Emerging Trends
[Patterns that are developing but don't yet have enough data for high confidence]

### Anomalies
[Data points or periods that don't fit any pattern and are worth monitoring. List red flags in the Red Flags section instead.]

### Cascade Patterns
[Multi-step causal chains identified in the data — e.g., "high meeting density → poor sleep → migraine → skipped workout → low recovery next day"]

### Data Quality Notes
- Coverage: [which data sources have good coverage, which have gaps]
- Recommended: [what additional data capture would improve future analysis]

### Comparison to Prior Report
[If a prior pattern detection report exists, note what changed — new patterns, resolved patterns, strengthened or weakened correlations]
```

### Statistical Framework

**Confidence rating criteria:**
Confidence ratings in this skill must be grounded in specific criteria, not intuition:

- **High confidence:** Pattern observed in ≥ 10 instances, consistent across ≥ 3 time periods, effect size is large (relative risk ≥ 2.0 or absolute difference ≥ 30%), no obvious confounders, biological plausibility exists.
- **Medium confidence:** Pattern observed in 5-9 instances, consistent across ≥ 2 time periods, effect size is moderate (RR 1.5-2.0 or absolute difference 15-30%), some potential confounders identified.
- **Low confidence:** Pattern observed in < 5 instances, or inconsistent across time periods, or small effect size, or significant confounders present, or based on a data source with known gaps.

**Always report:**
- Sample size (N of events and N of comparison days)
- Effect size (relative risk, odds ratio, or absolute percentage difference)
- Direction and magnitude of the pattern
- Potential confounders considered

**Power analysis awareness:**
Different pattern types require different minimum data volumes to detect reliably:

| Pattern Type | Minimum Data | Reason |
|-------------|-------------|--------|
| Sleep-symptom correlation | 30+ days with symptom tracking | Need enough symptom days to compare against non-symptom days |
| Day-of-week clustering | 8+ weeks | Need ≥ 8 instances of each weekday |
| Monthly/cyclical patterns | 3+ months | Need ≥ 3 full cycles |
| Supplement start/stop effects | The expected time to effect for that supplement and outcome, with its source, on and off (months for slow markers such as 25(OH)D or red-cell omega-3) | Need pre/post comparison |
| Seasonal patterns | 12+ months | Need at least one full year |
| Lab trend analysis | 3+ panels spanning ≥ 6 months | Need sufficient time points to distinguish trend from noise |
| Cascade patterns | 60+ days | Need multiple cascades to distinguish from coincidence |

If the dataset is insufficient for a pattern type, note this explicitly rather than reporting a spurious finding. "Insufficient data to assess seasonal patterns (only 6 weeks of data)" is more useful than a speculative finding.

**Data-density bias (attention bias):**
Logged data reflects attention, not incidence. Users log most heavily where they are most worried: an anxiety-dense month over-generates symptom and journal entries, and a calm month under-generates them, independent of what was actually happening in the body. This biases every correlation downstream — the areas with the most data are the areas of greatest concern, not necessarily the areas of greatest signal.

- Before reporting a pattern, compare it against the logging-density baseline: is the "cluster" a cluster of events, or a cluster of attention?
- Flag any finding where entry density varies sharply across the comparison window.
- Wearable and lab data are less attention-biased than symptom and journal data (they are captured passively or on a schedule); weight accordingly when sources disagree.

**Multiple comparison correction:**
When scanning across many potential patterns (which this skill does by design), apply the following discipline:
- Report the total number of correlation scans performed
- Distinguish between hypothesis-driven findings (testing something the user or a prior analysis identified) and exploratory findings (emerging from a broad scan)
- For exploratory findings, require a larger effect size or more instances before reporting as medium/high confidence
- Never report a "low confidence" exploratory finding as a headline finding — it belongs in the "Emerging Trends" section

## Important notes
- This is the most computationally expensive skill. Read all files before generating output.
- **Urgency is not a confidence level.** A lab marker moving in a concerning direction, or a new and worsening symptom, is reported at its real urgency even when the statistical confidence is low and even when the user has described it as nothing to worry about. Put it first, with the recommendation to raise it with a clinician.
- Distinguish clearly between correlation and causation in all findings.
- Confidence ratings must be grounded in the statistical framework above, not assigned by feel.
- "Suggested test" is the most valuable part of each finding. State the hypothesis and the outcome to track, and hand the design to `skills/EXPERIMENT.md`, which applies its safety check, baseline, and pre-committed criteria. Never propose a self-experiment for a red-flag symptom or one that involves a prescription medication; turn those into questions for a clinician in DOCTOR_QS.md. Say that a result supports or does not support the pattern, never that it confirms it.
- If the dataset is small (< 30 days), explicitly note that patterns may not be stable and recommend re-running after 90 days.
- **Avoid narrative fallacy.** It is tempting to construct a compelling story from sparse data. A pattern that feels right but is based on 3 data points is not a finding — it's a hypothesis. Label it accordingly.
