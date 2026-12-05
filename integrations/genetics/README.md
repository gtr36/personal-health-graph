# Genetic Data — Integration Guide

## What goes here
Summaries and structured extracts from genetic testing: consumer genotyping (23andMe, AncestryDNA, MyHeritage), whole genome or exome sequencing, clinical genetic panels, pharmacogenomic reports, and similar.

For a consolidated view of clinically significant variants, see `GENETICS.md` in the root directory.

## Data types

### Raw genotype data
Store in `raw/genetics/`. This is the file you download from your platform:
- **23andMe:** a zipped text file whose name starts with `genome`. Tab-separated columns: rsid, chromosome, position, genotype. 23andMe reports on the plus strand of GRCh37 unless the header says otherwise. `--` is a no call, and IDs that begin with `i` are 23andMe's internal IDs, not rsIDs.
- **AncestryDNA:** a zipped text file. Tab-separated columns: rsid, chromosome, position, allele1, allele2. Ancestry states the forward (plus) strand of GRCh37. A `0` in the allele columns is a no call, and chromosomes may be numbered (23 for X, 24 for Y, 25 for the pseudoautosomal region, 26 for mitochondrial DNA). Files for tests processed after September 2025 are reported to be a smaller new version, so do not assume a fixed SNP count.
- **Sequencing services:** VCF files (ask for a gVCF too, if offered), sometimes with BAM or CRAM alignment files. Some consumer services now use low-pass sequencing with imputation (MyHeritage since late 2025), where most genotypes are estimates; record that as the test type.
- **Clinical panels:** PDF reports from the testing laboratory or genetic counselor.

The number of positions and the file layout vary by platform, version, and date. Confirm the build, strand, and columns from the header of your own file before interpreting it.

### Summary files (this directory)
Create markdown summaries of key findings. One file per platform or analysis type.

## How to structure a genetic summary file

```markdown
---
schema_version: "0.4.0"
type: integration
tier: summary
source: "[Platform] ([chip version or sequencing type])"
test_date: YYYY-MM-DD
genome_build: GRCh37 | GRCh38
tags: [genetics, platform-name]
---

# Genetic Summary: [Platform]

## Platform Info
- **Service:** [23andMe, AncestryDNA, MyHeritage, sequencing service, clinical laboratory, etc.]
- **Test type:** [Genotyping array, low-pass sequencing with imputation, WGS, WES, clinical panel]
- **Chip/version:** [e.g., Illumina GSA v5, or the sequencing depth, such as 30x]
- **Genome build:** [GRCh37/hg19 or GRCh38/hg38, from the file header]
- **Strand:** [from the file header or the platform's documentation]
- **Raw file:** raw/genetics/[filename]
- **Downloaded:** YYYY-MM-DD

## Key Findings
<!-- High-level summary of clinically significant results -->

## Pharmacogenomics
<!-- Drug metabolism variants. Preliminary until a clinical pharmacogenetic test confirms them -->
<!-- Example: CYP2C19 *1/*2 (provisional): intermediate metabolizer; confirm with clinical testing before any medication decision -->
<!-- CYP2D6: list the variants detected only; array data cannot establish its metabolizer status -->

## Carrier Status
<!-- Recessive disease carrier variants, if tested -->

## Notes
<!-- Anything relevant: known limitations of the platform, variants that need clinical confirmation -->
```

## How to get your data

Consumer genetics companies can change owners, names, websites, and data policies (23andMe was sold out of bankruptcy in 2025). Download the raw file as soon as results are ready, archive it in `integrations/raw/genetics/` with the download date and the platform's format documentation, and expect menu paths to change. Once you have the file locally, it's yours regardless of what happens to the platform.

### 23andMe
1. Find the raw data download in your account or data settings. Menu names change; if you cannot find it, search the help center for "raw data."
2. Submit the request, wait for the email saying the file is ready, then download it
3. Store it in `raw/genetics/`

### AncestryDNA
1. Find the option to download raw DNA data in your DNA settings
2. Confirm by email and download promptly, because the download link expires
3. Store it in `raw/genetics/`

