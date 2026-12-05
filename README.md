# Personal Health Graph (PHG)

**Your complete health history, structured in one folder you own. Readable by any AI, locked into none.**

> **Important:** Personal Health Graph is an organizational tool, not a medical product. It does not provide medical advice, diagnosis, or treatment. Always consult a qualified healthcare professional before making health decisions. See [DISCLAIMER.md](DISCLAIMER.md) for full terms.

Your health data is scattered across a dozen systems that don't talk to each other. Your wearable has your sleep. Your lab provider has your bloodwork. Your genetics platform has your SNPs. Your supplement stack lives in a note on your phone. Your symptom history lives in your memory.

None of these systems capture the thing that actually matters: how you feel, what you noticed, what changed, and why you think it happened. The qualitative layer — the context that makes all the quantitative data interpretable — lives nowhere today.

Personal Health Graph is a set of structured markdown files that consolidate your complete health picture into one place, readable by any AI. Point Claude, ChatGPT, Gemini, or any LLM at this folder, and it can reason across your full history instead of starting from zero every conversation. Think of it as a headless health brain: no app, no server, no subscription. Structured files plus whatever frontier AI you point at them.

---

## What's in the box

```
personal_health_graph/
├── README.md               ← You are here
├── SCHEMA.md               ← Full schema reference for humans and LLMs
├── MANIFEST.md             ← File index and version tracking
├── DISCLAIMER.md           ← Legal disclaimers and disclosures
├── LICENSE                 ← MIT License
├── CONTRIBUTING.md         ← Guidelines for community contributions
├── PHILOSOPHY.md           ← Why this exists and what it will never do
├── CHANGELOG.md            ← Release history
├── AGENTS.md               ← Instructions any AI agent reads automatically
├── CLAUDE.md               ← Claude Code specifics (imports AGENTS.md)
├── .agents/skills/         ← Native skills for AI tools that read the Agent Skills folder
├── .claude/skills/         ← Native Claude Code slash commands (thin wrappers)
├── .gitignore              ← Protects personal data from accidental commits
│
├── PROFILE.md              ← Demographics, conditions, providers
├── MEDICATIONS.md          ← Prescriptions: active, discontinued, interactions
├── SUPPLEMENTS.md          ← Active stack: doses, timing, brands, rationale
├── PROTOCOLS.md            ← Routines, exercise, nutrition, sleep
├── DOCTOR_QS.md            ← Queued questions for providers, visit log
├── EXPENSES.md             ← Cost tracking across all health interventions
├── LABS_HISTORY.md         ← Longitudinal lab results across all providers
├── GENETICS.md             ← Genetic variants, interpretations, linked actions
├── EXPERIMENTS.md          ← Pre-registered N-of-1 self-experiments
├── TIMELINE.md             ← Derived chronological spine of all dated events
│
├── sample/                 ← Fictional demo patient — try the system in 5 minutes
├── templates/              ← Dashboard shell (self-contained HTML rendering)
│
├── symptoms/               ← Monthly symptom logs (append-only)
├── journal/                ← Notes, patterns, hypotheses, voice memos, mood
│
├── integrations/           ← Data from connected services
│   ├── labs/               ← Lab panel summaries (Function Health, Quest, etc.)
│   ├── genetics/           ← Genetic platform exports and summaries
│   ├── wearable_daily/     ← Daily wearable summaries (WHOOP, Oura, Garmin, etc.)
│   ├── healthkit/          ← Apple HealthKit daily aggregates
│   ├── microbiome/         ← Gut microbiome test results
│   ├── imaging/            ← MRI, DEXA, CT, ultrasound reports
│   ├── assessments/        ← Standardized health assessments (PHQ-9, GAD-7, PSQI, etc.)
│   ├── cycle/              ← Menstrual and fertility tracking
│   ├── vitals/             ← Home BP, weight, ECG events, spot checks
│   ├── cgm/                ← Continuous glucose monitoring summaries
│   ├── nutrition/          ← Macro tracking and dietary phases
│   └── raw/                ← Full-resolution raw exports (JSON/CSV/PDF)
│
├── CONNECTORS.md           ← External tool integrations (MCPs, APIs)
│
├── inbox/                  ← Drop your files here (PDFs, CSVs, images, exports)
│   └── README.md           ← What to gather and how intake works
│
├── reports/                ← Generated analysis output (memos, reviews, dashboards)
│   └── README.md           ← Naming conventions, formats, sharing guide
│
└── skills/                 ← Analysis methodologies any LLM can run
    ├── SYMPTOM_ANALYSIS.md
    ├── SUPPLEMENT_REVIEW.md
    ├── DOCTOR_PREP.md
    ├── PATTERN_DETECTION.md
    ├── MASTER_ANALYSIS.md
    ├── HEALTH_MEMO.md      ← Amazon-style narrative health briefing
    ├── BASELINE_REPORT.md  ← First-run assessment with gap analysis
    ├── RISK_ASSESSMENT.md  ← Risk factor review using the guideline-endorsed risk calculator for the user's region, pharmacogenomics, and genetic modifiers
    ├── INTAKE.md           ← Bulk file processor (inbox/ → structured data)
    ├── QUICKSTART.md       ← Guided onboarding wizard
    ├── MAINTENANCE.md      ← Scheduled review and auto-update
    ├── EXPERIMENT.md       ← Design and evaluate N-of-1 self-experiments
    ├── FACT_AUDIT.md       ← Re-verify a report's claims, or the graph itself, against primary sources
    ├── SPECIALIST_TRANSLATOR.md ← Specialty-native handoff briefs with draft diagnosis codes for clinician confirmation
    ├── TIMELINE.md         ← Rebuild the chronological event spine
    ├── DASHBOARD.md        ← Render the graph as a self-contained HTML page
    ├── UPGRADE.md          ← Move your graph to a new release without touching your data
    ├── SAFETY.md           ← What every skill does if someone may be in danger
    └── workflows/          ← Multi-step automations with external tools
        ├── MEETING_TO_PROTOCOL.md
        ├── PHYSICIAN_REPORT.md
        └── RESEARCH_ENRICHMENT.md
```

