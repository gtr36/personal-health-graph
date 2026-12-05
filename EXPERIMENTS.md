---
schema_version: "0.4.0"
type: state
created:    # YYYY-MM-DDTHH:MM:SS±HH:MM
updated:    # YYYY-MM-DDTHH:MM:SS±HH:MM
tags: [experiments, n-of-1, hypotheses, protocols]
---

# Experiments

<!--
HOW TO USE THIS FILE:
This is the pre-registration log for your N-of-1 experiments. Every analysis skill in PHG ends
with testable hypotheses; this file is where hypotheses become designed tests instead of vibes.

The rules that make this work:
1. Design BEFORE you start. The success criterion, outcome metric, and evaluation date are
   written down before the intervention begins. No moving goalposts.
2. One variable at a time. An experiment that changes three things answers nothing.
3. Entries are append-only except the Status and Result fields. The design is never edited
   after the experiment starts — if the design was wrong, close the experiment and design
   a new one.
4. A negative result is a result. "No effect detected" kills a hypothesis and saves you
   money and attention. Log it with the same care as a win.
5. Safety first. No experiment starts, stops, or changes the dose of a prescription
   medication, and none uses injectables, hormones, research peptides, unapproved drugs, or
   anything sold "not for human use"; those become questions for the prescriber or
   clinician in DOCTOR_QS.md. No experiment targets a red-flag symptom (for example chest
   pain, fainting, new shortness of breath, a new severe headache, new weakness or
   numbness, or blood in stool or urine); those go to a clinician promptly. These also
   become questions in DOCTOR_QS.md and wait for a clinician's agreement before any
   experiment: an intervention that could interact with a medication you take (prescription
   or over the counter); fasting or a major change in diet or exercise if you have a
   chronic condition or a history of disordered eating; a new supplement or herbal product,
   fasting, or a major change in diet or exercise if you are pregnant, trying to conceive,
   or breastfeeding; a new supplement, or a higher dose of one, if you have a condition
   such as kidney or liver disease that can change its safety; and a dose that would take a
   nutrient's daily total from supplements and medicines above its tolerable upper intake
   level. If a kill criterion is met or a concerning symptom appears, stop and contact a
   clinician; if it could be an emergency, call your local emergency number.

The EXPERIMENT skill (skills/EXPERIMENT.md) designs entries for this file and evaluates them
against their own pre-committed criteria when the evaluation date arrives.
-->

## Active

<!--
TEMPLATE — copy this block for each experiment:

### EXP-[NNN]: [Short name]
- **Status:** active
- **Hypothesis:** [specific and falsifiable, e.g., "Eliminating caffeine after 12pm increases mean sleep duration by at least 20 minutes"]
- **Designed:** YYYY-MM-DD
- **Baseline window:** YYYY-MM-DD to YYYY-MM-DD ([what the baseline value is and where it comes from])
- **Intervention window:** YYYY-MM-DD to YYYY-MM-DD
- **Reversal/washout:** [planned reversal window, or "not feasible because X"]
- **Blocks and order:** [for repeated designs: number and length of blocks, and the randomized order, generated before the start]
- **Blinding:** [how, or "not blinded" and which outcomes are self-rated]
- **The one variable changed:** [exactly what changes and nothing else]
- **Outcome metric:** [the measurement and its source file, e.g., "mean sleep duration, integrations/wearable_daily/"]
- **Success criterion (pre-committed):** [the threshold that counts as confirmation]
- **Kill criterion:** [what would end the experiment early, e.g., adverse symptoms]
- **Evaluation date:** YYYY-MM-DD
- **Confounders to watch:** [travel, illness, concurrent changes]
-->

## Completed

<!--
When an experiment completes, move its block here and append:

- **Result:** [the measured outcome vs the pre-committed criterion, with actual numbers]
- **Verdict:** confirmed | refuted | inconclusive | aborted ([reason])
- **Decision:** [what changes as a result — adopted, dropped, needs a follow-up experiment]
- **Notes:** [confounders that occurred, what a better version of this experiment would do]
-->
