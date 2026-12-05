# AGENTS.md

Instructions for AI agents working in a Personal Health Graph folder. Tools that support the AGENTS.md convention read this file automatically. Claude Code reads it through the import in `CLAUDE.md`.

## What this folder is

Personal Health Graph (PHG) is a structured markdown file system, not a software project. There is no build step, no test suite, and no dependencies. The "code" is methodology: skill files that tell an AI how to analyze the health data stored in this folder.

If the folder holds a real person's data, every file in it is sensitive health information. Read it, reason over it, and write to it only as the task requires.

## Safety comes first

If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

Five more rules hold for every task:
- Never tell the user to start, stop, or change the dose of a prescription medication. Turn it into a question for the prescriber.
- Never present output as a diagnosis. Skills produce hypotheses and questions for a clinician.
- Never lower the urgency of a finding because the user minimizes it or hopes it is nothing.
- Never turn a red-flag symptom (chest pain, fainting, new neurological symptoms, and similar) into a self-experiment or a pattern to watch. It goes to a clinician, even if the episode has passed.
- Never average, chart, or trend PHQ-9 item 9 (thoughts of being better off dead or of self-harm). It is a safety flag; trend only the PHQ-9 total.

## Running skills

Skills live in `skills/*.md` and `skills/workflows/*.md`. To run one, read the skill file and follow its instructions against the files listed in its `reads:` frontmatter field.

Entry points:
- `skills/INTAKE.md`: process files dropped in `inbox/` into structured graph files
- `skills/QUICKSTART.md`: guided onboarding; run first on a new graph
- `skills/MAINTENANCE.md`: scheduled audit of staleness and cross-reference validity
- `skills/UPGRADE.md`: bring an existing graph up to a newer template release without touching its data