---

## Quickstart

### Never used a tool like this? Start here.

1. **Get the folder.** Click the green **Code** button on this page, choose **Download ZIP**, and unzip it somewhere you'll find it (your Documents folder is fine). That folder is your health graph. It lives on your computer and nothing leaves it on its own; when you use a cloud AI with it, the files that AI reads are sent to its provider (see [Security considerations](#security-considerations)).
2. **Pick your AI.** Claude, ChatGPT, Gemini, or another capable AI all work. The easiest setup is a desktop app that can connect to the folder and read and write the files for you, such as Cowork in the Claude desktop app, a local project in the ChatGPT desktop app, or a connected folder in the Gemini app for Mac. A regular chat with uploaded files works too. See [How to use this with an AI](#how-to-use-this-with-an-ai).
3. **Let the AI drive.** Point your AI at the folder and say: *"Read skills/QUICKSTART.md and help me set up my Personal Health Graph."* It will walk you through everything from there, one question at a time.
4. **See your first result.** Once some data is in, say: *"Run skills/BASELINE_REPORT.md."* That first report — where you stand, what's missing, what to do next — is the moment the system starts paying for itself.

**Want to see it work before adding any of your own data?** Point your AI at the `sample/` folder — a fully populated fictional patient — and say: *"Run skills/BASELINE_REPORT.md against the sample/ directory. Treat sample/ as read-only and show me the report here."* A demo run treats sample/ as read-only. Skills write nothing to its state files or to your own graph: questions they would queue go in the report, and the report is shown in chat or saved to a folder outside both. Five minutes, zero commitment, and `sample/ANSWER_KEY.md` tells you afterward what a strong analysis should have found (it doubles as a quality benchmark for whichever AI you're using).

The detailed version:

### Step 1: Gather your files

Before anything else, collect whatever health documents you already have — lab PDFs, genetic reports, wearable exports, medical records, supplement lists, screenshots. Don't organize them. Just drop everything into the `inbox/` folder.

### Step 2: Run Intake

Give `skills/INTAKE.md` to any LLM with access to your files. It will scan the inbox, identify every document, extract the data into the right places, and archive the originals. One skill run can populate most of your health graph automatically.

### Step 3: Fill the gaps

After Intake, give `skills/QUICKSTART.md` to the same LLM. It detects what's already populated and walks you through whatever's missing:

**Tier 1 (~15 min):** Your health profile and supplement stack — enough to run basic analysis immediately.
**Tier 2 (~30-60 min):** Lab results import — upload a PDF and the AI extracts everything. This is where it gets powerful.
**Tier 3 (~1-3 hours):** Genetics, wearable data, imaging, microbiome — full depth.

You get value at every tier. A user who completes only Tier 1 can immediately run SUPPLEMENT_REVIEW and DOCTOR_PREP. You don't need everything on day one.

### If you prefer to set up manually:

1. **Fill in `PROFILE.md`** — demographics, conditions, medications, allergies, providers, goals.
2. **Log your supplement stack in `SUPPLEMENTS.md`** — dose, timing, brand, reason. "General health" is fine as a starting reason.
3. **Import lab work** — upload PDFs to `integrations/labs/` and create markdown summaries, or populate `LABS_HISTORY.md` directly for a longitudinal view.
4. **Add genetic data (optional)** — follow instructions in `GENETICS.md` to structure your variants. Dramatically improves supplement and risk analysis.
5. **Start logging** — create entries in `symptoms/` and `journal/`. Even one entry per week compounds.
6. **Run a skill** — paste any skill file from `skills/` into your preferred AI. Start with SUPPLEMENT_REVIEW if you have labs and a stack.

### Keeping it current

Run `skills/MAINTENANCE.md` weekly or monthly. It audits file staleness, validates cross-references, flags upcoming retest dates, and identifies new data to import. If connectors are set up (see `CONNECTORS.md`), it can detect new lab results in your email, upcoming appointments, and unprocessed meeting transcripts automatically.

When a new release of the template comes out, download it into its own folder and run its `skills/UPGRADE.md` against your graph. It backs up your graph first, updates the methodology and templates, adds the new sections and fields the release lists, and never changes your entries without your approval.

---

## How to use this with an AI

### Desktop apps that can work in a folder (easiest)
Several AI desktop apps can connect to a folder on your computer and read, cross-reference, and write the files directly: Cowork in the Claude desktop app, a local project in the ChatGPT desktop app, or a connected folder in the Gemini app for Mac. Start with: *"Read AGENTS.md first."* That file gives the AI the project's rules: safety first, compute numbers with code, never guess a value, cite the source. Some modes read it on their own, but asking costs nothing. Then run any skill by name: *"Read skills/INTAKE.md and run it."*

Where the work happens differs by app. Cowork tasks on current Claude plans run on Anthropic's servers and copy in the files a task needs, and other apps may keep task context in the cloud even when they work on local files. If you want the work itself to run on your computer, use an agent tool that runs locally, such as Claude Code below. Every cloud AI still sends what it reads to its provider for processing.

### Claude Code
From this folder, launch Claude Code in your terminal and run any skill as a slash command.

```bash
claude
```

Claude Code reads `CLAUDE.md`, which imports `AGENTS.md`, so every session starts with the project's rules. Type `/` to see the full list of skills (`/intake`, `/quickstart`, `/health-memo`, `/supplement-review`, and the rest). The commands come from thin wrappers in `.claude/skills/` that point at the canonical skill files in `skills/`, so the methodology lives in one place and every AI tool runs the same version. Claude can also pick the right skill on its own when your request matches. The older underscore names (`/health_memo` and the rest) keep working until v0.6.0. Because the wrappers ship inside the repo, they also load in Claude cloud sessions that clone it. Those sessions see only what was pushed, so your private graph is never there; never push health data to make one work. Claude Code's auto memory is turned off for this folder so health details stay in it; `CLAUDE.md` explains how to turn it back on.

### Other agent tools
`.agents/skills/` holds the same wrappers in the cross-tool Agent Skills format. Many agent tools read `AGENTS.md` and `.agents/skills/` automatically when you open this folder itself as the workspace (not a folder above it), and register every PHG skill natively. Some read a differently named instructions file by default and can be pointed at `AGENTS.md` in their settings.

### Chat apps without folder access
Create a project in Claude, ChatGPT, Gemini, or whichever chat app you use, and add your key files: `PROFILE.md`, `MEDICATIONS.md`, `SUPPLEMENTS.md`, `LABS_HISTORY.md`, `GENETICS.md`, plus `AGENTS.md` and `skills/SAFETY.md` so the rules and the safety protocol come along. Attach or paste a skill file to run it. A chat without a code tool can't compute numbers the way the skills ask, so it should show its arithmetic; check any number that matters. If you also use an AI company's connected-records feature, PHG complements it: your canonical copy stays local and portable, and the same files remain readable by every other AI.

### Fully offline
An open-weight model running on your own computer, in a local AI app that can read files, keeps everything on your machine. Smaller local models produce weaker analysis, so check their output with extra care, especially numbers and genetics.

### Any MCP-compatible AI
A general-purpose filesystem MCP server, pointed at this folder and nothing wider, gives any MCP-compatible client access to your files. Read [Choosing connectors safely](CONNECTORS.md#choosing-connectors-safely) before you install one.

### General approach
The files are plain markdown. Any LLM that accepts text input can read them. The more files you provide, the richer the analysis. At minimum, provide PROFILE.md + the relevant data files for whatever question you're asking.

---

## Design principles

**Local-first.** Your files live on your device. The canonical copy is always local. No server required.

**Plain markdown.** Every file is human-readable and editable in any text editor. No proprietary formats.

**Portable.** The entire folder is self-contained. Copy it, move it, back it up, sync it however you want. Nothing references external paths.

**Zero lock-in.** This is a file format, not a product. Use it with any AI, any tool, any workflow. If something better comes along, your data is already in the most portable format possible.

**AI-agnostic.** We don't build the intelligence. We make every AI's intelligence more useful by giving it structured context.

The longer version, including what this project will never do, lives in [PHILOSOPHY.md](PHILOSOPHY.md).

---

## File types explained

### State files (modified in place)
`PROFILE.md`, `MEDICATIONS.md`, `SUPPLEMENTS.md`, `PROTOCOLS.md`, `DOCTOR_QS.md`, `EXPENSES.md`, `LABS_HISTORY.md`, `GENETICS.md`, `EXPERIMENTS.md`, `TIMELINE.md`

Two of these have special rules. `EXPERIMENTS.md` is append-only in spirit: experiment designs are never edited after the experiment starts, only their status and results fields. `TIMELINE.md` is derived: it is rebuilt from the other files by the TIMELINE skill, and corrections belong in the source files, never in the timeline itself.

These represent current truth. When your supplement stack changes, you update `SUPPLEMENTS.md`. When you get new lab results, you add rows to `LABS_HISTORY.md`. The file always reflects the latest state.

### Log files (append-only)
`symptoms/`, `journal/`

One file per month. New entries are appended chronologically. Existing entries are never modified (except to add resolution notes). This creates an audit trail of your health over time.

**symptoms/** is for discrete health events with severity scores — things you'd tell a doctor about. **journal/** is for everything else — observations, patterns, hypotheses, dietary notes, mood, voice-captured notes. If in doubt, put it in the journal. Each entry includes a `source` field (text, voice, image, integration) so you never lose provenance of how something was captured.

### Integration files (imported data)
`integrations/`

Data from external services, stored as markdown summaries. Each subdirectory has its own README explaining how to import and structure data from common sources. Raw exports go in `integrations/raw/` for archival.

### Skills (analysis methodologies)
`skills/`

Markdown instruction files that tell any LLM exactly how to analyze your data. Which files to read, what patterns to look for, what output format to produce. These are the analytical engine of Personal Health Graph.

### Workflow skills (multi-tool automations)
`skills/workflows/`

A layer above analysis skills. Workflow skills chain external connectors (meeting transcripts, research APIs, calendars, project trackers) with PHG analysis to automate end-to-end health workflows — from doctor visit transcript to updated files to scheduled follow-ups.

### Reports (generated output)
`reports/`

The finished product. Every time you run a skill, the output goes here — dated and named by type. Supplement reviews, risk assessments, health memos, doctor prep briefs, pattern detection scans. Reports can be markdown (for internal review and re-analysis), HTML (interactive dashboards with charts), Word/PDF (physician-ready formal documents), or presentations.

Reports compound over time. Run SUPPLEMENT_REVIEW quarterly and you can track how your stack evolved and whether biomarkers moved. Run RISK_ASSESSMENT annually and you can track your modifiable risk factors (blood pressure, lipids, glucose, smoking, weight); compare risk estimates only when they come from the same calculator and version, and remember that estimated risk rises with age, so a higher estimate is not by itself a worsening. Run HEALTH_MEMO before and after a protocol change and you have a before/after narrative. Several skills read prior reports to avoid redundant findings and track what changed.

### Connectors (external integrations)
`CONNECTORS.md`

Catalog of external tools and APIs that extend PHG: input sources (Granola, Gmail, HealthKit), research APIs (PubMed, Consensus, Clinical Trials, Scholar Gateway, ICD-10, NPI), and output destinations (Notion, Gamma, Linear, Calendar, Reminders). None are required — each one you connect adds new capabilities.

---

## What makes this work

The value isn't in the folder structure. It's in what happens when a capable LLM has access to all of this simultaneously:

- Your **lab trends** cross-referenced with your **genetic predispositions** reveal whether a biomarker is concerning for *you specifically* or just a population-level flag.
- Your **supplement stack** evaluated against your **labs and genetics** reveals whether each supplement has a real justification or is just noise.
- Your **symptom log** correlated with your **sleep data, calendar density, and supplement adherence** surfaces patterns you couldn't see yourself.
- Your **doctor prep** pulls from everything — symptoms, labs, journal entries, medications — and produces a structured brief that saves the first 10 minutes of every appointment.

None of this requires a special app. It requires structured data and a good LLM.

---

## What living with it looks like

The setup is the heavy part. After that, this is not a system you work on; it is a system that mostly runs in the background of your life, with a few minutes of attention at the moments where minutes have leverage.

**Most days: nothing.** Your wearable syncs, your life happens, the passive sources accumulate. The graph does not need you.

**When a lab result lands:** drop the PDF in `inbox/`, run INTAKE. Two minutes, and the longitudinal table has the new rows.

**Ten minutes on a Sunday:** run MAINTENANCE. It tells you what went stale, whether an experiment hit its evaluation date, and what is coming up. Most weeks the answer is "everything looks good."

**Before a doctor visit:** run DOCTOR_PREP, or a SPECIALIST_TRANSLATOR brief if it is a specialist. Walk in with the document that replaces the first ten minutes of "so what's been going on?"

**When something feels off:** log it in a sentence, then ask. The answer draws on everything: the sleep data, the medication start dates, the last time this happened.

**When you are curious whether something works:** design an experiment. The evaluation date arrives on its own schedule, with criteria you set before you started.

**Quarterly and annually:** a supplement review each quarter, a risk assessment and health memo each year. Each one reads the last one, so the record compounds.

**When you want to see it:** run DASHBOARD. One self-contained HTML page — your status, timeline, trends, regimen, and experiments — generated locally, opens from disk, makes zero network requests. Regenerate it whenever the data changes. (Curious what it looks like? Open `sample/dashboard.html` — the demo patient's rendered page ships with the repo.)

---

## Frequently asked questions

### "Why not FHIR?"

FHIR (Fast Healthcare Interoperability Resources) is designed for system-to-system data exchange between EHRs, insurance platforms, and health IT infrastructure. It solves interoperability between machines. PHG is designed for a different problem: human-and-AI readability on a local device. Nobody opens a FHIR bundle in a text editor. The two work together. If your patient portal or phone health app can export your record as FHIR or as a C-CDA continuity-of-care document, drop the export in `inbox/` and INTAKE maps it into your graph, keeping the standard codes (LOINC, RxNorm, SNOMED CT, CVX) so nothing is lost in translation. A writer that exports a graph back to FHIR would be a welcome community contribution.

### "The skills are just prompts, not code."

Correct. Skills are methodology files — structured natural language instructions that tell an LLM what to read, how to reason, and what to produce. This is intentional: no dependencies, no runtime, no build step, no API keys. A methodology file works with any model that can read text. The tradeoff is that output quality depends on model capability. Skills are optimized for current frontier models (the latest Claude, GPT, and Gemini releases) and may produce weaker results on smaller or older models.

### "How do you know the output is correct?"

You don't, and the system doesn't claim to. PHG generates structured hypotheses and summaries for clinical discussion, not autonomous clinical decisions. Two skills exist to check the work. FACT_AUDIT re-derives a report's load-bearing claims from the primary sources, and works best blind: run it in a fresh session that sees the claims and the sources but not the original reasoning. The RESEARCH_ENRICHMENT workflow checks findings against published literature (PubMed, Consensus, Clinical Trials). Every analysis skill notes that its output should be reviewed by a qualified professional. The goal is to make health conversations more productive, not to replace them.

### "N=1 data can't support causal claims."

Agreed. See the [Methodological Note](SCHEMA.md#methodological-note) in SCHEMA.md. PHG uses population-level frameworks (Bradford Hill, the GRADE approach to rating certainty of evidence, and guideline-endorsed cardiovascular risk calculators) as analytical scaffolding for individual data; its letter-graded evidence scales are its own, not GRADE ratings. Pattern detection identifies candidates for clinical conversation, not confirmed causal relationships. The system includes minimum data thresholds, multiple comparison awareness, and data-density bias checks to reduce false pattern identification. When you want a causal answer for yourself, EXPERIMENT designs a proper N-of-1 trial: repeated, randomized blocks with washouts, blinded where possible, with success criteria written down before you start.

### "Why not just use an AI company's health feature?"

Connected-records features are useful, and PHG doesn't ask you to give them up. The difference is where the canonical copy lives. When your records sync into one company's account, your health context sits inside that company's walls: readable only by that company's AI, governed by its terms, and generally outside HIPAA once connected (consumer AI apps are usually not covered entities). PHG keeps the canonical copy on your device, in plain markdown any AI can read. Use those features on top when they help. Before you rely on one, check whether you can export what it learns about you over time (its memory and insights), not only the records you put in. With PHG you never depend on any one company, and you take everything with you when you leave.

### "Does this only work with Claude?"

No. The files are plain markdown and the skills are plain-language methodology, so any capable LLM can run the system. Community users have run it end-to-end with GPT models in third-party editors. `AGENTS.md` gives every agent tool the same rules, and the tool-specific layers (`CLAUDE.md`, `.claude/skills/`, `.agents/skills/`) are thin convenience wrappers, not dependencies. One honest cost note: the analysis skills read a lot of context and are at their best on frontier models, so heavy use consumes meaningful tokens on whatever AI subscription you bring.

---

## Known failure modes

Structured data plus a capable LLM is powerful, and it fails in specific ways worth understanding before you rely on it.

**Plausible-but-wrong narratives.** The dangerous errors in AI health analysis are not hallucinations. They are coherent stories built on a single misread fact. One reviewer of this project reported a year-old AI-written genetics summary that misread strand orientation at a single MTHFR position: the genotype was reported as wild-type, and everything downstream (methylation status, supplement plan, lab interpretation) followed logically from the wrong call. The narrative stayed internally consistent for a year. Coherence is not evidence of correctness.

**Arithmetic done in prose.** Language models estimate numbers well enough to sound right and badly enough to matter: averages, percent changes, unit conversions, and risk scores drift when they are worked out in sentences. Every skill tells the AI to compute any such number with code and to say which numbers it computed. An AI that can't run code shows its arithmetic so you can check it.

**Anchoring on your theory.** Tell an AI what you think is going on and it tends to find support for it. SYMPTOM_ANALYSIS and PATTERN_DETECTION list what the data alone supports before they weigh your hypothesis, then report both, including when the data points somewhere else.

**Reading what isn't there.** A blurry scan or a cut-off digit invites a model to fill the gap with something plausible. INTAKE records an unreadable value as `UNREADABLE`, lists it for you to check against the original, and never fills it in from context or earlier results.

**Agreement is not verification.** Two AI models can agree and share the same mistake, and a model that reads the original reasoning tends to agree with it. That is why FACT_AUDIT works best blind, in a fresh session given the claims and the sources rather than the narrative.

**What the system does about it.** The metadata requirements in GENETICS.md (platform, chip version, genome build, strand orientation) force the assumptions that normally live inside the AI's reasoning to be written down where they can be audited, and every entered genotype records the verbatim raw-file line it came from. FACT_AUDIT exists specifically for this failure mode, in both directions: report mode re-derives a report's load-bearing claims from primary sources, and foundation mode audits the graph itself — every genetic call re-derived from the raw file, every lab row checked against the original document — because the most dangerous errors enter at ingestion, not at analysis. Verification Logs in GENETICS.md and LABS_HISTORY.md make "verified" a recorded state rather than a feeling, and MAINTENANCE flags when a foundation audit is overdue. MASTER_ANALYSIS carries a verification checklist and a Known Pitfalls section built from real production errors. RESEARCH_ENRICHMENT validates claims against primary literature. Triangulation helps most of all: genotype predictions, lab values, and symptoms should converge, and discordance is a signal to re-verify, never a detail to explain away.

**What it cannot do.** Verification checklists catch transcription errors; they are much weaker against coherent wrong narratives, because every downstream fact agrees with the upstream mistake. Anything load-bearing — a finding you would change a medication, supplement, or screening decision over — should be confirmed with clinical-grade testing and reviewed with a clinician before you act on it.

---

## Security considerations

Your health data is sensitive. A few things to keep in mind:

PHG files live on your local device — they're as secure as anything else on your computer. If you use full-disk encryption (FileVault on Mac, BitLocker on Windows), your health files are encrypted at rest. We recommend enabling this if you haven't already.

When you use a cloud AI, the files it reads are sent to that AI's provider and handled under its terms. In the United States, HIPAA protects your records held by your doctors and your health plan, but it generally does not cover the copy you share with a consumer AI app. Check whether your conversations are used for training, how long they are kept, and how to delete them. If you want nothing to leave your computer, use a local model (see [Fully offline](#fully-offline)).

**AI memory.** Some AI tools remember details from your conversations and carry them into later ones, stored in the tool's account or files rather than in your graph. That can copy health details outside this folder. This repository turns off Claude Code's auto memory for the folder (in `.claude/settings.json`), and `AGENTS.md` tells every agent not to store health details in its own memory unless you ask. For other tools, check their memory settings and whether you can see, export, and delete what they keep. (Claude's Cowork, for example, shares memory with chat by default, and you can turn memory off per task.)

**Where to keep your copy.** Most people download the ZIP, unzip it, and fill in their data locally. Git is not involved, so nothing can be pushed by accident.

**Never keep your data in a GitHub fork.** Every fork of a public repository is public, and GitHub does not let you make it private. Forks are for contributing changes back to this project. If you want your copy on GitHub, click **Use this template**, choose **Private**, and work in that new repository. A private repository still stores your files on GitHub's servers, so keep your data out of git there too. If you have already pushed health data to a fork, treat it as public: delete the fork, ask GitHub Support to purge the data (commits from a deleted fork can stay reachable on GitHub), and know that nothing can recall copies others may already have made.

**If you use git.** The `.gitignore` keeps dated log entries, integration data files, raw exports, generated reports, and the inbox out of git. One important exception: every state file (the full list is under [State files](#state-files-modified-in-place) above) is a tracked template, so git treats your filled-in edits as normal changes. Before your first commit, untrack each state file (for example `git rm --cached PROFILE.md`, and the same for every other one), then uncomment every state-file line in `.gitignore`. **Always check before pushing:** run `git status` and review what's staged.

The MIT license applies to the template schema and skill files. It does not grant anyone rights to your personal health data.

### Sharing parts of your graph

The unit of sharing is the report, never the raw graph. When a clinician, family member, or coach needs something, generate the scoped artifact (a SPECIALIST_TRANSLATOR brief, a DOCTOR_PREP summary, a HEALTH_MEMO) and share that. Before sharing anything, strip what the recipient does not need: insurance IDs, other providers' names if irrelevant, and anything about family members that is their story rather than yours. A quick pass with your AI ("review this brief for anything the recipient doesn't need") is cheap insurance. And remember that anything sent through a portal, email, or messaging app is governed by that channel's retention, not yours.

---

## Running graphs for more than one person

A health graph per person, a folder per graph. That is the entire architecture: copy the template again for your partner, your child, or a parent you help care for, and keep each copy in its own folder. The skills work identically on every copy, and nothing cross-contaminates because nothing is shared except the methodology.

Two practices matter for caregivers. First, keep each person's folder clearly named and point your AI at exactly one at a time; a model with two people's labs in context will eventually blend them. Second, respect that a graph you maintain for someone else is still their record: pregnancy monitoring, a child's growth data, or an aging parent's medication list deserve the same sharing discipline you apply to your own, and more consent, not less, as they become able to hold it themselves.

---

## If you're building a health company

The substrate problem is solved here, and it is MIT licensed: commercial use is free, no permission needed. If you are building a health product, the schema, the intake methodology, the analysis skills, and the dashboard shell are undifferentiated plumbing you no longer have to design, debate, or maintain. Fork it and ship sooner.

Your differentiation was never going to live in the plumbing. It lives in three places:

- **Novel data collection.** A sensor, assay, or diagnostic that produces a measurement nobody else has. Give it an integration format (a README and a _TEMPLATE, following the pattern of any `integrations/` directory here) and every AI your customer uses can reason over your data alongside everything else about them. Data that lands in a customer's graph is worth more to them than data trapped in your app, and they will know the difference.
- **Novel interpretation.** Models or clinical expertise that read data only you understand. Ship the methodology as a skill: your analysis, their graph, any AI.
- **Novel interventions.** The product, service, or care you actually deliver. The graph gives your intervention the longitudinal context that shows whether it works, which is the evidence your retention and your renewals depend on.

What building on an open substrate buys you is the thing you cannot manufacture: trust. "Export your complete data as a Personal Health Graph" is a one-line feature that tells customers they are not hostages, and it costs you nothing if your product is good.

Two norms, not obligations: keep the export path real (a PHG folder that actually works after a customer leaves), and send format improvements upstream so the substrate stays coherent for everyone. INTAKE now reads FHIR exports; a writer that exports a graph back to FHIR remains an open invitation.

---

## Contributing

This schema is open. If you build something useful on top of it — a new skill, a better integration format, a tool that writes to these files — share it. The system gets better as more people use it and refine it.

---

## Disclaimer

Personal Health Graph is a personal project shared as a public resource. It is not a medical device, clinical decision support system, or healthcare product. Nothing in this repository constitutes medical advice. AI-generated analysis from these files is informational only — it has not been clinically validated and may contain errors. Always consult qualified healthcare professionals before making decisions about your health.

See [DISCLAIMER.md](DISCLAIMER.md) for complete terms, and [LICENSE](LICENSE) for the MIT license.

## Credits

Built by [Garrett Ruhland](https://www.linkedin.com/in/garrett-ruhland). Born from the frustration of having a decade of health data scattered across a dozen systems, and the realization that the most useful thing I could build for my own health was a set of files on my local drive.

*Doesn't replace your doctor. Makes every AI smarter about you.*
