# Changelog

All notable changes to the Personal Health Graph template. The `schema_version` in file frontmatter tracks the data schema; releases here track the template as a whole.

## [0.5.2] - 2026-12-04

Privacy fixes. No migration.

- The README, AGENTS.md, CONTRIBUTING.md, and `.gitignore` say plainly that every fork of a public repository is public, so a fork is never the place for your data. The README's Security considerations section gives the safe options: a local copy from the ZIP, or a new private repository made with **Use this template**.
- AGENTS.md tells agents never to push real health data to a public repository or a fork of one, and to check where a push goes first.
- README: in the United States, HIPAA generally does not cover the copy of your records you share with a consumer AI app.
- UPGRADE.md no longer describes a fork as a way to keep a graph private.

**Check after upgrading.** UPGRADE lists this in its report and changes nothing: if your graph lives in a GitHub fork, move it (see Security considerations in the README).

## [0.5.1] - 2026-12-04

Small fixes after 0.5.0. No migration.

- LABS_HISTORY.md: the annotation examples are replaced with generic, invented ones.
- sample/ANSWER_KEY.md credits only skills that read every file a finding needs.
- INTAKE and FACT_AUDIT list every file they read and write, and six integration templates gain `created` and `updated` fields.
- The 0.5.0 notes state the PHQ-9 item 9 trigger as the skills apply it.

## [0.5.0] - 2026-12-04

The trust release. Every skill now knows what to do when someone may be in danger, the clinical guidance names its sources and is brought current with the 2025 and 2026 guidelines, the graph works with more AI tools, and the accuracy rules that used to live in reviewers' heads are written into the skills. Fully additive: no data migration. To bring an existing graph up to date, download this release into its own folder and run its `skills/UPGRADE.md`.

### Safety
- **skills/SAFETY.md**: one protocol every skill hands off to when anything suggests thoughts of suicide, self-harm, or harming someone else, a medical emergency happening now, or a dangerous reading or critical lab result. It stops the task, responds with care, says plainly that an AI cannot judge how safe someone is, gives emergency and crisis contacts (911, 112, 999, 000, 988 in the US and Canada, Samaritans, Lifeline Australia, and findahelpline.com for everywhere else), points to the user's own crisis plan in PROFILE.md, and lists what an AI must never do. It records nothing about a crisis unless the person asks.
- **A red flag no clinician has heard about** is its own tier in SAFETY.md: a past or non-emergency red-flag symptom, such as chest tightness that went away or unexplained weight loss, goes at the top of the report with a recommendation to tell a clinician promptly.
- Every skill opens with the same safety stop block, and `AGENTS.md` carries it for any agent that reads the folder.
- Five rules hold for every task: never tell the user to start, stop, or change a prescription dose (it becomes a question for the prescriber); never present output as a diagnosis; never lower the urgency of a finding because the user minimizes it; never turn a red-flag symptom into a self-experiment or a pattern to watch; never average, chart, or trend PHQ-9 item 9.
- **Red flags first.** INTAKE, BASELINE_REPORT, DOCTOR_PREP, SPECIALIST_TRANSLATOR, SYMPTOM_ANALYSIS, PATTERN_DETECTION, and HEALTH_MEMO screen for red-flag symptoms before any analysis and put them at the top, and MASTER_ANALYSIS opens its report with any red flag in the files it reads; MAINTENANCE lists safety items first, outside its three-item limit. When DASHBOARD hands over its file, it names first any logged red-flag symptom the files do not show a clinician has heard about. EXPERIMENT runs a safety check before designing anything: medication interactions (prescription and over the counter), conditions recorded in PROFILE.md such as kidney or liver disease, pregnancy and breastfeeding, nutrient totals against the upper intake level, and red-flag targets, which are never experiment targets.
- PHQ-9 item 9 is a safety flag, not a score: a positive answer on a recent assessment, or on any assessment with no record that a clinician followed up, starts the safety protocol whatever the total. It is recorded exactly as answered, with clinician follow-up status, in INTAKE, PROFILE, the assessments guide and template, and specialist briefs; the dashboard never charts it.
- Emergency guidance follows the issuing bodies: the American Heart Association's recheck rule for readings above 180/120, stroke and heart attack warning signs, sepsis signs, and critical lab flags that no clinician has followed up.
- MEDICATIONS.md gains a "Taken Without a Prescription" section for injectables, research peptides, and other products used without a prescriber, with supplier and third-party testing fields. The AI records and flags; it never advises on sourcing, dosing, mixing, or injecting, and it queues interaction questions for a clinician.
- EXPERIMENT's safety boundary extends to injectables, hormones, research peptides, unapproved drugs, and "not for human use" products.
- PROFILE.md adds a Crisis plan (who to contact, the local emergency number, a crisis line, the nearest emergency department). The symptom and journal templates say that no one monitors them and give emergency numbers and crisis lines.
- DISCLAIMER adds international emergency numbers and crisis lines.

