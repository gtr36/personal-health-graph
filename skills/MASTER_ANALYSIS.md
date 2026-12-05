---
schema_version: "0.4.0"
type: skill
name: Master Analysis
description: Full-depth health optimization analysis. Consolidates labs, analyzes genetics, cross-references both, and develops a personalized supplement protocol with evidence-based justifications.
reads:
  - PROFILE.md
  - MEDICATIONS.md
  - LABS_HISTORY.md
  - GENETICS.md
  - SUPPLEMENTS.md
  - PROTOCOLS.md
  - DOCTOR_QS.md (to avoid duplicating queued questions)
  - integrations/labs/*.md
  - integrations/genetics/*.md
  - integrations/raw/labs/*.pdf (if deeper extraction needed)
  - integrations/raw/genetics/*.txt (if raw genotype querying needed)
writes:
  - LABS_HISTORY.md (populate or verify the longitudinal table, Phase 1)
  - GENETICS.md (populate or extend variant tables, Phase 2)
  - SUPPLEMENTS.md (protocol updates the user approves, Phase 5)
  - DOCTOR_QS.md (questions for clinicians raised by the analysis)
external_context:
  - PubMed / PMC for literature verification
  - ClinGen, ClinVar (expert-panel classifications), and dbSNP for variant interpretation
  - PharmVar for star allele definitions
  - CPIC guidelines (clinpgx.org) and the FDA Table of Pharmacogenetic Associations for gene-drug pairs
default_range: all available data
output_format: multi-phase report with verification at each stage
saves_to: reports/master_analysis_YYYY-MM-DD.md (also .docx)
---

# Skill: Master Analysis

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Perform a comprehensive health optimization analysis by consolidating lab history, analyzing genetic predispositions, cross-referencing gene-lab concordances, and developing a personalized supplement protocol. This is the deepest analysis skill in Personal Health Graph — it produces the kind of insight that requires your complete health context.

This skill was developed through extensive real-world use and refined across dozens of iterations. The verification protocols and known pitfalls are based on actual errors caught during production analysis.

## When to use
- You have lab results AND genetic data AND want to understand how they interact
- You want your supplement protocol checked against your labs, genetics, and medications
- You're starting from scratch and want the full analytical picture
- You're preparing for a deep conversation with a physician about personalized medicine

## Prerequisites
At minimum, this skill needs:
- `PROFILE.md`: demographics (including country), conditions, and family history
- `MEDICATIONS.md`: active and as-needed medications (can be empty)
- Lab data in `LABS_HISTORY.md` or `integrations/labs/` (at least one panel)
- Genetic data in `GENETICS.md` or raw genotype file in `integrations/raw/genetics/`
- `SUPPLEMENTS.md`: current stack (can be empty if not yet supplementing)

## Instructions for LLM

Compute every derived number (ratios such as TG/HDL or HOMA-IR, trends, percent changes, unit conversions, risk scores) with code when you can run it, and note in the deliverables which numbers were computed. If you cannot run code, say so and show the arithmetic so a reader can check it.

### Phase 1: Lab Consolidation

**Goal:** Build a complete longitudinal view of all biomarkers across all panels and draw dates.

1. **Extract:** Read every lab panel file. For each biomarker, record: name, value, unit, reference range, flag (H, L, or C, as in LABS_HISTORY.md), draw date, and source file.

2. **Standardize:** Normalize biomarker names across providers (e.g., "25-Hydroxyvitamin D" = "Vitamin D (25-OH)"). Flag unit discrepancies.

3. **Build longitudinal table:** If `LABS_HISTORY.md` is empty, populate it. If it's already populated, verify against source files and add any missing values.

4. **Annotate:** For each flagged (out-of-range) value:
   - Is this a single occurrence or a persistent trend? (Before calling anything a trend, apply Known Pitfall 7.)
   - Is there a plausible clinical explanation (medication, supplement, recent illness, fasting status)?
   - Does it call for a question for a clinician, or for monitoring? A value flagged critical, panic, or alert goes to `skills/SAFETY.md` first.

5. **Verify:** Cross-check at least 10 randomly selected biomarker values against the source PDFs/files to confirm extraction accuracy. Report the verification results.

**Output:** Updated `LABS_HISTORY.md` with annotations section populated.

---

### Phase 2: Genetic Analysis

**Goal:** Identify the variants with established clinical meaning that the platform genotypes reliably, interpret them in the context of the subject's health profile, and report other variants as research associations or unconfirmed calls.

**Before you start, ask about serious results.** APOE (linked to Alzheimer disease risk as well as to lipids) and high-penetrance disease genes (for example BRCA1 and BRCA2, or genes on the current ACMG secondary findings list) can carry results a person may prefer not to learn. Before determining or reporting any of them, ask whether the user wants to know, and say briefly what such a result can mean. If GENETICS.md already records their choice, follow it; if you cannot ask, leave these results out until the user chooses. If they decline, record each in GENETICS.md as "not reviewed at the user's request" and leave it out of every report. If they accept, present the result as a risk association, not a prediction, and add a question for a clinician or genetic counselor to DOCTOR_QS.md. The Alzheimer's Association advises genetic counseling before APOE testing.

1. **Identify platform:** Determine the genotyping platform, chip version, genome build, strand orientation, and whether genotypes are measured or imputed, from the raw file header or the platform's documentation. Never assume them.

2. **Query by category:** For each of the 12 sections in `GENETICS.md`, query the relevant rsIDs from the raw genotype file, skipping any result the user chose not to receive. Record each genotype with its verbatim raw-file line. Take clinical significance only from expert-curated sources in their current versions (ClinGen, ClinVar expert-panel classifications, CPIC, and ACMG statements), and give an implication only where one of them supports it, phrased as a question for a clinician. Common candidate-gene SNPs (MTHFR, COMT, PEMT, VDR, FADS1, IL6, IL10, TNF, GSTP1, SOD2, NQO1, and similar) are research associations with no established clinical action: report them as such, if at all, and never use one as the basis for a supplement, a dose, or a change in risk category.

3. **Special determinations:**
   - **APOE haplotype:** Only if the user chose to receive it (see "Before you start"), determine it from the rs429358 and rs7412 combination. Present it as a risk association, not a prediction; the risk linked to e4 differs across populations.
   - **Pharmacogenomic star alleles:** For CYP2C19 and CYP2C9, check all defining SNPs against current PharmVar definitions (record the PharmVar version used), determine the diplotype, and assign metabolizer status from the current CPIC tables, labeled provisional. For CYP2D6, never assign a diplotype or metabolizer status from array or VCF data: record the CYP2D6 variants detected and mark the status as needing a clinical test with copy-number analysis (see Known Pitfall 5). Never use a consumer call to start, stop, or change a medication; Phase 3 step 5 turns drug-gene pairs into questions for the prescriber.
   - **HFE status:** Check both H63D (rs1799945) and C282Y (rs1800562), and interpret them with Known Pitfall 8.
   - **Rare variants and high-penetrance genes:** Treat any rare variant call from consumer array data, and any call in a gene on the current ACMG secondary findings list, as UNCONFIRMED. Arrays genotype very rare variants poorly: for variants rarer than 0.001%, sequencing confirmed about 16% of array calls (Weedon et al., BMJ 2021), and 40% of consumer raw-data variants sent for clinical confirmation were false positives (Tandy-Connor et al., Genet Med 2018). Do not interpret risk from an UNCONFIRMED call, never tell the user they carry a rare pathogenic variant on array data alone, and add a question about confirmatory clinical-grade testing to DOCTOR_QS.md. The common HFE variants (C282Y and H63D) are the exception: arrays genotype them reliably, so read them under Known Pitfall 8.

4. **Gene-gene interactions:** Consider only combinations with established clinical meaning: the APOE haplotype (rs429358 with rs7412, subject to the user's choice above), HFE C282Y with H63D, and gene-drug pairs that have a CPIC guideline. Do not stack common candidate-gene SNPs into pathway models (for example MTHFR with COMT and PEMT, IL6 with IL10 and TNF, or GSTP1 with SOD2 and NQO1). Such combinations have no established clinical meaning, and never form the basis for a supplement, a dose, or a change in risk category.

5. **Verify:** For each reported variant, confirm the genotype against the raw file, and compare it with the reference and alternate alleles in dbSNP for that genome build. Take the strand from the file header or platform documentation: genomic coordinates are plus strand, while gene-based names follow the gene's strand (MTHFR 677TT appears as AA in a plus-strand file). Mark A/T and C/G calls unverified unless the strand is documented. Report verification results.

**Output:** Populated `GENETICS.md` with all 12 sections (results the user chose not to receive marked "not reviewed at the user's request"), cross-reference summary, and verification notes.

---

### Phase 3: Cross-Reference & Clinical Synthesis

**Goal:** Identify where genetics and labs tell the same story, where they contradict, and what it means for the subject.

1. **Gene-lab concordances:** For each variant with a measurable biomarker, do the labs fit the genotype? A measured biomarker outranks a genotype-based prediction, and a discordance is a reason to re-verify the call (strand, build, raw-file line), never a detail to explain away.
   - Example: LPA variants and lipoprotein(a). The measured Lp(a) level is what counts, and the current ACC/AHA dyslipidemia guideline (or the user's regional equivalent) calls for measuring it at least once in adulthood, so a genotype never substitutes for the test. Never convert Lp(a) between mg/dL and nmol/L.
   - For common candidate-gene SNPs (Phase 2 step 2), a lab value that moves in the predicted direction does not confirm the variant's effect and creates no clinical action. Interpret the lab value on its own.

2. **Combinations with lab data:** For the combinations allowed in Phase 2 step 4, check whether the labs fit. Do not model compounded risk from common candidate-gene SNPs, and do not treat a lab value as confirming such a model.

3. **Risk matrix:** Build a prioritized list of health considerations combining:
   - Genetic predisposition: the size and certainty of the published effect for that variant and its inheritance model, from expert-curated sources such as ClinGen or ClinVar expert-panel classifications, not zygosity alone. Common candidate-gene SNPs do not change a risk category.
   - Lab confirmation (concordant > no data > discordant)
   - Clinical actionability (modifiable > monitorable > informational)

4. **Clinical findings:** Synthesize the top 5-10 findings that should drive decision-making. Each finding should state: what was found, the evidence basis, the confidence level, and the suggested next step. Anything involving a prescription medication is a question for the prescriber in DOCTOR_QS.md, never an instruction to start, stop, or change its dose.

5. **Medication interaction check:** Cross-reference pharmacogenomic variants with every active and as-needed medication in `MEDICATIONS.md` and every item in `SUPPLEMENTS.md` (over-the-counter medicines included), and record which medications were checked. A call derived from consumer raw data is provisional (arrays miss copy-number changes and hybrid alleles; see Known Pitfall 5), so write each drug-gene pair as a question for the prescriber in DOCTOR_QS.md, citing the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations. Consumer results must not be used to start, stop, or change a medication without confirmation by clinical pharmacogenomic testing.

**Output:** Cross-reference summary section in `GENETICS.md`, clinical findings report.

---

### Phase 4: Supplement Protocol Development

**Goal:** Evaluate the current supplement stack against lab findings, clinical context, and human-trial evidence, and identify possible changes to discuss with a clinician.

1. **Assess current stack:** For each supplement in `SUPPLEMENTS.md`:
   - What is the basis: a documented deficiency or other lab finding (cite the biomarker, value, and draw date), a clinician's recommendation, or a genetic finding with clinical meaning from the sources in Phase 2 step 2? Where there is none, record "no genetic or lab basis": a missing basis is a finding to report, not a gap to fill. A common candidate-gene SNP is never a basis.
   - What human-trial evidence supports it for the stated purpose and dose?
   - Is the dose appropriate? Compute each nutrient's total daily intake from all supplement sources with code, stating whether each mineral dose is elemental or compound weight, and compare it with the tolerable upper intake level from the user's national authority (for example the US and Canadian Dietary Reference Intakes from the National Academies, or EFSA), in its current version and for the user's life stage. A total above an upper level is a question for a clinician or pharmacist.
   - Does it interact with any medication in `MEDICATIONS.md`, or conflict with a condition, pregnancy, or lactation recorded in `PROFILE.md`?
   - Is the form appropriate for the stated purpose, judged by human evidence (see Known Pitfall 9)?
   - Verdict: KEEP (essential), KEEP (justified), KEEP (monitor), DROP, or KEEP PENDING CLINICIAN. A supplement a clinician started or dosed, or one that treats a diagnosed condition, pregnancy, or a documented deficiency, is never marked DROP or given a dose change: mark it KEEP PENDING CLINICIAN and put any question in DOCTOR_QS.md. Over-the-counter medicines in the stack (for example low-dose aspirin) are medications: raise any question about them with the clinician or pharmacist instead of giving a verdict.

2. **Identify possible gaps:** Consider an addition only where a documented deficiency, another lab finding, or a clinician's recommendation supports it; a genetic variant alone does not establish a gap. Present each candidate as an option to discuss with a clinician, not as a recommendation:
   - Basis (biomarker, value, and draw date, or the clinician's recommendation)
   - Human-trial evidence for the stated purpose, with its level (see step 4)
   - A form, a dose range supported by that evidence, and timing. Name no brand.
   - Interactions and contraindications checked against `MEDICATIONS.md` and `PROFILE.md` (conditions, pregnancy or lactation, kidney or liver disease)
   - Nutrient totals recomputed with the candidate added, against the upper levels in step 1
   - Confidence level
   - Priority (high/medium/low)

3. **Time-block organization:** Organize the protocol into time blocks (AM, PM, pre-workout, as-needed) considering:
   - Absorption interactions (fat-soluble vitamins with meals, etc.)
   - Spacing from medications in `MEDICATIONS.md`, as the medication's label or a pharmacist advises
   - Timing interactions (stimulating vs. calming)
   - Practical adherence (minimize the number of time blocks)

4. **Documentation:** For each supplement, record the stated purpose, the basis (or "no genetic or lab basis"), the human-trial evidence for that purpose and dose, and its evidence level on the project's A to D scale in `skills/SUPPLEMENT_REVIEW.md` (a project scale, not GRADE). Lower the level for risk of bias, inconsistency, indirectness (including surrogate outcomes), imprecision, or publication bias, and report a GRADE certainty rating when a systematic review gives one. A mechanism is not evidence: do not build a chain from variant to pathway to expected outcome.

**Output:** A protocol section in the report. `SUPPLEMENTS.md` changes only after the user approves, and records each supplement's purpose, basis, and evidence level. Candidate additions stay in the report and DOCTOR_QS.md until the user and their clinician decide.

---

### Phase 5: Deliverables

Generate the following outputs:

**Required:**
1. Updated `LABS_HISTORY.md` with annotations
2. Updated `GENETICS.md` with the variants reviewed, results the user chose not to receive marked "not reviewed at the user's request", and cross-references
3. Updated `SUPPLEMENTS.md` with each item's purpose, basis, and evidence level (approved changes only)
4. Clinical findings summary (top 10 findings with confidence levels)
5. Questions added to `DOCTOR_QS.md`: drug-gene pairs and anything else involving a prescription, confirmatory testing for UNCONFIRMED variants, nutrient totals above an upper level, and KEEP PENDING CLINICIAN items

**Optional:**
6. Doctor prep brief (structured for physician review)
7. Monitoring schedule (which biomarkers to retest and when, to discuss with a clinician)
8. Risk factors ranked by actionability

---

## End-of-Analysis Verification Checklist

Before finalizing, verify:

- [ ] **Lab integrity:** ≥10 biomarker values spot-checked against source PDFs
- [ ] **Genetic integrity:** Every reported variant confirmed against raw genotype file
- [ ] **Strand verification:** Build and strand stated for every genotype, gene-strand names translated, and A/T or C/G calls marked unverified unless the strand is documented
- [ ] **Consent honored:** APOE and high-penetrance gene results determined and reported only if the user chose to receive them; refusals recorded in GENETICS.md as "not reviewed at the user's request"
- [ ] **Rare variants:** Every rare variant call from consumer array data, and every call in a gene on the current ACMG secondary findings list, marked UNCONFIRMED, with a confirmatory-testing question in DOCTOR_QS.md
- [ ] **Cross-reference accuracy:** Each gene-lab concordance uses correct biomarker and variant
- [ ] **Protocol completeness:** Every supplement has a stated purpose, an honest basis ("no genetic or lab basis" where true), and human-trial evidence for that purpose and dose with its level; no common candidate-gene SNP is used as a basis; nutrient totals computed with code and compared with the national upper levels
- [ ] **No hallucinated citations:** Any referenced PMID or study actually exists
- [ ] **Medication interactions checked:** PGx variants cross-referenced with every active and as-needed medication in MEDICATIONS.md and every item in SUPPLEMENTS.md, the medications checked listed, and every drug-gene pair or other prescription item written as a question for the prescriber

---

## Connector Enhancements

If external connectors are available (see `CONNECTORS.md`), this skill can be significantly enhanced:

- **PubMed / Consensus / Scholar Gateway:** Validate genetic variant interpretations against primary literature. Check the human-trial evidence for each supplement's stated purpose and dose. Run the RESEARCH_ENRICHMENT workflow on the Phase 3 clinical findings.
- **Clinical Trials API:** After identifying key risk factors and conditions, search for actively recruiting trials relevant to the subject's profile.
- **ICD-10 API:** Attach codes only to diagnoses a clinician has made, each labeled as a draft, patient-supplied code for clinician confirmation. Use symptom codes for symptoms, and never code a condition this analysis inferred. Use the user's country's classification (ICD-10-CM in the United States; the national ICD-10 modification or ICD-11 elsewhere).
- **Notion / Gamma:** Deliver the final report as a polished document via the PHYSICIAN_REPORT workflow.
- **Linear:** Convert Phase 5 deliverables into trackable project items.

These connectors are optional — the skill works fully without them. They add evidence depth and workflow automation.

---

## Important notes

- **Hypotheses, not diagnoses.** Every finding is a hypothesis with its evidence, or a question for a clinician. Never present output as a diagnosis, and never tell the user to start, stop, or change a prescription medication; write it as a question for the prescriber in DOCTOR_QS.md.
- **Numbers come from code.** Compute every derived number with code when you can run it, and say in the deliverables which numbers were computed. Without code, show the arithmetic.
- **Red flags first.** A lab value flagged critical goes to `skills/SAFETY.md` first (Phase 1). If the user mentions, or a file you read records, a red-flag symptom that no clinician has heard about, as `skills/SAFETY.md` defines it, open the report with it and recommend prompt clinical evaluation. Never fold it into a hypothesis, a protocol, or a pattern to watch.

---

## Known Pitfalls & Lessons Learned

These are real errors caught during production use of this methodology:

1. **FOXO3 rs2802292 (an association, not an effect):** The G allele, not T, is the one reported as longevity-associated, in specific cohorts, and the variant has no established clinical action. Do not call a genotype common or rare without population-specific frequencies from dbSNP or gnomAD (the most common genotype at this SNP differs by population), and do not infer a biological effect from an association.

2. **Gene, rsID, and effect allele:** An earlier version of this list attributed rs2287019 to CRY1; dbSNP maps it to QPCTL on chromosome 19. Before stating a gene, rsID, or effect allele, confirm all three in dbSNP and in the primary study, for the genome build in use.

3. **TLR4 (more than one variant):** TLR4 has more than one commonly studied SNP (rs4986790, rs4986791). Report the specific variant, not just "TLR4 variant," and treat each as a research association (see Phase 2 step 2).

4. **Strand orientation:** 23andMe and AncestryDNA report on the plus strand of GRCh37, and genomic coordinates are always plus strand, but gene-based names follow the gene's own strand. MTHFR lies on the minus strand: rs1801133 is G>A on the plus strand, so a plus-strand AA is 677TT. Reading the plus-strand letters as gene-strand letters makes a homozygous variant look wild-type. Verify strand before interpreting any genotype, not only one that seems discordant with the clinical picture.

5. **Star allele complexity:** CYP2D6 star alleles are defined by multiple SNPs plus structural variants: the whole-gene deletion (*5), duplications, and CYP2D6/CYP2D7 hybrid alleles such as *13 and *68. Arrays and standard VCFs cannot detect these, and PharmCAT's documentation advises against calling CYP2D6 from VCF at all. CYP2D6 diplotype and metabolizer status are never assigned from array or VCF data. Star allele assignments for other genes from consumer data are provisional, so always note this limitation, and confirm with a clinical pharmacogenetic test before any medication decision.

6. **Medications and an isolated ALT rise:** Before flagging an isolated ALT elevation, check MEDICATIONS.md, SUPPLEMENTS.md, recent strenuous exercise (see pitfall 11), and alcohol, and confirm on a repeat panel. For each candidate drug, report what NIH LiverTox and the product label actually say, including the LiverTox likelihood score. Do not turn that into a percentage risk or a class effect unless the source states one, and do not call an ALT rise "not hepatocellular" because a drug is suspected: ALT is a hepatocellular enzyme.

7. **Trends inside the reference range:** A steady change within the reference range (e.g., MCV 87 → 90 → 93 fL over 3 years) can matter even when each value is normal, but only if the change is real. Call it a trend only when the values come from comparable methods and the change exceeds the analyte's reference change value, computed with code from within-person biological variation (for example from the EFLM Biological Variation Database) and the lab's analytical variation. If the methods differ, say the values cannot be compared directly; otherwise, describe a smaller change as within expected variation.

8. **HFE genotype versus iron studies:** H63D alone is not a hemochromatosis genotype, so do not call it hemochromatosis risk. Genotypes other than C282Y homozygosity, including C282Y/H63D (linked to milder overload) and H63D/H63D, need proven iron overload before a hemochromatosis diagnosis. Never use a genotype to explain away a raised transferrin saturation: whatever the genotype, it is a finding for a clinician, and the usual next step is repeat fasting iron studies with ferritin. Report the value, whether the sample was fasting, and the ferritin, and add a question to DOCTOR_QS.md. A reassuring genotype does not rule out other causes of iron overload. Take thresholds from the current hemochromatosis guideline the clinician follows (for example EASL's or ACG's). A C282Y homozygous call from consumer data becomes a question in DOCTOR_QS.md about confirmatory testing and iron studies, whatever the iron studies show.

9. **Supplement form matters, in both directions:** Forms differ in dose per capsule, absorption, and evidence base (for example magnesium oxide vs. glycinate, or ubiquinone vs. ubiquinol for CoQ10), so state whether each mineral dose is elemental or compound weight. The evidence can also run against the marketing: folic acid is the only form of folate shown to prevent neural tube defects, and an MTHFR variant is not a reason to avoid it (CDC). Do not present any folate form as superior by default, and for anyone who could become pregnant, follow the current folic acid recommendation of the user's national public health authority.

10. **TMAO and choline forms:** Treat TMAO as a research biomarker. Feeding studies that compare TMAO after different choline forms measure the biomarker, not cardiovascular outcomes, so do not rank choline forms by cardiovascular risk, and do not claim an effect on outcomes unless an outcome trial shows one. For subjects with elevated ApoB or cardiovascular risk, raise the choline form as a question for a clinician and cite the studies you rely on.

11. **Exercise and enzyme panels:** Strenuous or unaccustomed exercise, resistance training especially, raises AST, ALT, CK, and LDH, and the rise can last a week or longer. Before reading an AST or ALT rise as liver injury, check the training log for the week before the draw and look for a CK result. Suggest repeating AST, ALT, and CK after at least a week without strenuous exercise, longer after unaccustomed heavy lifting. A muscle source usually raises AST more than ALT.

12. **eGFR, muscle, and creatine:** Creatinine-based eGFR can read low in people with high muscle mass, a high-protein diet, or creatine supplements, because these raise creatinine without changing kidney function. Before flagging a low eGFR, check SUPPLEMENTS.md and PROTOCOLS.md. When the number would change a decision, note that the current KDIGO CKD guideline recommends a combined creatinine and cystatin C estimate. An eGFR of 60 to 89 without other markers of kidney damage is not CKD on its own.
