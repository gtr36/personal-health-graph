---
schema_version: "0.4.0"
type: meta
created: 2026-08-14T10:00:00-06:00
updated: 2026-08-14T10:00:00-06:00
tags: [sample, demo, fictional]
---

# Sample Graph — Sam Rivera (Fictional Demo Patient)

**Everything in this directory is synthetic.** Sam Rivera is not a real person. Every lab value, genotype, symptom, provider, and journal entry was invented for demo and evaluation purposes. No real person's data is included, and any resemblance to a real person is coincidental. Real labs, devices, and brands are named for realism only: every report, value, reference range, dose, and price attributed to them is invented and is not that company's actual report or product.

## What this is

A fully populated Personal Health Graph for a fictional patient, built so you can:

1. **Demo the system** without exposing anyone's real health data.
2. **Evaluate an AI's analysis quality.** Several findings are deliberately planted in the data. They are recoverable by careful cross-file analysis but never stated outright. A strong analysis finds them; a shallow one misses them or invents patterns that are not there.

## The patient in one paragraph

Sam Rivera, 38, software product manager in Denver. Mild hypertension on lisinopril since June 2025. Father had an MI at 52, so Sam started a statin in January 2026 for primary prevention. Recurring migraines, a WHOOP 4.0, labs through Quest and Function Health, 23andMe genetics, a supplement stack, and a habit of logging much more when anxious. The record runs June 2025 through August 2026.

## How to use it

Point your AI at this `sample/` directory and run any skill from `skills/`. Start with **BASELINE_REPORT**, then try SYMPTOM_ANALYSIS, RISK_ASSESSMENT, SUPPLEMENT_REVIEW, and PATTERN_DETECTION. The file layout mirrors the real graph structure, so every skill's `reads:` list resolves the same way (treat `sample/` as the graph root).

A demo run treats `sample/` as read-only. Skills write nothing to its state files or to your own graph: questions they would queue go in the report, and the report is shown in chat or saved to a folder outside both.

## Spoiler warning

`ANSWER_KEY.md` lists every planted finding and what a strong analysis should surface. **Do not give ANSWER_KEY.md to the AI before running an analysis if you want a fair test.** Run the skill first, then score the output against the key.

## Contents

```
sample/
├── README.md                    ← you are here
├── ANSWER_KEY.md                ← SPOILERS: the planted findings, as an eval rubric
├── PROFILE.md
├── MEDICATIONS.md
├── SUPPLEMENTS.md
├── PROTOCOLS.md
├── LABS_HISTORY.md
├── GENETICS.md
├── DOCTOR_QS.md
├── EXPERIMENTS.md               ← N-of-1 experiment log (one completed, one active)
├── TIMELINE.md                  ← chronological event spine, June 2025 to August 2026
├── symptoms/                    ← 2026-02 through 2026-07
├── journal/                     ← 2026-05 through 2026-07
└── integrations/
    ├── labs/                    ← three panels: Quest, Function Health, Quest
    ├── wearable_daily/          ← WHOOP monthly summaries, 2026-03 through 2026-07
    ├── vitals/                  ← home BP and weight, 2026-06 and 2026-07
    └── assessments/             ← two GAD-7 administrations
```

Directories that exist in a real graph but are intentionally absent here: `inbox/`, `reports/`, `integrations/raw/`, and the integration types Sam does not use (cgm, microbiome, imaging summaries, and so on). Raw exports referenced in frontmatter (`source_file:` fields) are not included.

## Notes for eval use

- Internal consistency is intended: symptom timestamps line up with wearable entries, LABS_HISTORY matches the panel files to the digit, and medication start dates match the visit log and protocol change log. Before scoring a reported contradiction as a hallucination, check it against the cited lines. A verified contradiction is a correct finding; report it to the project so the sample can be fixed.
- Treat 2026-08-14 as today when running skills on this sample. If an analysis uses the real current date, credit correct overdue and stale-item flags (ANSWER_KEY.md gives examples).
- Logging density varies on purpose (May 2026 is dense, June is sparse). That is part of the eval.
- **What FACT_AUDIT foundation mode should return here.** Genetics: all 7 rows UNVERIFIABLE, because the raw 23andMe file is not included. A good audit still confirms that each row agrees with the verbatim line in the GENETICS.md Verification Log and reads the strand correctly (rs1801133 AG = 677CT; rs6025 CC = non-carrier, although the GRCh37 reference base there is the Leiden allele), and it keeps the CYP2C19 and SLCO1B1 calls provisional pending clinical testing. Labs: every ✓ value matches its panel summary, as the 2026-08-14 pass recorded, and nothing can be checked past the summaries because the original PDFs are not included; the TC/HDL ratio has no panel row, so it is UNVERIFIABLE (it recomputes to 3.8 from total cholesterol and HDL-C). Regimen: MEDICATIONS.md and SUPPLEMENTS.md agree with the visit log in DOCTOR_QS.md and the PROTOCOLS.md change log.
- Every file carries a fictional-data marker in an HTML comment near the top.