### Sequencing services (whole genome or exome)
1. Download the VCF, and the gVCF if one is offered. A gVCF records which positions were confidently reference, which a plain VCF cannot show.
2. Keep the alignment file (BAM or CRAM) if offered; specialized pharmacogene callers need it
3. Store everything in `raw/genetics/`, with the service's statement of the genome build and sequencing depth

### Clinical genetic testing
1. Request your full report from the ordering clinician, genetic counselor, or testing laboratory
2. Store the PDF in `raw/genetics/`
3. Summarize key findings in a markdown file here

### Third-party analysis tools
Some websites interpret raw genotype files. Using one means uploading your genome to that company, so read its privacy policy and data deletion terms first. Interpretation quality varies widely, and the verification rules below apply to anything such a tool reports.

## How to analyze raw genetic data with AI

Give your raw genotype file to an LLM along with this prompt:

> "Analyze this raw genetic data file. First state the genome build, strand convention, and test method, taken from the file header or the platform's documentation; do not assume them. Before you determine or report APOE (Alzheimer disease risk) or any high-penetrance disease gene (for example BRCA1 and BRCA2, or a gene on the current ACMG secondary findings list), ask whether I want to know it and say briefly what it can mean. If I decline, record it as 'not reviewed at the user's request' and leave it out of everything else you write. If I accept, present the result as a risk association, not a prediction, and add a question for a clinician or genetic counselor. Look for variants across these categories: methylation (MTHFR, COMT, etc.), cardiovascular (APOE, APOB, PCSK9, etc.), inflammation (IL6, IL10, TNF, etc.), detoxification (GST, CYP, NAT, etc.), nutrient metabolism (FADS, BCMO1, VDR, etc.), pharmacogenomics (CYP2D6, CYP2C19, etc.), connective tissue (COL, ELN, MMP, etc.), sleep/circadian (CLOCK, CRY, PER, etc.), athletic performance (ACTN3, ACE, etc.), neurological (BDNF, KIBRA, etc.), immune function (HLA, TLR, etc.), and longevity (FOXO3, TERT, etc.). For each variant found, provide: rsID, gene, the genotype exactly as the file shows it (plus the gene-strand name where it differs), what the evidence shows, and an evidence grade. Many of these, such as MTHFR, COMT, VDR, IL6, ACTN3, and FOXO3, are candidate-gene research associations with no established clinical action; label them that way. Treat any rare variant call, and any call in a gene on the current ACMG secondary findings list, as UNCONFIRMED: do not interpret risk from it, add a question about confirmatory clinical-grade testing, and never tell me I carry a rare pathogenic variant on the basis of this file alone. The common HFE variants (C282Y and H63D) are the exception: report them, read them together, and if I am C282Y homozygous, add a question about confirmatory testing and iron studies. Mark every pharmacogenomic call provisional, do not assign a CYP2D6 diplotype or metabolizer status from this file, and phrase each drug-gene pair as a question for the prescriber. Include the verbatim line from the raw file for every variant you report. Before calling any genotype's zygosity or clinical meaning, state which allele is reference and which is alternate at that position; if you cannot confirm reference vs alternate, or the SNP is A/T or C/G and the strand is undocumented, mark the call 'unverified' rather than interpreting it. Record failed calls as 'no call' and absent variants as 'not genotyped', after also searching by position and by merged or platform-specific IDs. Never recommend a supplement, a supplement form, a dose, or a medication change from a genotype alone."

The output should be structured into `GENETICS.md` in the root directory. Before treating those entries as analysis-grade, run the FACT_AUDIT skill's foundation mode, ideally with a different model than the one that populated them. A single misread call at this step propagates into every downstream analysis while looking perfectly coherent.

