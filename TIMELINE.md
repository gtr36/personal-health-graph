---
schema_version: "0.4.0"
type: state
created:    # YYYY-MM-DDTHH:MM:SS±HH:MM
updated:    # YYYY-MM-DDTHH:MM:SS±HH:MM
tags: [timeline, chronology, events, derived]
---

# Health Timeline

<!--
HOW TO USE THIS FILE:
This is the derived chronological spine of your health graph — every dated event from every
file, flattened onto one timeline. It exists because health data is asynchronous: labs arrive
quarterly, wearable data daily, symptoms sporadically, medication changes on no schedule at
all. This file is the index that makes timing questions cheap to answer. Chronology is
necessary for a causal link but never sufficient on its own: this file shows what happened
when, not why.

This file is DERIVED — it is rebuilt from the source files by the TIMELINE skill
(skills/TIMELINE.md) and refreshed during MAINTENANCE runs. Don't hand-edit events here;
fix the source file and rebuild. The source files remain the truth.

Event types: diagnosis | medication | supplement | protocol | lab_draw | imaging | visit |
assessment | genetic_result | symptom_onset | symptom_resolved | experiment_start |
experiment_end | device | life_event

An assessment row names the questionnaire, never its item answers; PHQ-9 item 9 never
appears on the timeline. A genetic_result row records when results arrived, not genotypes.
-->

## Events

| Date | Type | Event | Source |
|------|------|-------|--------|
| | | | |

## Notable Sequences

<!--
The TIMELINE skill annotates sequences worth attention here: intervention-to-event lags,
event chains, and unexplained inflection points. Example:
- 2025-03-04 iron supplement start → 2025-03-09 first constipation entry (5-day lag) → source: SUPPLEMENTS.md, symptoms/2025-03.md
  Timing only. A possible effect is something to test or ask a clinician about, and no
  medication or clinician-directed supplement is stopped on the basis of this timeline.
-->

## Rebuild Log

<!--
- Rebuilt YYYY-MM-DD by [skill run]: [N] events from [M] source files
-->
