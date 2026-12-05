---
schema_version: "0.4.0"
type: state
created:    # YYYY-MM-DDTHH:MM:SS±HH:MM
updated:    # YYYY-MM-DDTHH:MM:SS±HH:MM
tags: [genetics, variants, SNPs, pharmacogenomics]
---

# Genetic Profile — Clinically Significant Variants

<!--
HOW TO USE THIS FILE:
This file consolidates every clinically significant genetic variant from your raw data into
a structured, AI-readable format. It's the genetic counterpart to LABS_HISTORY.md — together,
they enable cross-referencing that produces genuinely personalized health insights.

BUILDING THIS FILE:
1. Get your raw genetic data file (see integrations/genetics/README.md for export instructions)
2. Give the raw file to an LLM with the analysis prompt below
3. Structure the results into the sections in this file
4. For every rsID you enter, record the VERBATIM line from the raw file (in the row's
   Actionable Implications cell or the Verification Log below). This single habit turns
   every future audit into a lookup instead of a re-parse of a 600K-line file.
5. Before treating this file as analysis-grade, run the FACT_AUDIT skill's foundation mode,
   ideally with a different model than the one that populated it. A single misread genotype
   here propagates into every downstream analysis while looking perfectly coherent.

AI ANALYSIS PROMPT:
"Analyze this raw genetic data file. First state the genome build, strand convention, and
test method, taken from the file header or the platform's documentation; do not assume them.
Before you determine or report APOE (Alzheimer disease risk) or any high-penetrance disease
gene (for example BRCA1 and BRCA2, or a gene on the current ACMG secondary findings list),
ask whether I want to know it and say briefly what it can mean. If I decline, record it as
'not reviewed at the user's request' and leave it out of everything else you write. If I
accept, present the result as a risk association, not a prediction, and add a question for a
clinician or genetic counselor. For each section below, query the relevant variants, report
the genotype exactly as the file shows it, and say what the evidence shows, with an evidence
grade. Label candidate-gene findings (such as MTHFR, COMT, VDR, and IL6) as research
associations with no established clinical action. Treat any rare variant call, and any call
in a gene on the current ACMG secondary findings list, as UNCONFIRMED: do not interpret risk
from it, add a question about confirmatory clinical-grade testing, and never tell me I carry
a rare pathogenic variant on the basis of this file alone. The common HFE variants (C282Y
and H63D) are the exception: report them, read them together, and if I am C282Y homozygous,
add a question about confirmatory testing and iron studies. Mark every pharmacogenomic call
provisional, do not assign a CYP2D6 diplotype or metabolizer status from this file, and
phrase each drug-gene pair as a question for the prescriber. In the Genotype
column, write the file's genotype and, where it differs, the gene-strand name, for example
'AA (plus strand) = 677TT'. For every variant found, include the verbatim line from the raw
file. Before calling any genotype's zygosity or clinical meaning, state which allele is
reference and which is alternate at that position; gene-based names (C677T, Val158Met, c.
notation) follow the gene's own strand, so translate them before comparing. If you cannot
confirm reference vs alternate, or the SNP is A/T or C/G and the strand is undocumented, mark
the call 'unverified' rather than interpreting it. If an rsID is not found, also search by
position and by merged or platform-specific IDs before recording it. Record a failed call
('--', '0', or './.') as 'no call', and a variant the file does not contain as 'not
genotyped'. Never recommend a supplement, a supplement form, a dose, or a medication change
from a genotype alone."

IMPORTANT NOTES:
- Consumer genotyping arrays test a few hundred thousand chosen positions, not your full
  genome, and the number varies by platform and version. Some services now use low-pass
  sequencing with imputation, where most genotypes are statistical estimates from a
  reference panel: usually reliable for common variants, unreliable for rare ones.
- Keep three states apart: a called genotype; a no call (tested but failed: '--' in 23andMe
  files, '0' in AncestryDNA files, './.' in a VCF); and not genotyped (the file does not
  contain the position). Neither of the last two carries an interpretation. In a plain VCF,
  a missing position is unknown unless coverage data shows it was callable.