Analysis skills (need populated data):
- `skills/SUPPLEMENT_REVIEW.md`: supplement stack against labs and genetics
- `skills/SYMPTOM_ANALYSIS.md`: symptoms against sleep, wearables, and supplements
- `skills/PATTERN_DETECTION.md`: full-history scan for correlations and anomalies
- `skills/DOCTOR_PREP.md`: structured visit summary for a provider
- `skills/MASTER_ANALYSIS.md`: comprehensive five-phase analysis
- `skills/HEALTH_MEMO.md`: narrative health briefing
- `skills/BASELINE_REPORT.md`: first-run assessment with gap analysis
- `skills/RISK_ASSESSMENT.md`: cardiovascular and genetic risk review
- `skills/EXPERIMENT.md`: design and evaluate N-of-1 self-experiments (writes `EXPERIMENTS.md`)
- `skills/FACT_AUDIT.md`: re-verify a report's claims, or the graph itself, against primary sources
- `skills/SPECIALIST_TRANSLATOR.md`: specialty-native handoff briefs
- `skills/TIMELINE.md`: rebuild `TIMELINE.md`, the derived chronological event spine
- `skills/DASHBOARD.md`: render the graph into a self-contained HTML dashboard by injecting data into `templates/dashboard_shell.html` (never edit the shell's markup or add external resources)

Workflow skills (chain external connectors):
- `skills/workflows/MEETING_TO_PROTOCOL.md`: doctor visit transcript to graph updates
- `skills/workflows/PHYSICIAN_REPORT.md`: graph analysis to a formal physician report
- `skills/workflows/RESEARCH_ENRICHMENT.md`: validate findings against published research

`skills/SAFETY.md` is not run on request. It is the protocol every skill hands off to when the safety stop applies.

**Demo data:** `sample/` holds a fully populated fictional patient with planted findings documented in `sample/ANSWER_KEY.md`. Use it to demo skills or benchmark analysis quality. A demo run treats `sample/` as read-only. Skills write nothing to its state files or to your own graph: questions they would queue go in the report, and the report is shown in chat or saved to a folder outside both. Never mix sample data into a real graph.

## How to handle data

- **Compute, don't estimate.** Any number that takes more than reading a single value (averages, trends, correlations, counts of days, percent changes, unit conversions, risk scores) must be computed with code whenever you can run code. Say which numbers were computed. If you cannot run code, say so and show the arithmetic so a person can check it.
- **Never guess a value.** If a value is unreadable or ambiguous (a blurry scan, a cut-off digit, an unclear unit or decimal point), record it as `UNREADABLE` with the reason and ask. Never fill it in from context, reference ranges, or earlier results.
- **Cite the source.** Every lab value points to its panel file and draw date. Every genotype records the verbatim raw-file line it came from (see `GENETICS.md`).
- **Look before concluding.** Before weighing a hypothesis the user offers, list what the data alone supports. Report both, including when the data points somewhere else.
- **Genetic results need consent and confirmation.** Ask before determining or reporting APOE or any high-penetrance disease gene result. Treat rare variant calls and pharmacogenomic calls from consumer raw data as unconfirmed until clinical testing confirms them.

## File modification rules

**State files** (`PROFILE.md`, `MEDICATIONS.md`, `SUPPLEMENTS.md`, `PROTOCOLS.md`, `DOCTOR_QS.md`, `EXPENSES.md`, `LABS_HISTORY.md`, `GENETICS.md`, `EXPERIMENTS.md`, `TIMELINE.md`): modify in place; they represent current truth. Two exceptions: experiment designs in `EXPERIMENTS.md` are never edited after an experiment starts (only status and result fields), and `TIMELINE.md` is derived, so fix the source files and rebuild it with `skills/TIMELINE.md` rather than editing events by hand.

**Log files** (`symptoms/YYYY-MM.md`, `journal/YYYY-MM.md`): append only. Never modify existing entries. One file per month named `YYYY-MM.md`, copied from the `_TEMPLATE.md` in each directory.

**Integration files** (`integrations/*/`): create a new file per import. Per-event integrations (labs, genetics, imaging, microbiome, assessments) use `[provider]_[YYYY-MM-DD].md`; monthly rollups (wearable_daily, healthkit, cycle) use `YYYY-MM.md`. Each subdirectory's README has format guidance.

**Reports** (`reports/`): write new dated files, never overwrite. Convention: `[type]_YYYY-MM-DD.[ext]`.

## Schema requirements

Data files (state, log, and integration files) include YAML frontmatter with at minimum:

```yaml
schema_version: "0.4.0"
type: state | log | integration | skill | meta
created: ISO 8601 datetime
updated: ISO 8601 datetime
tags: [array, of, tags]
```

Skill files, and meta files that carry frontmatter, need only `schema_version` and `type`; documentation files may omit frontmatter. See the YAML Frontmatter section of `SCHEMA.md`.

Log entries within monthly files are separated by `---` and follow `SCHEMA.md#entry-structure-log-files`.

## Architecture

```
inbox/ (raw files)
  → INTAKE skill
    → integrations/*/   (structured summaries)
    → state files       (LABS_HISTORY, GENETICS, PROFILE, MEDICATIONS, SUPPLEMENTS)
    → integrations/raw/ (archived originals)
  → analysis skills
    → reports/          (dated output)
```

Two integration tiers: summary files (`integrations/labs/`, `integrations/wearable_daily/`, and the rest) are what skills read by default; `integrations/raw/` holds full-resolution exports and is not read by standard skills.

`LABS_HISTORY.md` is the single longitudinal biomarker table. Skills query it instead of reading every lab panel file, which keeps context small. Files cross-reference each other with relative paths in the `Linked files:` section of log entries.

## Skill wrappers

Each skill has a thin wrapper in `.agents/skills/<name>/SKILL.md` (the cross-tool Agent Skills location) and in `.claude/skills/<name>/SKILL.md` (Claude Code). Wrapper names are lowercase with hyphens and match their folder: `health-memo` points to `skills/HEALTH_MEMO.md`. A wrapper holds only a description and a pointer to the canonical file in `skills/`, so the methodology lives in one place.

## Privacy

- Never commit real personal health data. `.gitignore` protects dated logs, integration data, raw exports, reports, and the inbox, but the ten state files are tracked templates and are not protected once filled in. Untrack them (`git rm --cached <file>`) and uncomment their lines in `.gitignore` before the first commit, and check `git status` before every push.
- Never push real health data to a public repository or to any fork of one: every fork of a public repository is public. Before a push, check where it goes. If it is public, stop and tell the user.
- Do not send graph content to any external service, search engine, or connector unless the user asked for that specific action. Never put personal data in a search query or URL.
- Agent memory features can copy health details outside this folder. This repository turns off Claude Code's auto memory in `.claude/settings.json`. If your tool keeps its own memory, do not store health details there unless the user asks.

## Contributing

New skills follow the frontmatter format in `SCHEMA.md` and must include `reads:`, `output_format:`, an honest `## Important notes` section, and the safety stop block (copied verbatim from `skills/SAFETY.md`) at the top of the body. Skills must work with any current frontier model. Clinical content names the guideline or issuing body and tells the AI to apply its current version, rather than freezing numbers that will go stale. Every new skill gets matching wrappers in `.agents/skills/` and `.claude/skills/`. See `CONTRIBUTING.md`.
