---
schema_version: "0.4.0"
type: meta
created: 2026-04-08
updated: 2026-12-04
file_count: 157
---

# Personal Health Graph — Manifest

## Schema Version
Schema 0.4.0 · Template release 0.5.2 (December 2026). See CHANGELOG.md for release history and SCHEMA.md for version history and migration notes.

## File Index

### Meta Files

| File | Purpose |
|------|---------|
| README.md | Project overview, quickstart guide, usage instructions |
| SCHEMA.md | Full schema documentation for humans and LLMs |
| MANIFEST.md | This file. Schema version, file index, file counts |
| CHANGELOG.md | Release history for the template |
| CONNECTORS.md | External MCP connectors and APIs catalog (input, research, output) |
| DISCLAIMER.md | Legal disclaimers, liability disclosures, assumption of risk |
| LICENSE | MIT License |
| CONTRIBUTING.md | Guidelines for community contributions |
| PHILOSOPHY.md | Why this exists, what I believe, and what this project will never do |
| AGENTS.md | Tool-agnostic instructions every AI agent reads: safety, data handling, file rules |
| CLAUDE.md | Claude Code specifics; imports AGENTS.md |
| .agents/skills/ | 20 thin SKILL.md wrappers in the cross-tool Agent Skills format, pointing at skills/ |
| .claude/skills/ | 20 thin SKILL.md wrappers: native Claude Code slash commands pointing at skills/ |
| .claude/commands/ | Legacy underscore slash commands (/health_memo and the rest), kept as aliases and removed in v0.6.0 |
| .claude/settings.json | Turns off Claude Code auto memory for this folder |
| .gitignore | Prevents accidental commits of personal health data |

### State Files
Files representing current truth. Modified in place when state changes.

| File | Purpose |
|------|---------|
| PROFILE.md | Demographics, conditions, allergies, providers, goals (medications pointer) |
| MEDICATIONS.md | Active, PRN, and discontinued medications with prescribers, indications, PGx notes, interactions |
| SUPPLEMENTS.md | Active stack with doses, timing, brands, rationale, genetic/lab citations |
| PROTOCOLS.md | Routines, exercise, nutrition, sleep, protocol change log |
| DOCTOR_QS.md | Queued questions for providers, visit summaries |
| EXPENSES.md | Consolidated cost tracking for all health interventions |
| LABS_HISTORY.md | Longitudinal biomarker table across all providers and draw dates |
| GENETICS.md | Clinically significant genetic variants with cross-references |
| EXPERIMENTS.md | Pre-registered N-of-1 self-experiments with pre-committed criteria |
| TIMELINE.md | Derived chronological spine of all dated events (rebuilt by the TIMELINE skill) |

### Log Files
Append-only files organized by month.

| Directory | Purpose | Naming |
|-----------|---------|--------|
| symptoms/ | Discrete health events with severity scores and clinical context | YYYY-MM.md |
| journal/ | Everything else: observations, patterns, hypotheses, voice notes, mood, dreams | YYYY-MM.md |

### Integration Files
Data from connected services, with README import guides in each directory.

| Directory | Purpose | Tier |
|-----------|---------|------|
| integrations/labs/ | Lab panel summaries from any provider | Summary |
| integrations/genetics/ | Genetic platform summaries | Summary |
| integrations/wearable_daily/ | Daily wearable metrics (WHOOP, Oura, Garmin, etc.) | Summary |
| integrations/healthkit/ | Apple HealthKit daily aggregates | Summary |
| integrations/microbiome/ | Gut microbiome test results | Summary |
| integrations/imaging/ | MRI, DEXA, CT, CAC, ultrasound reports | Summary |
| integrations/assessments/ | Standardized health assessment scores (PHQ-9, GAD-7, PSQI, SF-36, etc.) | Summary |
| integrations/cycle/ | Menstrual and fertility tracking data | Summary |
| integrations/vitals/ | Home measurements: blood pressure, weight, ECG events, spot checks | Summary |
| integrations/cgm/ | Continuous glucose monitoring daily summaries with meal context | Summary |
| integrations/nutrition/ | Macro tracking exports and dietary phase records | Summary |
| integrations/raw/ | Full-resolution raw exports (JSON/CSV/PDF) | Archive |

