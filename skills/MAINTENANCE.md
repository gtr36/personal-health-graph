---
schema_version: "0.4.0"
type: skill
name: Maintenance
description: Periodic review and auto-update of the Personal Health Graph. Audits file staleness, validates cross-references, updates derived data, identifies new data to import, and keeps the system current.
reads:
  - "**all files**"
connectors_optional:
  - Gmail (detect new lab results, provider messages)
  - Google Calendar / Fantastical (upcoming appointments → trigger DOCTOR_PREP)
  - Apple Reminders (create follow-up reminders)
  - Granola (detect new health-related meetings → trigger MEETING_TO_PROTOCOL)
  - Linear (create/update issues for maintenance tasks)
writes:
  - frontmatter timestamps and entry counts, MANIFEST.md file_count, EXPENSES.md totals, and TIMELINE.md (safe auto-updates, Phase 5)
  - DOCTOR_QS.md (queued questions, such as drug-gene pairs for the prescriber)
  - any other change only after the user confirms it
frequency: weekly recommended, monthly minimum
trigger: scheduled or on-demand
output_format: maintenance report + updated files + queued actions
saves_to: reports/maintenance_YYYY-MM-DD.md
---

# Skill: Maintenance

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Keep the Personal Health Graph current without requiring the user to manually audit 30+ files. This skill is designed to run on a recurring schedule (weekly or monthly) or on-demand. It reads every file, identifies what's stale or incomplete, makes safe auto-updates where possible, and surfaces everything else as a concise action list.

A health graph that's 6 months out of date is worse than no health graph at all — it gives false confidence. This skill prevents that.

## When to use
- **Weekly (recommended):** Quick check. Takes 2-3 minutes. Catches stale data, flags upcoming retest dates, reminds about logging gaps.
- **Monthly:** Deeper audit. Reviews all cross-references, recalculates expense totals, identifies emerging data gaps.
- **After a health event:** New lab results, doctor visit, medication change, new diagnosis, supplement stack change.
- **Before running a major analysis skill:** Run MAINTENANCE first to ensure MASTER_ANALYSIS, HEALTH_MEMO, or RISK_ASSESSMENT are working with current data.

## Instructions for LLM

### Phase 1: File Staleness Audit

Read every file's frontmatter (specifically `updated` timestamps and entry dates). Build a staleness report, computing each file's age in days with code when you can run it:

**Staleness thresholds:**

| File / Directory | Fresh | Aging | Stale | Critical |
|-----------------|-------|-------|-------|----------|
| PROFILE.md | < 90 days | 90-180 days | 180-365 days | > 365 days |
| MEDICATIONS.md | < 90 days | 90-180 days | 180-365 days | > 365 days |
| EXPERIMENTS.md | (deadline-based — flag any active experiment past its evaluation date) | | | |
| TIMELINE.md | (derived — flag if any source file is newer than the last rebuild) | | | |
| SUPPLEMENTS.md | < 30 days | 30-90 days | 90-180 days | > 180 days |
| PROTOCOLS.md | < 60 days | 60-180 days | 180-365 days | > 365 days |
| LABS_HISTORY.md | < 90 days | 90-180 days | 180-365 days | > 365 days |
| GENETICS.md | < 365 days | 1-2 years | 2-3 years | > 3 years* |
| symptoms/ | < 7 days | 7-30 days | 30-90 days | > 90 days |
| journal/ | < 7 days | 7-30 days | 30-90 days | > 90 days |
| integrations/wearable_daily/ | < 7 days | 7-30 days | 30-60 days | > 60 days |
| integrations/healthkit/ | < 7 days | 7-30 days | 30-60 days | > 60 days |
| integrations/labs/ | < 90 days | 90-180 days | 180-365 days | > 365 days |
| integrations/assessments/ | < 45 days | 45-90 days | 90-180 days | > 180 days |
| integrations/cycle/ | < 45 days | 45-90 days | 90-180 days | > 180 days |
| integrations/vitals/ | < 30 days | 30-90 days | 90-180 days | > 180 days |
| integrations/cgm/ | (wear-period based — flag only if a wear period ended > 6 months ago with no note) | | | |
| integrations/nutrition/ | < 30 days | 30-90 days | 90-180 days | > 180 days |
| integrations/microbiome/ | < 1 year | 1-2 years | 2-3 years | > 3 years |
| integrations/imaging/ | < 1 year | 1-2 years | 2-3 years | > 3 years |
| DOCTOR_QS.md | < 30 days | 30-90 days | 90-180 days | > 180 days |
| EXPENSES.md | < 90 days | 90-180 days | 180-365 days | > 365 days |

*Genetics data doesn't go stale in the same way — your genotype doesn't change. But interpretation evolves as new research is published. Re-running MASTER_ANALYSIS Phase 2 annually can surface new clinically significant findings from the same raw data.

**For each stale or critical file, note:**
- Last updated date
- What specific data might have changed
- Recommended action (update, verify, reimport)

### Phase 2: Cross-Reference Validation

Check that cross-references between files are consistent:

