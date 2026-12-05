---
schema_version: "0.4.0"
type: integration
tier: summary
instrument: # e.g., PHQ-9, GAD-7, PSQI, ESS, SF-36
date: # YYYY-MM-DD
administered_by: # self, provider name, clinical setting
source: # e.g., self-administered, provider name, screening portal
created: # YYYY-MM-DDTHH:MM:SS±HH:MM
updated: # YYYY-MM-DDTHH:MM:SS±HH:MM
tags: [assessment, instrument-name]
---

# [Instrument Name] — [Date]

## Score Summary
- **Total score:** 
- **Severity/category:** <!-- e.g., mild, moderate, severe — per instrument cutoffs -->
- **Prior score:** <!-- last administration date and score for quick comparison -->
- **Trend:** <!-- of the total score only: improving, stable, worsening, first administration -->
- **Safety item (PHQ-9 item 9, or any suicide or self-harm item):** <!-- positive (any answer other than "not at all") or negative, and whether a clinician followed up. A flag, never trended. A recent positive answer, or any positive answer with no record that a clinician followed up, means skills/SAFETY.md applies. -->

## Item Responses
<!-- Record individual item responses if available, exactly as answered. This enables more granular analysis. -->
<!-- Most instruments use a 0-3 or 0-4 Likert scale per item. -->
<!-- Exception: an item about thoughts of death, suicide, or self-harm (PHQ-9 item 9, or a similar item on another instrument) is a safety flag, not data for analysis. Record it exactly as answered and fill in the Safety item line above. Skills never trend, average, chart, or correlate it, whatever the total score. If you are filling this in yourself and the answer is positive, contact a clinician or a crisis line the same day (in the US and Canada, call or text 988; elsewhere, findahelpline.com lists local lines), or your local emergency number if you are in danger. -->

| Item | Description | Score |
|------|------------|-------|
| | | |

## Context
- **Administered by:** <!-- self-report, PCP, psychiatrist, psychologist, screening portal -->
- **Setting:** <!-- routine visit, intake, follow-up, self-administered at home -->
- **Relevant context:** <!-- recent life events, medication changes, protocol changes, sleep disruption -->

## Clinical Notes
<!-- Provider interpretation, recommendations, or follow-up plan if administered clinically. -->
<!-- If self-administered: your own observations about what might be driving the score. -->

## Linked Files
<!-- Cross-reference related data that provides context for this score. -->
<!-- - SUPPLEMENTS.md → recent changes to mood-affecting supplements -->
<!-- - symptoms/YYYY-MM.md → recent symptom entries -->
<!-- - integrations/wearable_daily/ → sleep and HRV trends around this date -->
<!-- - journal/YYYY-MM.md → relevant observations -->
