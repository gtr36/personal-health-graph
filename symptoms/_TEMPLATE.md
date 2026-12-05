---
schema_version: "0.4.0"
type: log
period: # YYYY-MM
created: # YYYY-MM-DDTHH:MM:SS±HH:MM
updated: # YYYY-MM-DDTHH:MM:SS±HH:MM
entry_count: 0
tags: [symptoms, log]
---

# Symptoms — [Month Year]

<!--
HOW TO USE THIS FILE:
Nobody monitors this log, and an AI may not read an entry until days later. If a symptom
could be an emergency (for example chest pain or pressure, trouble breathing, face drooping,
arm weakness, trouble speaking, fainting, or bleeding that will not stop), call your local
emergency number first (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in
Australia). If you are having thoughts of suicide or of harming yourself, contact a crisis
line now: in the US and Canada, call or text 988; elsewhere, findahelpline.com lists free local lines
(skills/SAFETY.md lists more). Log it afterward.

Copy this template and rename it by month: 2026-01.md, 2026-02.md, etc.
Add a new entry each time you experience a symptom worth tracking.
Entries are append-only — never modify an existing entry (except to add a resolution note).
Separate entries with a horizontal rule (---).

The more context you capture at log time, the more powerful the pattern analysis becomes.
Even a 10-second voice note that captures "migraine, right side, didn't sleep well" is
valuable. The system should capture the rest (sleep data, supplement adherence, calendar
density, weather) automatically if integrations are connected.

ENTRY TEMPLATE — copy this block for each new entry:
-->

<!--
---

### Entry: YYYY-MM-DDTHH:MM:SS±HH:MM
- **Source:** text | voice | image | integration
- **Confidence:** 1.0 (for text/manual; lower for AI-parsed voice entries)
- **Type:** [migraine, fatigue, GI discomfort, muscle tension, brain fog, insomnia, etc.]
- **Severity:** X/10
- **Location:** [body location, if applicable]
- **Duration:** [estimated or actual]
- **Transcript:** "[what you said or typed]"
- **Context captured at log time:**
  - Sleep (source): [duration, HRV, recovery score]
  - Supplement adherence: [any skipped doses in past 24-48hr]
  - Calendar density: [number of meetings/events today]
  - Weather: [temperature, barometric pressure if available]
  - Geolocation: [city/location]
  - Last similar entry: [date and gap since last occurrence]
- **Linked files:**
  - [path to relevant file] → [what's linked and why]
- **Tags:** #symptom-type #contributing-factor #pattern-name

RESOLUTION NOTE (append to entry when symptom resolves):
- **Resolved:** YYYY-MM-DDTHH:MM (duration: Xhr)
- **What helped:** [medication, rest, intervention, nothing]
-->