### Clinical guidance brought current
- **Name the guideline, don't freeze the number.** New contribution rule: clinical content names the guideline or issuing body and tells the AI to apply its current version, with dated specifics only for orientation.
- **RISK_ASSESSMENT** uses the risk calculator and categories in the current guideline for the user's region: the AHA PREVENT equations in the US (adopted by the 2025 AHA/ACC high blood pressure guideline and the 2026 ACC/AHA dyslipidemia guideline in place of the Pooled Cohort Equations), SCORE2 and SCORE2-OP in Europe, QRISK3 (NICE) in England and Wales, and ASSIGN (SIGN) in Scotland, with risk categories taken from the guideline text. Framingham and Reynolds scores are retired. Inputs now include BMI and eGFR; race is no longer an input. Risk scores are computed only from published coefficients, never from memory.
- **Country first.** PROFILE.md records the user's country and QUICKSTART asks for it first, because risk calculators, screening programs, vaccine schedules, diagnosis codes, and lab units depend on it.
- Lp(a) is measured once in adulthood and interpreted in the unit the lab reported; mg/dL and nmol/L are never converted with a fixed factor. The skill notes that no Lp(a)-lowering drug is approved and that the first outcome trial (2026) was neutral.
- hs-CRP counts only when elevated more than once without an acute cause; a CAC of 0 defers therapy only without the guideline's higher-risk conditions and only for the guideline's repeat interval; blood pressure is classified from a home series on a validated upper-arm device, never a single reading or a smartwatch.
- Diabetes is never labeled from one HbA1c result. Factor V Leiden and prothrombin variants are given as absolute and relative risk. DOCTOR_PREP no longer suggests cognitive screening from APOE, skin screening the national body does not support, or iron monitoring for HFE genotypes that do not call for it.
- Diagnosis codes are drafts for clinician confirmation, only for diagnoses a clinician made (symptom codes for symptoms), in the user's national classification: ICD-10-CM in the US, the national ICD-10 modification or ICD-11 elsewhere. The NPI Registry is described as a US directory that confirms a listed name, address, and self-reported specialty, not licensure or credentials.
- Supplement guidance no longer cites a prescription drug trial (REDUCE-IT) as evidence for over-the-counter fish oil, and names the atrial fibrillation risk seen with omega-3 at higher doses.
- DOCTOR_PREP checks screening against the national screening body where the user lives and vaccines against the current national schedule, with a note on the 2025 and 2026 changes to US vaccine recommendations. PROFILE's vaccination table no longer embeds ages or intervals and adds RSV.
- The CGM guide no longer calls 70-140 mg/dL a target for people without diabetes; the wearable guide makes HRV and sleep-stage claims conditional on vendor documentation; the imaging guide adds the American College of Radiology's position on whole-body MRI screening and how to handle incidental findings; the labs guide covers critical flags and multi-cancer early detection tests.
- The integration guides follow their issuing bodies: assessment cutoffs (PCL-5, AUDIT, MoCA, MMSE) say what they depend on; device ECG and SpO2 readings are screening information; lab timing in the cycle guide is read against ovulation (ASRM); bone density is recorded by site with T- and Z-scores from a dedicated DXA (ISCD); CGM time-in-range bands carry units and cite the 2026 JAMA Internal Medicine review that found no evidence CGM improves health in people without diabetes; microbiome results are context only; alcohol is recorded in grams or standard drinks.