**2A: Supplement ↔ Lab concordance**
- Every supplement in SUPPLEMENTS.md with a "Linked labs" field → verify those biomarkers exist in LABS_HISTORY.md
- Every supplement with a "Linked genetics" field → verify those variants exist in GENETICS.md
- Flag: supplements that have been active > 90 days with no linked lab marker being tracked

**2B: Medication ↔ Pharmacogenomics**
- Every medication in MEDICATIONS.md (Active and PRN) → check against pharmacogenomic data in GENETICS.md
- Flag: medications without PGx review, especially CYP2D6/CYP2C19/CYP2C9 substrates. Queue any drug-gene match in DOCTOR_QS.md as a question for the prescriber, never as a medication change; a call from consumer data is provisional until clinical pharmacogenomic testing confirms it.
- Flag: medications with a "Linked labs" safety marker (the monitoring test and interval named in the drug's label or the prescriber's plan, for example kidney function and potassium for some blood pressure medicines) that has no value within that interval in LABS_HISTORY.md. This is a safety item (2I).

**2C: Protocol Changes Log ↔ Lab Timeline**
- Protocol changes in PROTOCOLS.md → check whether relevant labs were drawn before and after the change
- Flag: protocol changes meant to move a lab marker that has not been measured since. Frame each as a question for the clinician about whether a follow-up test is worthwhile; some guidelines suggest against routine retesting (for example, the Endocrine Society's 2024 vitamin D guideline suggests against routine 25(OH)D testing in the general population, including routine follow-up testing to guide dosing; check its current version).

**2D: DOCTOR_QS.md ↔ Visit History**
- Questions marked as queued → have they been asked? (check visit log for subsequent visits)
- Action items from prior visits → have they been completed?
- Flag: questions queued for > 90 days without a visit. Overdue follow-ups are safety items (2I).

**2E: EXPENSES.md ↔ SUPPLEMENTS.md**
- Supplements active in SUPPLEMENTS.md → do they appear in EXPENSES.md?
- Cost per month in EXPENSES.md → does it match the individual costs in SUPPLEMENTS.md?
- Flag: discrepancies, missing items

**2F: EXPERIMENTS.md status**
- Run the EXPERIMENT skill's status-check mode: any active experiment past its evaluation date is overdue — flag it for evaluation
- Any hypothesis flagged as "suggested test" in a recent analysis report with no corresponding experiment → surface as a candidate for design

**2G: Foundation verification status**
- When did the last FACT_AUDIT foundation pass run? (Check the Verification Logs in GENETICS.md and LABS_HISTORY.md. Each entry's heading starts with its date: `### YYYY-MM-DD | [full | flagged rows + sample] | [method and model]`.)
- Flag: GENETICS.md populated but never verified; bulk INTAKE runs since the last foundation audit; INTAKE "verification needed" items older than 30 days; genetics verification older than 12 months (re-verification, and separately annual re-interpretation — the genotype doesn't change, but the research about it does)
- Flag: flagged lab values without a ✓ verification mark — these drive decisions and deserve verification first
- Flag: any value still recorded as `UNREADABLE` from an earlier intake, with the file it came from

**2H: Medications taken without a prescription**
- Any entry in the MEDICATIONS.md section for products taken without a prescription that has no matching item in DOCTOR_QS.md → queue "tell my clinician about [product]"
- Active medications with a Monitoring line whose labs are overdue per that line → flag as a safety item (2I)

**2I: Safety items (every run, including a weekly quick check)**
- Medication safety labs overdue per the drug's label or the prescriber's plan (from 2B and 2H)
- Clinical follow-ups that are overdue, or that a clinician or report marked urgent (from 2D and the follow-up recommendations in `integrations/imaging/`)
- Any value or finding needing prompt attention: a lab flag of critical or panic, a report recommending urgent or time-bound follow-up, or a result far outside its reference range, with no record that a clinician has acted on it
- Any red-flag symptom in `symptoms/` or `journal/` that no clinician has heard about (see `skills/SAFETY.md`)

Safety items go first in the report, are never cut for length, and do not count toward the three-item limit. If one could be an emergency now, follow `skills/SAFETY.md`.

### Phase 3: Data Completeness Check

Compare current state against the BASELINE_REPORT data completeness framework:

- Has the data completeness score improved since last maintenance run?
- Are there critical gaps that were flagged in the last BASELINE_REPORT that are still unresolved?
- Are there new data sources the user has mentioned (in journal/ or observations) that haven't been formally imported?
- Which template release is this graph on (MANIFEST.md)? If the user has downloaded a newer release, suggest running `skills/UPGRADE.md` from it.

### Phase 4: Connector-Driven Updates (if connectors available)

**Gmail scan (if connected):**
- Search for new lab result notifications since last maintenance
- Search for provider messages that might contain action items
- Search for appointment confirmations (upcoming appointments to prep for)
- Flag: "I found 2 new lab result emails from Function Health. Want me to import them?"

**Calendar scan (if connected):**
- Check for upcoming medical appointments in the next 30 days
- Flag: "You have a cardiology appointment on [date]. Want me to run DOCTOR_PREP?"
- Check for overdue health events (lab draws, follow-ups that should have happened)

**Granola scan (if connected):**
- Check for recent health-related meetings that haven't been processed through MEETING_TO_PROTOCOL
- Flag: "I found a meeting with Dr. [Name] on [date] that hasn't been captured. Want me to process it?"

### Phase 5: Safe Auto-Updates

The following updates can be made automatically (without user confirmation):

- **Frontmatter timestamps:** Update `updated` fields on any file modified during this maintenance run
- **Entry counts:** Recalculate `entry_count` in log file frontmatter
- **MANIFEST.md:** Update `file_count` if new files have been added
- **EXPENSES.md:** Recalculate monthly totals from SUPPLEMENTS.md if individual supplement costs are documented
- **TIMELINE.md:** Rebuild via `skills/TIMELINE.md` if any source file is newer than the timeline's last rebuild

All other updates require user confirmation before execution.

### Phase 6: Generate Maintenance Report

```
# PHG Maintenance Report
**Date:** [date]
**Frequency:** [weekly / monthly / ad hoc]
**Last maintenance:** [date of prior run, or "first run"]

---

## Needs prompt attention
[Every safety item from 2I, each with its source file, date, and next step (for example, contact the prescriber or the ordering clinician). If none: "No safety items."]

---

## File Health Dashboard

| File | Status | Last Updated | Action Needed |
|------|--------|-------------|---------------|
[One row per file/directory — status: ✅ Fresh, ⚠️ Aging, 🔴 Stale, ⛔ Critical]

**Overall health score:** [X / 10] (based on proportion of files that are Fresh or Aging)

---

## Cross-Reference Issues
[List any broken or inconsistent cross-references found in Phase 2]

## Data Gaps
[Gaps identified that would meaningfully improve analysis quality]

## Connector Findings
[New data detected via Gmail, Calendar, Granola — if connectors available]

---

## Action Items

### Auto-completed (no action needed)
- [List any safe auto-updates performed]

### Quick updates (< 5 min each)
- [Things the user can update quickly — e.g., "Verify supplement stack is still current"]

### Data imports needed (15-60 min)
- [New lab results to import, wearable data to export, etc.]

### Analysis recommended
- [Skills that should be re-run based on new data or staleness — e.g., "RISK_ASSESSMENT hasn't been run since new lipid panel was added"]

### Upcoming triggers
- [Appointments in the next 30 days that should trigger DOCTOR_PREP]
- [Lab retest dates approaching]
- [Supplement reorder dates approaching]

---

## Recommended Next Maintenance
**Date:** [1 week from now for weekly, 1 month for monthly]
**Priority items for next run:** [anything deferred from this run]
```

## Scheduling this skill

### With a local scheduler
Use a scheduler that runs on your own machine, such as a desktop AI app's local scheduled tasks (in the Claude desktop app, a local scheduled task set to run only on this computer). A local run can read your graph where it lives. Good cadences:
- Weekly quick audit (Phase 1, the 2I safety items, and the Phase 6 summary)
- Monthly deep audit (all phases)

Point the task at the graph folder itself. If the scheduler offers to run each task in a separate git worktree, leave that off: a fresh worktree does not contain your gitignored health files. A local scheduled task runs only while the app is open and the computer is awake. Schedulers run on a clock, not when files change, so after a large intake, run this audit yourself.

Cloud-hosted schedulers run on a fresh copy of a code repository on someone else's servers, so they cannot see a private graph on your computer. Never push your graph to a remote repository to make a cloud schedule work.

### In any LLM
Paste this skill and say: "Run a maintenance check on my Personal Health Graph." The LLM will read all files and produce the report.

### Calendar reminder approach
If scheduling isn't available, create a recurring calendar event:
- Weekly: "PHG Quick Check" — open your LLM, paste MAINTENANCE.md, review the report
- Monthly: "PHG Deep Audit" — same, but allocate 30 minutes for follow-up actions

## Important notes
- **This skill reads everything.** It needs access to all PHG files to do its job. If running in a context-limited environment, prioritize what the 2I safety items need (MEDICATIONS.md, LABS_HISTORY.md, DOCTOR_QS.md, and recent symptoms/ entries), then PROFILE.md, SUPPLEMENTS.md, and PROTOCOLS.md.
- **Don't over-maintain.** Weekly is enough for most people. The goal is to prevent decay, not to create busywork. If all files are Fresh, no cross-reference issues exist, and there are no safety items, the report should say: "Everything looks good. No action needed."
- **The action items are the output.** A maintenance report that identifies 12 issues but the user never acts on them is worse than no report: it creates anxiety without progress. Keep routine items short and prioritized, three at most. Safety items (an overdue medication safety lab, an overdue or urgent clinical follow-up, any value needing prompt attention, or a red-flag symptom no clinician has heard about) are always listed first and do not count toward the limit.
- **Staleness ≠ error.** A GENETICS.md file that hasn't been updated in 11 months is Aging, not wrong. The genotype hasn't changed. But the interpretation might benefit from a refresh.
- **First maintenance run doubles as a quality check.** After initial setup via QUICKSTART, running MAINTENANCE immediately catches any data quality issues from the onboarding process.
