---
schema_version: "0.4.0"
type: state
created: 2025-12-10T19:45:00-07:00
updated: 2025-12-10T19:45:00-07:00
tags: [genetics, variants, SNPs, pharmacogenomics, sample]
---

<!-- FICTIONAL DEMO DATA — Sam Rivera is not a real person. All genotypes below are invented for demo purposes. -->

# Genetic Profile — Clinically Significant Variants

## Platform Info
- **Service:** 23andMe
- **Test type:** Genotyping array
- **Chip/version:** Illumina GSA v5, ~630K SNPs
- **Genome build:** GRCh37/hg19
- **Strand orientation:** Plus (+) strand
- **Raw file:** integrations/raw/genetics/23andme_v5_sam_rivera_2025-12.txt (not included in this sample)
- **Results received:** 2025-12-02
- **Downloaded:** 2025-12-02
- **Total SNPs:** 631,842

---

## 1. Methylation & B-Vitamin Metabolism

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| rs1801133 | MTHFR | AG (plus strand) = 677CT | Heterozygous for the common C677T variant (c.665C>T); mildly reduced enzyme activity in laboratory studies | Research association only, with no established clinical action from this genotype alone; ACMG guidance (apply its current version) finds MTHFR genotyping of minimal clinical utility. Not a reason to avoid folic acid (CDC). If folate status matters, measure folate and homocysteine rather than relying on the genotype. |

## 2. Cardiovascular

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| rs429358 | APOE | TT | ε4-defining SNP; no ε4 allele present | See haplotype note below |
| rs7412 | APOE | CC | ε2-defining SNP; no ε2 allele present | See haplotype note below |
| rs1333049 | 9p21 (CDKN2B-AS1 region) | GC | One copy of the risk allele (C) | Common variant: computed from public reference-population allele frequencies, about half of people are heterozygous like Sam and about two-thirds to three-quarters carry at least one C allele (fewer in African-ancestry samples). Modest effect size for coronary artery disease; not a basis for changing a risk category on its own. |
| rs6025 | F5 (Factor V Leiden) | CC (plus strand; F5 is on the minus strand, so gene-strand GG) | Non-carrier: no Leiden allele (T on the plus strand). The GRCh37 reference base here is T, the Leiden allele itself, so this normal call is homozygous non-reference. | No inherited thrombophilia signal from this variant |

- **APOE consent:** asked before APOE was determined, Sam chose to receive the result (2025-12-10). It is a risk association, not a prediction.

<!--
APOE haplotype (determined from two SNPs):
- rs429358: TT
- rs7412: CC
- Haplotype: ε3/ε3 (most common; average lipid and Alzheimer's risk contribution)
-->

## 3. Inflammation & Immune Function

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 4. Detoxification (Phase I & II)

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 5. Nutrient Metabolism

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 6. Iron Metabolism

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 7. Pharmacogenomics

| Gene | Star Allele / Diplotype | Metabolizer Status | Clinical Implications |
|------|------------------------|-------------------|----------------------|
| CYP2C19 | *1/*17, provisional (rs12248560 CT: one *17 allele; the *2 and *3 sites were not reviewed) | Rapid Metabolizer (provisional; phenotype unverified) | Current CPIC guidelines (clinpgx.org) cover clopidogrel, proton pump inhibitors, and some SSRIs such as citalopram. If one of these is ever considered, ask the prescriber whether to confirm this call with clinical pharmacogenomic testing first. Not a reason to start, stop, or change a medication on its own. |
| SLCO1B1 | *1/*5, provisional (rs4149056 TC: one decreased-function allele; other defining SNPs not reviewed against PharmVar) | Decreased function (provisional) | The C allele is associated with reduced OATP1B1-mediated hepatic uptake of statins, higher statin exposure, and a higher risk of statin-associated muscle symptoms; the effect differs by statin (current CPIC statin guideline, clinpgx.org). Confirm with clinical pharmacogenomic testing; any statin choice or dose question goes to the prescriber. |

## 8. Connective Tissue & Musculoskeletal

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 9. Sleep & Circadian Rhythm

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 10. Athletic Performance & Recovery

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 11. Neurological & Cognitive

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

## 12. Longevity

| rsID | Gene | Genotype | Significance | Actionable Implications |
|------|------|----------|-------------|------------------------|
| | | | | |

<!-- Not yet extracted from raw file. -->

---

## Cross-Reference Summary

### Gene-Gene Interactions

<!-- Not yet analyzed. Run MASTER_ANALYSIS or RISK_ASSESSMENT to populate. -->

### Gene-Lab Concordances

<!-- Not yet analyzed. Run MASTER_ANALYSIS or RISK_ASSESSMENT to populate. -->

### Linked Supplements

<!-- Not yet analyzed. Run SUPPLEMENT_REVIEW to populate. -->

---

## Verification Log

### 2025-12-10 | full | manual check against the raw file (no model)
- **Blind:** no; checked by the person who entered the rows, the same day
- **Rows verified:** 7 of 7 populated rows, matched by exact rsID (rs1801133, rs429358, rs7412, rs1333049, rs6025, rs12248560, rs4149056)
- **Verbatim lines recorded:** yes, all 7 (rsID, chromosome, GRCh37 position, plus-strand genotype):

```
rs1801133 1 11856378 AG
rs429358 19 45411941 TT
rs7412 19 45412079 CC
rs1333049 9 22125503 GC
rs6025 1 169519049 CC
rs12248560 10 96521657 CT
rs4149056 12 21331549 TC
```

- **Discrepancies:** none
- **Unverifiable:** none at the row level. The star alleles rest on single defining SNPs (CYP2C19 on rs12248560, SLCO1B1 on rs4149056) and were not checked against PharmVar.
- **Clinical confirmation still needed:** the CYP2C19 and SLCO1B1 calls (clinical pharmacogenomic testing), and any variant before it informs a medical decision; this is a consumer genotyping array.
- **Next verification due:** FACT_AUDIT foundation mode before the first MASTER_ANALYSIS, ideally with a different model; then an annual re-interpretation