### Genetic results: consent and confirmation
- **Ask first.** APOE and high-penetrance disease genes (such as BRCA1 and BRCA2, or genes on the current ACMG secondary findings list) are determined or reported only if the user chooses. A declined result is recorded in GENETICS.md as "not reviewed at the user's request" and left out of every report. An accepted one is presented as a risk association, not a prediction, with a question for a clinician or genetic counselor.
- **Rare calls stay UNCONFIRMED.** Rare variant calls from consumer arrays, and consumer calls in ACMG secondary findings genes, get no risk interpretation and a question about confirmatory clinical testing, because arrays genotype very rare variants poorly (Weedon et al., BMJ 2021; Tandy-Connor et al., Genet Med 2018). The common HFE variants, which arrays genotype reliably, are the exception and follow the HFE rule.
- **Pharmacogenomic calls from consumer data are provisional.** Drug-gene pairs become questions for the prescriber that cite the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations. CYP2D6 metabolizer status is never assigned from array or VCF data, because arrays miss deletions, duplications, and hybrid alleles.
- **Candidate genes are research associations.** MTHFR, COMT, VDR, IL6, and similar single-SNP links never become pathway models or the basis for a supplement, a dose, or a risk category, and the measured biomarker outranks the genotype.
- HFE C282Y and H63D are read together (H63D alone is not a hemochromatosis genotype), and MASTER_ANALYSIS's known pitfalls are corrected, including rs2287019, which maps to QPCTL, not CRY1.

### Labs, supplements, and evidence
- LABS_HISTORY.md ships with blank reference ranges, filled only from the user's own report and never from another lab or population. Flags are H, L, and C (critical, as the lab marks it), and the panel template uses the same scheme. Targets are kept apart from ranges and labeled guideline or non-guideline. eGFR is recorded in mL/min/1.73 m² with its equation, and Lp(a) is never converted between units.
- MASTER_ANALYSIS and BASELINE_REPORT call a change between draws a trend only when the methods are comparable and the change exceeds the reference change value. BASELINE_REPORT reads bone density only from a dedicated DXA.
- SUPPLEMENTS.md gains a Nutrient Totals table: each nutrient's total across all products, computed with code against the national tolerable upper intake level, with elemental or compound weight stated.
- SUPPLEMENT_REVIEW and MASTER_ANALYSIS mark clinician-directed supplements KEEP PENDING CLINICIAN, treat over-the-counter medicines as medications, check interactions and upper intake levels, and present additions as options to discuss with a clinician, without brand names. SUPPLEMENT_REVIEW also flags lab interference from biotin and creatine.
- The letter-graded evidence scales (A to D in SUPPLEMENT_REVIEW and MASTER_ANALYSIS; A to E in RESEARCH_ENRICHMENT, where E marks a contradicted claim) are labeled as the project's own, not GRADE, and are lowered for bias, inconsistency, indirectness, imprecision, or publication bias. RESEARCH_ENRICHMENT records which citations were checked and whether any was retracted.

### Workflows, connectors, and templates
- MEETING_TO_PROTOCOL asks whether the user had permission to record, treats every transcribed medication name and dose as unverified until the user checks it, adds only clinician-established diagnoses to PROFILE.md, keeps spoken lab values out of LABS_HISTORY.md, and works from a pasted transcript, notes, or an after-visit summary when no transcript connector is connected.
- PHYSICIAN_REPORT keeps shared pages private by default, takes the medication list from MEDICATIONS.md, and carries the genetics rules above.
- CONNECTORS.md routes lab results found in email through INTAKE, adds recording consent to the meeting-transcript entry, and keeps shared pages private by default.
- The dashboard's symptom panel is titled "Logged symptom entries" and shows every logged symptom type or names the ones left out; a red-flag entry is never dropped.
- PROFILE.md adds current hormone therapy beside sex assigned at birth and a field for being pregnant, trying to conceive, or breastfeeding. DOCTOR_QS.md's visit log separates diagnoses the clinician made from possibilities still under evaluation.
- TIMELINE.md adds `assessment` and `genetic_result` event types. An assessment row names the questionnaire, never its answers, and PHQ-9 item 9 never appears on the timeline; a genetic result row records when results arrived, not genotypes. The template's example chain no longer mirrors a planted sample finding.

