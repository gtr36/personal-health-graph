---
schema_version: "0.4.0"
type: skill
name: Fact Audit
description: Adversarially re-verify health data accuracy in two modes. Report mode re-derives a prior report's load-bearing claims from primary sources; foundation mode audits the graph's own data (genetics, labs, regimen) against the raw exports it was transcribed from. The defense against plausible-but-wrong narratives, at both the analysis layer and the ingestion layer.
reads:
  - reports/*.md (the report under audit)
  - LABS_HISTORY.md
  - GENETICS.md
  - MEDICATIONS.md
  - SUPPLEMENTS.md
  - integrations/labs/*.md
  - integrations/raw/** (original documents, when re-derivation requires them)
  - symptoms/*.md
  - journal/*.md
  - TIMELINE.md
  - DOCTOR_QS.md (visit log, for regimen verification in foundation mode)
writes:
  - GENETICS.md (Verification Log entries, foundation mode only)
  - LABS_HISTORY.md (verification annotations and Verification Log entries, foundation mode only)
  - GENETICS.md, LABS_HISTORY.md, MEDICATIONS.md, SUPPLEMENTS.md (corrections to discrepant rows, each applied only after the user confirms it; foundation mode only)
default_range: one report per audit (report mode) or the full graph (foundation mode)
output_format: claim-by-claim or row-by-row audit with verdicts
saves_to: reports/fact_audit_YYYY-MM-DD.md (report mode) | reports/foundation_audit_YYYY-MM-DD.md (foundation mode)
---

# Skill: Fact Audit

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose

The dangerous errors in AI health analysis are not hallucinations. They are coherent narratives built on a single misread fact: a genotype read on the wrong strand, a unit conversion done once and wrong, a lab value attributed to the wrong date. Everything downstream agrees with the upstream mistake, so the narrative reads as internally consistent for as long as nobody re-derives the foundation. (See the Known Failure Modes section of the README for a real example that survived a year.)

This skill is the countermeasure, and it runs in two modes because the errors enter at two layers:

- **Report mode** audits a completed analysis: extract its load-bearing claims and re-derive each one from primary sources as if the original analysis did not exist.
- **Foundation mode** audits the graph itself: the most dangerous errors enter at ingestion, when an AI transcribes a raw genotype file, a lab PDF, or a CSV into the foundation files that every later analysis trusts. Foundation mode re-derives the foundation from the raw exports.

Infer the mode from the request. "Audit this report" is report mode; "verify my genetics," "check the graph," or a first audit after a bulk import is foundation mode. When in doubt after a large intake, run foundation mode first: a verified foundation makes every report audit cheaper.

## Run it blind

An auditor who has read the original reasoning tends to inherit its mistakes: a persuasive explanation makes its errors harder to see. So the re-derivation runs blind:

- Start a fresh session (a new conversation or a separate agent) that has not seen the analysis being audited.
- Give it the claim list (report mode) or the foundation files (foundation mode), plus the source files. Never give it the report's narrative, reasoning, or conclusions.
- If a fresh session is not possible, re-derive each claim from its sources before re-reading what the report said about it, and say in the output that the audit was not blind.

Compute every re-derived number (unit conversions, averages, percent changes, day counts) with code when you can run it.

## Mode 1: Report audit

### Step 1: Extract the load-bearing claims

Read the report under audit. Identify the 5-15 factual claims that, if wrong, would change a conclusion or recommendation. A load-bearing claim is one a decision rests on, not a passing observation. For each claim record: the claim as a single checkable statement, where in the report it appears, the source the report cited (if any), and which conclusion depends on it. This list, without the report, is what the blind re-derivation receives.

### Step 2: Re-derive each claim from primary sources

Work from the most primary source available, not from the file the report itself cited. The hierarchy: original document in `integrations/raw/` > integration summary file > LABS_HISTORY/GENETICS aggregate > the report's own restatement.

Apply the known error classes as a checklist against every claim where the class applies:

- **Strand orientation (genetics):** re-check the genotype against the raw file, confirm the file type and its orientation convention (see Foundation mode, Step 2), and confirm which allele is reference and which is alternate at that position before accepting a zygosity call. Translate gene-strand names (C677T, Val158Met) before comparing them with plus-strand letters, and never read "reference" as "normal."
- **Units:** re-derive any converted value for analytes with a fixed conversion factor (mg/dL vs mmol/L, ng/mL vs nmol/L for vitamin D). Never convert Lp(a) between mass (mg/dL) and molar (nmol/L) units (EAS 2022 consensus). Treat any converted Lp(a) value as an error, and use the value in the unit the lab reported. Conversion errors compound silently.
- **Date attribution:** confirm the value belongs to the draw date claimed, especially where multiple panels exist. Trend claims die on one misdated point.
- **Reference ranges:** confirm the range cited is the range from that lab's report, not a generic or remembered one, and that a "target" is labeled as a target with its source rather than presented as a reference range.
- **Biomarker identity and method:** confirm the analyte (free vs total testosterone, ALT vs AST swaps) and the method or equation behind it: calculated vs direct LDL-C and which equation, which eGFR equation, hs-CRP vs standard CRP, and which 25(OH)D assay. A change of method or equation is not a trend.
- **Temporal ordering:** for any causal or correlational claim, confirm the exposure actually preceded the outcome using TIMELINE.md and source dates.
- **Dose and identity (supplements/medications):** confirm the substance, form, and dose cited match SUPPLEMENTS.md / MEDICATIONS.md.
- **Arithmetic:** recompute every derived number with code. Never accept a computed figure because it looks plausible.

**Support check.** A cited source is not the same as a supporting source. For every claim that cites a quote, a source line, or a study, read the cited text and decide whether it actually states the claim: fully, partly, or not at all. Published evaluations of AI-written health answers have found that models attach real quotes to nearly every claim while a large share of those quotes do not fully support the claim they sit next to. Check that the support is there, not just the citation.

### Step 3: Verdict per claim

- **VERIFIED:** re-derivation reproduces the claim from primary sources, and any cited source fully supports it.
- **OVERSTATED:** the sources support a weaker claim than the report makes (an association reported as a cause, one study reported as a consensus, a partial match reported as a full one). State what the sources do support.
- **DISCREPANT:** re-derivation produces a different value, date, genotype, or direction. State both versions and trace where the divergence entered.
- **UNVERIFIABLE:** the primary source is missing or ambiguous. State exactly what document would settle it.

### Step 4: Propagation analysis

For every DISCREPANT or OVERSTATED claim, trace what else in the report inherits the error. This is the step that distinguishes a typo from a poisoned narrative: one wrong genotype can invalidate a supplement rationale, a risk assessment, and a protocol recommendation simultaneously. List the affected conclusions explicitly.

### Step 5: Independent second audit (optional)

Because PHG is AI-agnostic, the same blind audit can run on a different frontier model, in its own fresh session, with the same inputs and without the first audit's verdicts. Treat it as a second reader, not as proof. Models share much of their training data and make correlated errors, so two models agreeing does not verify a claim; only a primary source does. Use disagreement as a pointer: claims where the two audits differ get human re-verification first. Note in the report whether a second audit was run.

## Mode 2: Foundation audit

### Step 1: Scope

Genetics always audits at 100 percent: the file is small and the stakes are the highest in the system. Labs audit fully on a first pass or after a bulk import; on routine passes, audit every flagged row, every row feeding an active concern, and a random 20 percent of the rest (draw the sample with code). Medications and supplements audit fully (they are short lists). State the scope in the output.

### Step 2: Genetics re-derivation

For every populated row in GENETICS.md:

1. **Identify the file.** Confirm the raw file type (consumer array export or VCF from sequencing) and its genome build from the file header, and check both against the GENETICS.md metadata.
2. **Find the verbatim line.** In an array export, search for the exact rsID; if it is missing, also search by position and by merged or platform-specific IDs (23andMe uses internal IDs that begin with `i`) before concluding the variant is absent. In a VCF, search by chromosome and position on the file's build: the ID column is often ".", and rsIDs get merged or retired over time, so position plus alleles is the reliable key. Record the line; if the row already carries one, confirm it matches the file.
3. **Confirm orientation.**
   - *Array exports:* state the platform's strand convention and, at this position, which allele is reference and which is alternate. If this cannot be confirmed from available sources (a research connector, the platform's documentation), mark the interpretation UNVERIFIABLE rather than assuming. That exact assumption is how a genotype reads as wild-type for a year while being homozygous variant. Palindromic SNPs (A/T or C/G) cannot be oriented from the allele letters alone. Gene-based names follow the gene's strand: MTHFR lies on the minus strand, so 677TT appears as AA in a plus-strand file.
   - *VCF files:* REF and ALT are written on the forward strand of the reference genome, so there is no strand flip to apply. Confirm the REF base matches the reference genome at that position and build, then read the genotype from the GT field (0 is REF, 1 is the first ALT). Genes on the minus strand are still written in forward-strand letters, so translate to the gene's own alleles before comparing with literature that uses them. Reference does not mean normal: at rs6025 (Factor V Leiden) the GRCh37 reference base is the Leiden allele itself, so a non-carrier appears as 1/1 in a GRCh37 VCF and as 0/0 in a GRCh38 VCF. Read meaning from the alleles, never from 0 and 1.
4. **Check call quality (VCF).** A call that does not PASS the FILTER column, or has low genotype quality (GQ) or read depth (DP), is UNVERIFIABLE, not a genotype.
5. **Re-call independently.** Derive the zygosity and interpretation from the verbatim line alone, then compare to the recorded row.
6. **Star alleles** (CYP2D6, CYP2C19, and others): re-check every defining variant, not just one, against current PharmVar definitions, and record the PharmVar release or calling-tool version, because definitions are revised. Some calls, notably CYP2D6 copy number changes and hybrid alleles, cannot be made from an array or a standard VCF; mark them as needing a clinical test.
7. **When the position is not in the file:**
   - *Array export:* if the searches in item 2 still find nothing, the variant was not on the chip, so the row says "not genotyped." A no-call (such as `--` in 23andMe files or `0` in AncestryDNA files) means it was tested and failed. Neither carries an interpretation.
   - *Variant-only VCF:* a missing position is unknown. It often means the person matches the reference there, but only if that region was sequenced well, which a plain VCF cannot show, and the reference allele is not always the usual one (item 3). Record "not in VCF; coverage unknown," and never treat it as a result for anything actionable. A gVCF with reference blocks, or a coverage report, can settle it.
   - Never write a genotype for a position the file does not support.

### Step 3: Labs verification

For each in-scope LABS_HISTORY row: verify value, unit, reference range, flag, and draw date against the panel summary in `integrations/labs/` AND the original document in `integrations/raw/labs/` where archived. Re-derive any unit conversion from the original, with code (Lp(a) is never converted; see Units in Mode 1). Confirm biomarker identity and method across name normalizations (free vs total, calculated vs direct, the eGFR equation, hs-CRP vs standard CRP, the 25(OH)D assay), and note where rows of the same biomarker come from different methods, so no analysis reads the difference as a trend. A value recorded as UNREADABLE stays UNREADABLE until someone reads the original; never resolve it by inference. A value that appears only in LABS_HISTORY with no panel file and no raw document is UNVERIFIABLE.

### Step 4: Regimen verification

MEDICATIONS.md and SUPPLEMENTS.md entries against their sources: pharmacy records, the visit log in DOCTOR_QS.md, intake reports. Doses and start dates especially, because downstream temporal analysis depends on them.

### Step 5: Record the results

- Append a Verification Log entry to GENETICS.md, and to LABS_HISTORY.md when labs were in scope. Head each entry `### YYYY-MM-DD | [full | flagged rows + sample] | [method and model]`, then fill in that file's entry template (whether the audit was blind, rows verified, discrepancies, unverifiable rows).
- Annotate verified LABS_HISTORY rows per that file's verification convention.
- **Corrections are proposed, never silently applied.** For every DISCREPANT row, show the user the recorded value, the re-derived value, and the source line, and apply the fix only on their confirmation. A verification pass that silently rewrites the foundation is itself an unaudited ingestion event.
- Save the foundation audit report with the row-level verdict table.

### When to run foundation mode

After any bulk INTAKE. After GENETICS.md is first populated. Before the first MASTER_ANALYSIS. Annually for genetics (re-verification, and separately re-interpretation: the genotype does not change, but what research says about it does). And after any downstream finding that surprises you: surprise is a trigger, not a reassurance.

## Output format

```
## Fact Audit
Audited report: [filename] (or: Foundation audit, scope [...])
Date: [date]
Blind: [yes, fresh session / no, with reason]
Claims extracted: [N] | Verified: [N] | Overstated: [N] | Discrepant: [N] | Unverifiable: [N]
Second audit: [run with (model), blind / not run]
Numbers recomputed with code: [yes / no, with reason]

### Verdict table
| # | Claim | Verdict | Primary source checked | Support check | Note |
|---|-------|---------|------------------------|---------------|------|

### Discrepancies and overstatements
[For each: the claim as reported, the re-derived finding, where the divergence entered, and every downstream conclusion affected]

### Unverifiable claims
[What document or data would settle each]

### Bottom line
[Does the audited report's overall conclusion survive? 2-3 sentences.]
```

## Important notes

- **Audit the report, not the author.** The output is a verdict table, not a critique. Most audits should find most claims VERIFIED; that result is valuable, not wasted effort.
- **Re-derive, don't re-read.** Confirming a claim by re-reading the sentence that made it is the failure mode this skill exists to prevent. Every verification must touch a source file.
- **Agreement is not verification.** Not between two models, not between two runs of the same model, and not between the report and its own citations. Only a primary source verifies.
- **When to run:** after any MASTER_ANALYSIS or RISK_ASSESSMENT that will inform a real decision; before sharing any report with a clinician; after INTAKE processes a large or messy batch; any time a finding surprises you. Surprise is a trigger, not a reassurance.
- **A clean audit is not a guarantee.** This skill catches transcription and derivation errors. It cannot validate clinical interpretation. Load-bearing findings still need clinical-grade confirmation before they inform medical decisions.
- **Foundation mode is the trust anchor.** The system's assurance is never "the AI read it correctly." It is that every fact in the foundation carries a path back to its primary source, and this mode walks those paths on a schedule. MAINTENANCE tracks when it last ran.