### Templates
Fixed rendering assets used by skills.

| File | Purpose |
|------|---------|
| templates/dashboard_shell.html | Self-contained HTML shell the DASHBOARD skill injects data into — all layout, styling, and rendering code; zero network requests |

### Sample
Fictional demo patient for evaluation and onboarding.

| Directory | Purpose |
|-----------|---------|
| sample/ | Fully populated fictional graph (Sam Rivera) with planted findings and an answer key — run any skill against it before importing real data |

### Inbox
Drop zone for unprocessed health files.

| Directory | Purpose |
|-----------|---------|
| inbox/ | Drop raw files (PDFs, CSVs, images, exports) here and run INTAKE skill to process them |

### Reports
Generated analysis output — the finished product of skill and workflow runs.

| Directory | Purpose | Naming |
|-----------|---------|--------|
| reports/ | Dated output files from every skill and workflow run: memos, risk assessments, supplement reviews, doctor prep briefs, pattern scans, interactive HTML dashboards, formal .docx/.pdf reports | [type]_YYYY-MM-DD.[ext] |

### Skills
Analysis methodology files that any LLM can execute against your data.

| File | Purpose |
|------|---------|
| skills/SYMPTOM_ANALYSIS.md | Cross-ref symptoms with sleep, supplements, calendar, wearables |
| skills/SUPPLEMENT_REVIEW.md | Evaluate stack efficacy against labs, genetics, and symptom trends |
| skills/DOCTOR_PREP.md | Compile structured visit summary, flag anomalies, format for physician |
| skills/PATTERN_DETECTION.md | Full-history scan for correlations, cascades, and anomalies |
| skills/MASTER_ANALYSIS.md | Comprehensive 5-phase analysis: labs → genetics → cross-ref → protocol |
| skills/HEALTH_MEMO.md | Amazon-style narrative health briefing with calibrated confidence |
| skills/BASELINE_REPORT.md | First-run assessment: baselines, gap analysis, 90-day roadmap |
| skills/RISK_ASSESSMENT.md | Risk factor review using the guideline-endorsed risk calculator for the user's region, pharmacogenomics, and genetic modifiers |
| skills/INTAKE.md | Scan inbox/, classify files (including FHIR and C-CDA record exports and quick notes), extract data, populate PHG, archive originals |
| skills/QUICKSTART.md | Guided onboarding wizard — 3-tier progressive setup from 15 min to full baseline |
| skills/MAINTENANCE.md | Scheduled review — staleness audit, cross-reference validation, auto-updates |
| skills/EXPERIMENT.md | Design, monitor, and evaluate N-of-1 self-experiments with pre-committed criteria |
| skills/FACT_AUDIT.md | Re-verify a report's claims, or the graph itself, against primary sources; best run blind |
| skills/SPECIALIST_TRANSLATOR.md | Specialty-native handoff briefs with pertinent negatives and draft diagnosis codes for clinician confirmation |
| skills/TIMELINE.md | Rebuild TIMELINE.md from all dated events with lag annotations |
| skills/DASHBOARD.md | Render the graph into a self-contained HTML dashboard via the fixed shell |
| skills/UPGRADE.md | Bring an existing graph up to a newer template release without touching its data |
| skills/SAFETY.md | The protocol every skill hands off to if someone may be in danger; not run on request |

### Workflow Skills
Multi-step automations that chain PHG analysis with external connectors.

| File | Purpose |
|------|---------|
| skills/workflows/MEETING_TO_PROTOCOL.md | Granola transcript → PHG updates → Calendar events → Linear issues |
| skills/workflows/PHYSICIAN_REPORT.md | PHG analysis → Notion/Gamma/Word report → follow-up reminders |
| skills/workflows/RESEARCH_ENRICHMENT.md | Validate findings via PubMed, Consensus, Clinical Trials, Scholar Gateway |