### Sample patient
- eGFR is recomputed with the race-free CKD-EPI 2021 equation, every panel-backed lab value is verified against its panel file, and the labs and genetics gain Verification Logs. Genetics carry verbatim raw-file lines, provisional CYP2C19 and SLCO1B1 calls, and an APOE consent note; experiments follow the template, with ids, kill criteria, and a computed baseline.
- ANSWER_KEY.md adds computed numbers, a missing statin response finding, the unreported chest tightness as a must-surface finding, a date convention, and legitimate observations that were not planted.
- The sample's state files gain the 0.4.0 fields: PROFILE.md (country, hormone therapy, pregnancy, crisis plan), MEDICATIONS.md (Source, Monitoring, Taken Without a Prescription), and an empty Nutrient Totals table in SUPPLEMENTS.md, left for analysis to compute. Log and integration files keep schema 0.3.0, as UPGRADE would leave them.
- TIMELINE.md is rebuilt with the new event types. As a benchmark file it leaves out the Notable Sequences annotations, so analysis skills are scored on deriving them.
- sample/dashboard.html is regenerated to match, and its regimen adds as-needed ibuprofen.

### Accuracy
- **Compute, don't estimate.** Any number that takes more than reading a single value is computed with code, and the report says which numbers were computed. Without code, the AI shows its arithmetic.
- **Never guess a value.** INTAKE records anything unreadable as `UNREADABLE` with the reason and lists it for the user; lab values are copied exactly as printed.
- **Data first, theories second.** SYMPTOM_ANALYSIS and PATTERN_DETECTION list what the data alone supports before weighing the user's theory, and report both.
- **Blind audits.** FACT_AUDIT works best in a fresh session given the claims and sources but not the narrative. It adds a support check (does the cited source actually say this?), an OVERSTATED verdict, and an optional independent second audit, with the reminder that agreement is not verification.
- FACT_AUDIT's genetics procedure is file-type aware: array versus VCF, genome build, VCF REF/ALT semantics with no strand flip, FILTER and quality fields, palindromic SNPs, star alleles checked against PharmVar, CYP2D6 copy number left to clinical testing, and what an absent position does and does not mean.
- INTAKE never reads raw genotype files into context in full; it searches by exact rsID or by position and build, and parses large files with code.
- EXPERIMENT designs proper N-of-1 trials: repeated randomized blocks (order generated with code), washouts, blinding where possible, comparison of blocks rather than days, and complete design reporting following the CENT 2015 guideline.
- README Known Failure Modes adds arithmetic done in prose, anchoring on the user's theory, reading what isn't there, and agreement mistaken for verification.
- **Verification hardening** (carried from the unreleased notes): FACT_AUDIT gains foundation mode, which audits the graph itself (every GENETICS row re-derived from the verbatim raw-file line, every lab row checked against its source document, regimen entries against their sources), proposing corrections rather than applying them silently. GENETICS.md records the verbatim raw-file line for every genotype and gains a structured Verification Log; LABS_HISTORY.md gains a verification convention and its own log; QUICKSTART and the genetics guide inherit the protocol; MAINTENANCE tracks foundation-audit recency and the annual genetics re-verification.