- Always note the platform, chip version, test method, genome build (GRCh37 or GRCh38), and
  strand convention, from the file or the platform's documentation.
- Genomic coordinates (VCF records, dbSNP positions) are on the plus strand. Gene-based names
  follow the gene's strand: MTHFR lies on the minus strand, so 677TT appears as AA in a
  plus-strand file. Reference does not mean normal: at rs6025 (Factor V Leiden) the GRCh37
  reference base is the Leiden allele itself.
- An rsID is a lookup key, not an identity. rsIDs get merged, one rsID can cover several
  alternate alleles, and a test may report a nearby proxy instead of the exact variant.
  Record build, chromosome, position, and alleles alongside it.
- Variants identified by consumer platforms should be confirmed by clinical testing before
  making medical decisions. Treat any rare variant call, and any call in a gene on the
  current ACMG secondary findings list, as UNCONFIRMED: do not interpret risk from it, add a
  question to DOCTOR_QS.md about confirmatory clinical-grade testing, and never tell the user
  they carry a rare pathogenic variant on array data alone. Array calls of rare variants are
  often false positives: for variants rarer than 0.001%, sequencing confirmed only about 16%
  of array calls (Weedon et al., BMJ 2021), and 40% of consumer raw-data variants sent for
  clinical confirmation were false positives (Tandy-Connor et al., Genet Med 2018).
- HFE is the exception to that rule and to the ask-first rule below. Arrays genotype the
  common HFE variants (C282Y and H63D) reliably, and HFE is on the ACMG list only for C282Y
  homozygotes. Report them under the HFE rule in the Cross-Reference Summary, and turn a
  C282Y homozygous result into a question about confirmatory testing and iron studies.
- Ask before serious results. Before determining or reporting APOE (Alzheimer disease risk)
  or any high-penetrance disease gene (for example BRCA1 and BRCA2, or a gene on the current
  ACMG secondary findings list), ask whether the user wants to know it and say briefly what
  it can mean. If they decline, record it in this file as "not reviewed at the user's
  request" and leave it out of every report. If they accept, present it as a risk
  association, not a prediction, and add a question for a clinician or genetic counselor.
- Star alleles and gene deletions called from consumer data are provisional. Check every
  defining variant against current PharmVar (pharmvar.org) definitions, which are revised
  over time, and record the PharmVar version used. Arrays miss copy-number changes and
  hybrid alleles, so they cannot reliably call CYP2D6 *5 (a whole-gene deletion),
  duplications, or hybrids such as *13 and *68, or the GSTM1 and GSTT1 whole-gene deletions
  (null genotypes). A consumer result is never a reason to start, stop, or change a
  medication or dose: it needs confirmation by clinical pharmacogenomic testing, including
  copy-number analysis for CYP2D6, and the decision belongs to the prescriber. Never assign
  a CYP2D6 diplotype or metabolizer status from array or VCF data: record the CYP2D6
  variants detected and mark the status as needing a clinical test. Present each drug-gene
  pair as a question for the prescriber, citing the current CPIC guideline (clinpgx.org) or
  the FDA Table of Pharmacogenetic Associations.
- Single-SNP "nutrigenomic" links (MTHFR, COMT, VDR, PEMT, and similar) are research
  associations with no established clinical action, not instructions. Never stack them into
  pathway models or use them as the basis for a supplement, a dose, or a change in risk
  category, and prefer the measured biomarker (homocysteine, folate, 25-hydroxyvitamin D).
  Clinical significance comes from expert-curated sources (ClinGen, ClinVar expert-panel
  classifications, CPIC, and ACMG statements) in their current versions.
- Coherence is not correctness. An interpretation that reads consistently across this file
  can still rest on one misread call. The Verification Log below is what separates
  "entered" from "verified" — treat unverified rows as provisional.
-->