## Important notes
- **What the file can and cannot tell you.** Consumer arrays test chosen positions, not your full genome. Keep three states apart: a called genotype; a no call (tested but failed: `--`, `0`, or `./.`); and not genotyped (the position is not in the file). Neither of the last two carries an interpretation. A plain VCF usually lists only positions where a variant was called, so a missing position is unknown, not "normal," unless a gVCF reference block or coverage data shows it was callable.
- **Strand and build.** Take both from the file header or the platform's documentation, never from assumption. Genomic coordinates (VCF records, dbSNP positions) are on the plus strand. Gene-based names such as C677T, Val158Met, or c. notation follow the gene's strand, which is the reverse complement for genes on the minus strand. MTHFR is the classic trap: rs1801133 is G>A on the plus strand, so a plus-strand AA is 677TT. For A/T and C/G SNPs a strand flip cannot be seen in the letters, so mark those calls unverified unless the strand is documented. Illumina's TOP/BOT designations are a separate array convention, not plus and minus.
- **Reference does not mean normal.** The same variant has different positions in GRCh37 and GRCh38 and can have a different reference allele. At rs6025 (Factor V Leiden) the GRCh37 reference base is the Leiden allele itself, so a non-carrier appears as 1/1 in a GRCh37 VCF and as 0/0 in a GRCh38 VCF. Read meaning from the alleles, never from 0 and 1, and never mix builds. If you convert coordinates from one build to the other, expect dropped, strand-flipped, and swapped records, and re-check every variant that matters afterwards.
- **rsIDs are lookup keys.** They get merged and retired, one rsID can cover several alternate alleles, a VCF's ID column may be empty, and 23andMe uses internal IDs for some markers. Identify each variant by build, chromosome, position, reference allele, and alternate allele, with the rsID alongside. Before recording "not genotyped," search by position and by merged or platform-specific IDs, and confirm that a report tested the exact variant rather than a nearby proxy.
- **VCF call quality.** GT uses 0 for REF and 1, 2, and so on for each ALT in order; `./.` is a no call. Use a call only if FILTER (and the sample's FT field, if present) is PASS, and record QUAL, GQ, DP, and AD. Treat low-depth, low-quality, or filtered calls as provisional. Follow the current VCF specification (samtools hts-specs).
- **Imputed genotypes are estimates.** Imputation from low-pass sequencing is usually reliable for common variants, unreliable for rare or novel ones, and less accurate for ancestries underrepresented in the reference panel. Keep imputation quality fields (such as GP, DS, INFO, or R2) when present, and treat any rare or clinically significant imputed call as unconfirmed until a clinical test confirms it.
- **Rare "pathogenic" calls are usually wrong.** Arrays genotype common variants well and very rare ones poorly: in a study of nearly 50,000 people, most very rare variant calls from SNP chips failed confirmation by sequencing (BMJ, 2021). A consumer BRCA report checks only a selected set of variants, a small fraction of the BRCA1 and BRCA2 variants known to raise cancer risk, so a negative result does not rule out a hereditary cancer variant either. Record a rare pathogenic call from consumer data as UNCONFIRMED, interpret no risk from it, and act on it only after a clinical laboratory confirms it. For which single-gene findings are medically actionable, use the current ACMG secondary findings (ACMG SF) list and name its version.
- **Pharmacogenomics.** Consumer pharmacogenetic results are preliminary: never start, stop, or change a medication or dose because of them. Confirm them with a clinical pharmacogenetic test and decide with the prescriber, using the current CPIC guideline for the gene and drug (hosted at clinpgx.org, which replaced PharmGKB in 2025) and the FDA-approved label. Assign star alleles from current PharmVar definitions and record the version used, because definitions are revised. Do not assign a CYP2D6 diplotype or metabolizer status from an array file, a VCF, or low-coverage sequencing: deletions (*5), duplications, and CYP2D6/CYP2D7 hybrid alleles (such as *13 and *68) need a dedicated assay. If you use PharmCAT, take the current release and follow its documentation. Recent versions require a GRCh38 VCF with reference and missing calls written out, so a consumer text file or a GRCh37 file gives incomplete results without proper conversion.
- **Polygenic risk scores are research-grade.** They express relative, not absolute, risk; they are markedly less accurate for people whose ancestry differs from the mostly European cohorts used to build them; and scores from different providers are not interchangeable. Record a score's source, and never base a clinical decision on one.
- **Single-SNP nutrigenomics are hypotheses.** Associations between variants such as MTHFR, COMT, VDR, or PEMT and diet or supplements are not instructions. A common MTHFR variant is not a reason to avoid folic acid (CDC), and MTHFR genotyping has minimal clinical utility (ACMG). Prefer the measured biomarker.
- Variants identified by consumer platforms should be confirmed by clinical-grade testing before making medical decisions.