### Works with more AI tools
- **AGENTS.md**: the project's rules in the open format many AI agent tools read automatically. CLAUDE.md imports it and keeps only Claude Code specifics, so every tool follows the same rules.
- **.agents/skills/**: wrappers for all 20 skills in the cross-tool Agent Skills format, alongside `.claude/skills/`.
- Skill names follow the Agent Skills naming rules (lowercase with hyphens): `/health-memo`, `/supplement-review`, `/physician-report`, and the rest. Wrappers point to the canonical skill "at the root of this repository," so tools that resolve paths from the skill folder still find it.
- README "How to use this with an AI" rewritten for desktop apps that work in a folder, Claude Code, other agent tools, chat apps without folder access, fully offline use, and filesystem MCP servers. The reference to a dedicated PHG MCP server, which does not exist, is gone.

### New
- **skills/UPGRADE.md**: move an existing graph to a newer release without touching its data. It backs up first (verified with checksums), replaces template-owned files, removes only the files a release lists as renamed or retired, adds only the state-file sections and fields a release lists as new, applies documented migrations only with approval, and verifies that every user-owned file is unchanged.
- SCHEMA.md **File Ownership**: which files the template owns, which are merged, and which belong to the user.
- INTAKE reads **health record exports** (FHIR JSON, C-CDA/CCD XML, and the clinical records folder in an Apple Health export), keeping the standard codes (LOINC, RxNorm, SNOMED CT, CVX), and **quick notes** (typed notes or voice-memo transcripts), routed to the symptom log, journal, or doctor questions, with medication and supplement changes applied only after the user confirms.
- MEDICATIONS.md adds a titration log for medicines adjusted over time (GLP-1 medications, hormones, thyroid medication, some antidepressants), plus Source and Monitoring fields.
- MAINTENANCE tracks non-prescription products and overdue monitoring labs, flags `UNREADABLE` values, and checks the template release.
- CONNECTORS.md "Choosing connectors safely": prefer official connectors, check the publisher (look-alike copies of health connectors exist), grant the least access, and know where data goes.
- README "If you're building a health company": MIT commercial use, where differentiation lives (novel data collection, interpretation, and interventions), the export-path trust norm, and the upstream-contribution norm.

### Privacy
- `.claude/settings.json` turns off Claude Code's auto memory for the folder, so health details from a session are not copied into memory files outside it. `AGENTS.md` asks every other agent not to store health details in its own memory unless the user asks.
- `.gitignore` covers `.claude/settings.local.json` and `CLAUDE.local.md`, so personal overrides and instructions stay on your machine.
- Scheduled maintenance runs only on your own machine. Cloud schedules and cloud sessions work from a fresh clone and cannot see a private graph; the docs say never to push a graph to make one work.
- README Security explains what a cloud AI receives, how AI memory can copy health details elsewhere, and that all ten state files are tracked templates.

### Deprecations
- The underscore slash commands in `.claude/commands/` (`/health_memo` and the rest) remain as aliases for this release and will be removed in v0.6.0. Use the hyphenated names.

### Migration
None required: schema 0.4.0 is fully additive. Download this release into its own folder and run its `skills/UPGRADE.md` against your graph. UPGRADE removes the 13 old underscore wrapper folders in `.claude/skills/`, which now use hyphens.

**Check after upgrading.** UPGRADE lists these in its report and changes none of them:
- LABS_HISTORY.md rows that have a Reference Range but no ✓. Templates through release 0.4.0 shipped pre-filled ranges and targets in that column; check them against your own lab reports, for example with FACT_AUDIT foundation mode.
- eGFR rows whose unit is not mL/min/1.73 m².
- An APOE result in GENETICS.md with no recorded choice about receiving it. Skills now ask before reporting it.
- An empty Country in PROFILE.md.
- Vaccine due dates, which should follow the current national schedule rather than the intervals older templates listed.

## [0.4.0] - 2026-08-14

The visual release: the graph gets a face, without becoming an app.

### Added
- **skills/DASHBOARD.md + templates/dashboard_shell.html** — render the graph into a single self-contained HTML dashboard: current status with trends, the timeline, moving lab trends with reference bands, the active regimen, experiments, symptom frequency, and data freshness. The shell is fixed and versioned (all layout and rendering code); the skill only serializes data into it, so every dashboard from every model looks the same. Zero network requests, opens from disk, verified at phone and desktop widths. Read-only by hard rule: the dashboard renders, it never edits, and it is regenerated rather than maintained.
- **sample/dashboard.html** — the demo patient's rendered page, shipped with the repo so anyone can see the output before running anything.
- **PHILOSOPHY.md** — why the project exists, the beliefs behind it, and the list of things it will never do.
- **README "What living with it looks like"** — the day-to-day rhythm of an established graph.

### Notes
- The dashboard is a document, not an app: no navigation chrome, no inputs, light-only in this version (every surface carries functional color coding, which a mechanical dark remap would break; a designed dark variant is future work).
- The dashboard artifact contains a person's full health picture in one shareable file. It saves to reports/, which is gitignored, and the README's sharing guidance applies to it fully.

## [0.3.0] - 2026-08-14

The epistemics release: try before you commit, test what you find, audit what you conclude. Fully additive — no migration required.

### Added
- **sample/** — a fully populated fictional patient (Sam Rivera: 14 months of labs, wearables, genetics, symptoms, and journal entries) with seven findings deliberately planted in the data and an ANSWER_KEY.md eval rubric. Point any AI at `sample/` and run BASELINE_REPORT to see the system work in five minutes, with zero personal data committed. The answer key doubles as a quality benchmark for whichever model you use.
- **EXPERIMENTS.md + skills/EXPERIMENT.md** — pre-registered N-of-1 self-experiments: baseline and intervention windows, one variable, a pre-committed success criterion, and an evaluation that cannot move its own goalposts. The bridge from "suggested test" at the end of every analysis to an actual answer. Includes a hard safety boundary: no experiments on prescription medications.
- **skills/FACT_AUDIT.md** — adversarial re-verification of a prior report's load-bearing claims against primary sources, using a checklist of the known error classes (strand orientation, units, date attribution, reference ranges), with propagation analysis for anything discrepant and an optional cross-model check.
- **skills/SPECIALIST_TRANSLATOR.md** — specialty-native handoff briefs (immunology, cardiology, OB-GYN, psychiatry, endocrinology, GI, sleep, dermatology, new-PCP) with pertinent negatives, complete medication lists, timeline of the presenting problem, and draft ICD-10 codes via connector.
- **TIMELINE.md + skills/TIMELINE.md** — the derived chronological spine: every dated event from every file on one timeline with lag annotations and conflict detection. Rebuilt by the skill, refreshed by MAINTENANCE, read as an index by the analysis skills.
- **README sections** — running graphs for more than one person (a folder per person, caregiver guidance) and sharing parts of your graph (reports as the unit of sharing, redaction guidance).

### Changed
- PATTERN_DETECTION, SYMPTOM_ANALYSIS, and HEALTH_MEMO read TIMELINE.md as their chronological index and EXPERIMENTS.md so settled hypotheses are not re-reported.
- MAINTENANCE flags overdue experiment evaluations, surfaces untested hypotheses from recent reports, and rebuilds a stale timeline as a safe auto-update.
- Four new native Claude Code skill wrappers (`/experiment`, `/fact_audit`, `/specialist_translator`, `/timeline`).

## [0.2.0] - 2026-08-14

Schema release: one new state file, three new integration types. Fully additive — files created under schema 0.1.0 remain valid.

### Migration (one step)
Move your Active Medications list from PROFILE.md into the new MEDICATIONS.md (PROFILE.md keeps a one-line pointer). INTAKE and QUICKSTART now write medications there automatically. That is the entire migration.

### Added
- **MEDICATIONS.md** — dedicated state file for active, PRN, and discontinued medications with doses, prescribers, indications, start/stop dates, pharmacogenomic notes, and an interactions section. Mirrors the SUPPLEMENTS.md structure. Medication start/stop history is what lets pattern analysis correlate medication changes with symptom and biomarker changes — previously impossible with the flat list in PROFILE.
- **integrations/vitals/** — home measurements: blood pressure (the input every cardiovascular risk calculator needs and almost nobody has as a trend), weight and body composition, ECG events, spot checks. RISK_ASSESSMENT now prefers the BP trend over a single reading.
- **integrations/cgm/** — continuous glucose summaries: daily mean, time-in-range, variability, and annotated excursions with meal context. Covers Dexcom, Libre/Lingo, and Levels.
- **integrations/nutrition/** — macro tracking exports and dietary phase records, deliberately lightweight. Enables food-symptom correlation in SYMPTOM_ANALYSIS and meal-glucose pairing with CGM.
- **PROFILE.md Hearing Health section** — audiologist, testing, devices, noise exposure; completes the dental/vision/hearing trio.

### Changed
- Ten skills updated to read the new files where relevant; MEETING_TO_PROTOCOL now writes medication changes to MEDICATIONS.md; MAINTENANCE cross-references medications from the new file and adds staleness thresholds for the new integrations; BASELINE_REPORT census covers all sources with a dynamic denominator that excludes non-applicable ones.
- INTAKE gains three categories (vitals_export, cgm_export, nutrition_log) with archive routing; .gitignore covers the three new directories.

## [0.1.1] - 2026-08-14

Template release. Schema version remains 0.1.0 — no breaking changes to data files.

### Privacy and security
- `.gitignore` now ignores everything under `integrations/raw/` regardless of file format. The previous rules were extension-based and missed XML (the Apple Health export format), images, DICOM, and fitness-file formats.
- Removed instructions in HEALTH_MEMO, BASELINE_REPORT, and RISK_ASSESSMENT that saved reports to the repo root. All reports save to `reports/`, which `.gitignore` protects.
- README and CLAUDE.md now state plainly that the seven state files are tracked templates and are not gitignore-protected once filled in, with untracking instructions for fork users.
- LICENSE restored to standard MIT text so GitHub license detection works. The medical disclaimer terms live in DISCLAIMER.md, unchanged.

### Methodology
- Added data-density (attention) bias documentation to SCHEMA.md's Methodological Note, PATTERN_DETECTION, SYMPTOM_ANALYSIS, and HEALTH_MEMO: logged data reflects attention, not incidence, and analysis must account for it. (Prompted by community feedback in issue #3.)
- Added a Known Failure Modes section to the README covering plausible-but-wrong narratives — coherent analysis built on a single misread fact — with the mitigations the system carries and their limits.
- Wired `integrations/assessments/` and `integrations/cycle/` into the reads of HEALTH_MEMO, PATTERN_DETECTION, SYMPTOM_ANALYSIS, and BASELINE_REPORT, matching what those directories' READMEs already promised.

### Claude Code native skills
- Added `.claude/skills/<name>/SKILL.md` wrappers for all 14 skills. These register native slash commands, allow Claude Code to auto-invoke the right skill, and load automatically in Claude cloud sessions that clone the repo.
- The older `.claude/commands/` wrappers are kept this release for backward compatibility and will be removed in a future release; skills take precedence on name conflicts.
- Workflow wrappers now state only the truly required connectors; optional connectors are labeled as enhancements.

### Consistency and documentation
- MANIFEST file count and index corrected; SCHEMA directory tree completed (assessments, cycle, INTAKE, template files); raw archive README now documents all fourteen INTAKE routing destinations.
- INTAKE Phase 2 renumbered continuously after earlier insertions; QUICKSTART, MASTER_ANALYSIS, and MEETING_TO_PROTOCOL now declare what they write; BASELINE_REPORT census covers all thirteen data sources.
- MAINTENANCE staleness thresholds added for healthkit, microbiome, imaging, assessments, and cycle; integration template frontmatter normalized (tier, source, tags).
- Evergreen phrasing replaces dated references: model names, database sizes, example dates, and platform menu paths.
- Naming convention clarified: per-event integrations use `[provider]_[YYYY-MM-DD].md`, monthly rollups use `YYYY-MM.md`.
- README refreshed: new hero, a plain-language onboarding path for first-time users, connected-records FAQ, cross-tool compatibility note (community-verified with GPT via Cursor), and an honest token-cost note.

## [0.1.0] - 2026-04-09

- Initial public release: 7 state files, monthly symptom and journal logs, 8 integration types plus raw archive, 11 analysis skills, 3 workflow skills, Claude CLI slash commands (community contribution), full documentation suite.