## Platform Info
- **Service:**           <!-- 23andMe, AncestryDNA, MyHeritage, a sequencing service, a clinical panel, etc. -->
- **Test type:**         <!-- Genotyping array; low-pass sequencing with imputation; whole genome (WGS) or exome (WES) sequencing; clinical panel -->
- **Chip/version:**      <!-- e.g., Illumina GSA v5, or the sequencing depth, such as 30x -->
- **Genome build:**      <!-- GRCh37/hg19 or GRCh38/hg38, from the file header -->
- **Strand orientation:** <!-- From the file header or the platform's documentation, never assumed. 23andMe and AncestryDNA state the plus (+) strand of GRCh37 -->
- **Raw file:**          <!-- integrations/raw/genetics/[filename] -->
- **Downloaded:**        <!-- YYYY-MM-DD. Platforms change formats, owners, and policies, so keep the file and its date -->
- **Total SNPs:**        <!-- e.g., 632,295 -->

---

## 1. Methylation & B-Vitamin Metabolism

<!-- Key genes: MTHFR, COMT, MTR, MTRR, CBS, BHMT, PEMT, MAO-A -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!--
Example (the file's genotype first, then the gene-strand name where it differs):
| rs1801133 | MTHFR | AA (plus strand) = 677TT | Homozygous for the common C677T variant (c.665C>T); associated with higher homocysteine when folate intake is low | Research association only; no guideline-supported action. Not a reason to avoid folic acid (CDC). If folate status matters, measure homocysteine and folate. Verbatim: rs1801133 1 11856378 AA |
| rs4680 | COMT | AG (Val/Met) | Heterozygous Val158Met; intermediate enzyme activity in laboratory studies | Research association only; no guideline-supported action. |
-->

## 2. Cardiovascular

<!-- Key genes: APOE, APOB, PCSK9, LPA, MTHFR, ACE, AGT, NOS3, FV Leiden, FII -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!--
APOE: ask first. APOE ε4 is associated with a higher risk of Alzheimer disease, and the size
of that risk differs across populations. Before determining or reporting APOE, ask whether
the user wants to know it, say briefly what it can mean, and mention that the Alzheimer's
Association recommends genetic counseling before APOE testing. If they decline, record
"APOE: not reviewed at the user's request" in this section and leave APOE out of every
report. If they accept, present the result as a risk association, not a prediction or a
diagnosis, and add a question for a clinician or genetic counselor to DOCTOR_QS.md.

APOE haplotype (determined from two SNPs, only after the user has agreed):
- rs429358 (APOE ε4 defining): [genotype]
- rs7412 (APOE ε2 defining): [genotype]
- Haplotype: [e.g., ε3/ε3, ε3/ε4, etc.]
-->

## 3. Inflammation & Immune Function

<!-- Key genes: IL6, IL10, TNF-α, IL1B, TLR4, HLA, CRP -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 4. Detoxification (Phase I & II)

<!-- Key genes: GSTP1, GSTM1, GSTT1, SOD2, CAT, NQO1, NAT2, CYP1A2. GSTM1 and GSTT1 null
     genotypes are whole-gene deletions that arrays cannot reliably call (see the notes at
     the top of this file). -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 5. Nutrient Metabolism

<!-- Key genes: FADS1, FADS2, BCMO1, VDR, FUT2, SLC23A1, TCN2 -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 6. Iron Metabolism

<!-- Key genes: HFE (H63D, C282Y), TF, TMPRSS6 -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 7. Pharmacogenomics

<!-- Key genes: CYP2D6, CYP2C19, CYP2C9, CYP3A4, DPYD, SLCO1B1, VKORC1, UGT1A1 -->
<!-- Star alleles follow current PharmVar definitions; record the version or calling tool used.
     Phenotypes and drug recommendations follow the current CPIC guideline for each gene and
     drug (clinpgx.org, formerly PharmGKB), the FDA Table of Pharmacogenetic Associations, and
     the FDA-approved drug label. Results from
     consumer data are preliminary: confirm them with a clinical pharmacogenetic test, and
     never change a medication or dose because of them. -->

| Gene | Star Allele / Diplotype | Metabolizer Status | Clinical Implications |
|------|------------------------|-------------------|----------------------|
| | | | |

<!--
Example:
| CYP2D6 | Not assigned (rs3892097, the *4-defining variant, heterozygous) | Not assigned: needs clinical testing with copy-number analysis | CPIC guidelines cover codeine, tramadol, tamoxifen, and several antidepressants. Arrays cannot see CYP2D6 deletions, duplications, or hybrid alleles, so the status is unknown. Ask the prescriber about clinical CYP2D6 testing before any of these is prescribed. |
| CYP2C19 | *1/*1 (provisional) | Normal Metabolizer (provisional) | CPIC guidelines cover clopidogrel, PPIs, and some SSRIs. An array tests a few defining variants, so *1 means none was detected, not that none is present. |
-->

## 8. Connective Tissue & Musculoskeletal

<!-- Key genes: COL1A1, COL5A1, ELN, MMP1, MMP3, GDF5, TNC -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 9. Sleep & Circadian Rhythm

<!-- Key genes: CLOCK, CRY1, CRY2, PER2, PER3, ADORA2A, ADA -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 10. Athletic Performance & Recovery

<!-- Key genes: ACTN3, ACE, PPARGC1A, COL5A1, IL6 (recovery) -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 11. Neurological & Cognitive

<!-- Key genes: BDNF, KIBRA, APOE (Alzheimer disease risk; only with the user's consent, see Section 2), COMT (cognitive), DRD2, SLC6A4, OXTR -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

## 12. Longevity

<!-- Key genes: FOXO3, TERT, CETP, APOE (longevity association; only with the user's consent, see Section 2) -->

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

---

## Cross-Reference Summary

<!--
After populating the sections above, use this section to document gene-gene interactions
and gene-lab concordances. This is where the real value emerges.

GENE-GENE INTERACTIONS:
Document combinations whose meaning depends on more than one variant, with the evidence for
each. Example: HFE C282Y and H63D must be read together. C282Y homozygosity carries the main
risk of iron overload. One copy of each (compound heterozygosity) carries a low risk, usually
of milder overload, and H63D alone is not a hemochromatosis genotype (EASL 2022, NIDDK). Any
genotype other than C282Y homozygosity needs proven iron overload before hemochromatosis can
be diagnosed. Do not stack common candidate-gene variants (such as MTHFR, COMT, and PEMT)
into pathway models; each is a research association with no established clinical action.

GENE-LAB CONCORDANCES:
Document where your lab values confirm or contradict genetic predictions. The measured value
outranks the genotype. Example: an LPA variant associated with high Lp(a), such as
rs10455872, predicts an elevated level; a measured Lp(a) confirms or overrides it.
Contradictions are findings too, so record them.
-->

### Gene-Gene Interactions

### Gene-Lab Concordances

### Linked Supplements
<!-- Which supplements in your stack cite a genetic rationale, and how strong is it? -->
<!-- Reference specific variants, give each rationale an evidence grade, and link to SUPPLEMENTS.md -->

---

## Verification Log

<!--
This log is what separates "entered" from "verified." FACT_AUDIT's foundation mode appends
entries here; manual verification passes should too. Rows without a covering log entry are
provisional.

ENTRY TEMPLATE — one per verification pass:

### YYYY-MM-DD | [full | flagged rows + sample] | [method and model, e.g., "FACT_AUDIT foundation mode, (model name)"]
- **Blind:** [yes, fresh session / no, with reason]
- **Rows verified:** N of M populated rows (list rsIDs re-derived from the raw file this pass)
- **Verbatim lines recorded:** [yes / added for: list]
- **Discrepancies:** [none | per row: rsID, recorded value vs raw-file value, resolution and date]
- **Unverifiable:** [rows whose rsID is absent from the raw file, or whose ref/alt allele could not be confirmed]
- **Clinical confirmation still needed:** [variants that should be confirmed by clinical-grade testing before informing decisions]
- **Next verification due:** [date or trigger, e.g., "after next raw-file import" / "annual re-interpretation"]
-->
