---
schema_version: "0.4.0"
type: skill
name: Experiment
description: Design, monitor, and evaluate N-of-1 self-experiments with pre-committed criteria. Converts hypotheses from analysis skills into structured tests logged in EXPERIMENTS.md.
reads:
  - EXPERIMENTS.md
  - TIMELINE.md (for scheduling around other changes)
  - PROTOCOLS.md
  - SUPPLEMENTS.md
  - MEDICATIONS.md
  - PROFILE.md (conditions, pregnancy, and history for the safety check)
  - symptoms/*.md
  - journal/*.md
  - integrations/wearable_daily/*.md
  - integrations/vitals/*.md
  - integrations/cgm/*.md
  - LABS_HISTORY.md
writes:
  - EXPERIMENTS.md (new designs; status and result fields on evaluation)
  - PROTOCOLS.md (protocol changes log entry when a verdict changes a protocol)
  - DOCTOR_QS.md (questions for a clinician when the safety check stops a design)
default_range: per experiment
output_format: experiment design, status check, or evaluation report
saves_to: reports/experiment_[name]_YYYY-MM-DD.md (evaluations only)
---

# Skill: Experiment

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose

Every PHG analysis skill ends with testable hypotheses. This skill is what catches them. It turns "you get bloated more often after dairy" into a designed test with a baseline, one changed variable, a pre-committed success criterion, and a scheduled evaluation that cannot move its own goalposts.

This is the strongest available answer to the honest objection that N=1 data cannot support causal claims. Pre-registered single-subject designs with defined windows and, where feasible, reversal are legitimate methodology. What makes them legitimate is the discipline this skill enforces: the criteria are written down before the intervention starts, and the evaluation happens against those criteria and no others.

## Three modes

Infer the mode from the request.

### Mode 1: Design

Input: a hypothesis, from the user or from a prior analysis report.

**Safety check first.** Before step 1, read MEDICATIONS.md and PROFILE.md. Do not design the experiment if any of these is true:
- The hypothesis falls outside the safety boundary at the end of this mode.
- The intervention could interact with a medication the user takes, prescription or over the counter.
- The user is pregnant, trying to conceive, or breastfeeding, and the intervention is a new supplement or herbal product, fasting, or a major change in diet or exercise. These go to their clinician first.
- It involves fasting or a major change in diet or exercise, and the user has a chronic condition or a history of disordered eating.
- The intervention is a new supplement or herbal product, or a higher dose of one, and PROFILE.md records a condition that can change its safety, such as kidney or liver disease. Upper intake levels are set for healthy people and do not cover these conditions.
- If pregnancy or breastfeeding is possible and PROFILE.md does not say, ask before designing anything.
- It would take a nutrient's total daily intake from all supplement sources above the tolerable upper intake level from the user's national authority (for example, the US and Canadian Dietary Reference Intakes from the National Academies, or EFSA), in its current version and for the user's life stage. Compute the total with code from SUPPLEMENTS.md, any medicine in MEDICATIONS.md that contains the nutrient, and the planned dose, and say whether each mineral dose is elemental or compound weight.
- Its target is a red-flag symptom that needs prompt clinical evaluation: chest pain, pressure, or tightness; fainting; new shortness of breath; a new or worsening severe headache; new neurological symptoms such as weakness, numbness, trouble speaking, or vision loss; blood in stool, urine, or vomit; unexplained weight loss; or a sustained, unexplained change in resting heart rate. Recommend telling a clinician promptly, and follow `skills/SAFETY.md` if it may be an emergency now. Red-flag symptoms are never experiment targets.

In each case, put the question in DOCTOR_QS.md for a clinician instead, and tell the user why no experiment was designed. If a clinician later agrees to the experiment, design it then.

1. **Sharpen the hypothesis until it is falsifiable.** "Magnesium helps my sleep" becomes "Consolidating to a single evening dose of magnesium glycinate (200 mg of elemental magnesium) changes mean sleep duration or sleep latency by a measurable amount within 4 weeks." If the user's hypothesis contains multiple variables, split it into sequential experiments and say so.
2. **Choose the outcome metric and its source.** The metric must be something already captured passively (wearable, vitals, CGM, labs) or cheaply loggable. An experiment whose outcome depends on new manual logging effort will die of friction; flag that risk if it exists.
3. **Establish the baseline.** Compute the current value of the outcome metric from existing data. Minimum baseline window: 14 days for daily metrics, or per the PATTERN_DETECTION minimum-data table for the pattern type. If existing data cannot support a baseline, the first phase of the experiment is collecting one.
4. **Design the windows.** Baseline, intervention, and, where feasible, reversal (return to baseline conditions). Make each intervention window at least as long as the expected time to effect for that intervention and outcome, and name the source for that time. A single reversal (baseline, intervention, baseline again) strengthens causal inference; repeated, randomized alternation of periods, with washout and blinding where feasible, is stronger. Whichever design you choose, state it, the washout, and the reason for the choice. When reversal is not feasible (irreversible interventions, safety), say why in the design. When the effect should start and fade quickly, use the stronger design:
   - **Repeat and randomize.** Use paired blocks (for example, two weeks on and two weeks off, repeated three times) and set the order within each pair at random, generated with code and written into the design before the start. A fixed order (always on, then off) mixes the intervention up with everything else that changes over time: seasons, training load, the novelty of trying something.
   - **Wash out.** Leave a gap between blocks long enough for the previous condition to wear off, and leave it out of the comparison. If nobody knows how long the carryover lasts, say so and choose a longer gap.
   - **Blind where you can.** If someone else can prepare identical-looking doses (the supplement and a look-alike placebo), the user cannot tell which block they are in, which keeps expectation out of self-rated outcomes. When blinding is not possible, say so and name the outcomes most exposed to expectation (usually the self-rated ones).
   - **Compare blocks, not days.** Consecutive days are not independent: one night's sleep predicts the next. Summarize each block (mean or median) and compare the block summaries; never treat each day as a separate data point.
   - **Describe the design completely:** number and length of blocks, how the order was randomized, washout, blinding, and how each outcome is measured. These are the items the CONSORT extension for N-of-1 trials (CENT 2015) asks published N-of-1 trials to report, and they make a personal experiment readable by a clinician.
5. **Pre-commit the criteria.** Success criterion with an actual number. Kill criterion for early termination (adverse symptoms, unacceptable disruption); if adverse symptoms end an experiment, the user also tells a clinician. Evaluation date.
6. **Check the calendar.** Read TIMELINE.md and EXPERIMENTS.md for conflicts: no overlapping experiments touching the same outcome metric, no known confounding events (travel, medication changes) inside the windows if avoidable.
7. **Write the entry** to EXPERIMENTS.md (Active section, next EXP number) and confirm the start date with the user.

**Safety boundary:** this skill designs experiments on supplements, timing, sleep, exercise, and diet. It does not design experiments that start, stop, or change the dose of a prescription medication. It also does not design experiments involving injectables, hormones, research peptides, unapproved drugs, or anything sold "not for human use," whether or not a prescription is involved. If the hypothesis involves any of these, the output is a set of questions for the prescriber or clinician (append to DOCTOR_QS.md), not an experiment. The safety check at the start of this mode covers medication interactions, conditions recorded in PROFILE.md, pregnancy and breastfeeding, fasting and major diet or exercise changes, upper intake levels, and red-flag symptoms.

### Mode 2: Status check

For each Active experiment: where is it in its window, is the data actually being captured, have any kill criteria triggered, is the evaluation date approaching. Flag experiments past their evaluation date as overdue. MAINTENANCE calls this mode.

### Mode 3: Evaluate

When an evaluation date arrives:

1. Compute the outcome metric for each window from the source data, with code when you can run it (block summaries, not day-by-day comparisons, for multi-block designs). If you cannot run code, say so and show the arithmetic.
2. Compare against the pre-committed criterion. The criterion in the file is the only criterion; if the result is interesting in some other way, that observation seeds a new experiment, it does not rescue this one.
3. Inventory confounders that actually occurred during the windows (from journal, TIMELINE, wearable anomalies).
4. Verdict: confirmed (the pre-committed criterion was met), refuted, inconclusive, or aborted. Move the entry to Completed with result, verdict, and decision.
5. If the verdict changes a protocol, log the change in PROTOCOLS.md and note follow-up (e.g., a lab recheck if the intervention should move a biomarker).
6. Save the evaluation report.

## Output format (evaluation report)

```
## Experiment Evaluation: [EXP-NNN name]
Evaluated: [date]

**Hypothesis:** [as pre-registered]
**Pre-committed criterion:** [as written before start]
**Design:** [blocks and lengths, randomized order, washout, blinded or not]

### Result
[Baseline value] → [intervention value] ([delta], vs criterion of [threshold])
[Reversal value if run]

### Verdict: [confirmed / refuted / inconclusive / aborted]
[2-3 sentences. The numbers against the criterion, nothing else.]

### Confounders that occurred
[What happened during the windows that could contaminate the result, or "none identified"]

### Decision
[What changes: adopt, drop, re-test with a better design]

### What a better version of this experiment would do
[Honest note on design weaknesses discovered in the running]
```

## Important notes

- **The pre-commitment is the product.** An experiment evaluated against criteria invented after seeing the data is a story, not a test. Never soften a criterion at evaluation time.
- **One variable.** If the user changed other things mid-window (new supplement, travel, illness), the verdict is inconclusive, not confirmed. Say so plainly.
- **Effect sizes over feelings.** Report the measured delta with its baseline variability context. A +10 minute sleep change against ±40 minute nightly variance over 14 nights is noise; say so.
- **Negative results are wins.** A refuted hypothesis that stops a $40/month supplement is one of the highest-ROI outputs this system produces. Present refutations with the same energy as confirmations.
- **This is not medical research.** Results inform personal decisions and clinical conversations. Anything involving prescription medications, symptoms of concern, or surprising results belongs in DOCTOR_QS.md for a professional.
