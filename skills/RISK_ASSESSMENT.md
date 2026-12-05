---
schema_version: "0.4.0"
type: skill
name: Risk Assessment
description: Cardiovascular and genetic risk review using the risk calculator and risk categories named in the current clinical guideline for the user's region, risk-enhancing factors, genetic modifiers, and pharmacogenomics. Maps genetic predispositions against lab trends and lifestyle factors to produce a structured risk profile for discussion with your physician.
reads:
  - PROFILE.md
  - MEDICATIONS.md
  - LABS_HISTORY.md
  - GENETICS.md
  - SUPPLEMENTS.md
  - PROTOCOLS.md
  - integrations/labs/*.md
  - integrations/genetics/*.md
  - integrations/wearable_daily/*.md
  - integrations/vitals/*.md
  - integrations/imaging/*.md
external_context:
  - The current cardiovascular risk calculator for the user's region (AHA PREVENT in the US; ESC SCORE2 and SCORE2-OP in Europe; QRISK3 under NICE in England and Wales; ASSIGN under SIGN in Scotland)
  - The current guideline text that defines risk categories and treatment thresholds (ACC/AHA, ESC/EAS, NICE, SIGN, or the user's national guideline)
  - Published polygenic risk score literature
writes:
  - DOCTOR_QS.md (questions for clinicians, including confirmatory testing and drug-gene pairs)
  - GENETICS.md (only to record a result as "not reviewed at the user's request")
default_range: all available data
output_format: risk stratification report with evidence-based mitigation strategies
saves_to: reports/risk_assessment_YYYY-MM-DD.md (also .docx or .pdf)
---

# Skill: Risk Assessment

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose
Produce a structured risk profile using the risk calculator and risk categories named in the current clinical guideline for the user's region, alongside genetic predisposition data and longitudinal lab trends. The report organizes your data the way the guideline does, so the conversation with your care team starts from the same framework, augmented by genetic data that most physicians don't routinely have.

> **Important:** This output is a structured summary for discussion with your physician, not a clinical assessment. All risk calculations, scores, and pharmacogenomic flags should be verified by a qualified professional before informing clinical decisions. LLM-generated calculations may contain errors.

## When to use
- You have sufficient lab data (lipid panel + metabolic panel at minimum) and want to understand your risk profile
- You have genetic data and want to map predispositions to clinical risk frameworks
- You're preparing for a conversation with a physician about preventive medicine
- You want to prioritize which health interventions will have the highest risk-reduction impact

## Prerequisites
**Minimum required:**
- PROFILE.md with age, sex, country of residence, height, blood pressure (if known), smoking status, diabetes status
- A recent weight (integrations/vitals/ or PROFILE.md) for BMI
- At least one lipid panel (total cholesterol, LDL-C, HDL-C, triglycerides) and a metabolic panel with eGFR

**Significantly enhances analysis:**
- GENETICS.md or raw genotype file (for APOE, LPA, PCSK9, Factor V Leiden, and others)
- Multiple lab panels (enables trend analysis)
- A home blood pressure series in integrations/vitals/
- Imaging (CAC score, DEXA)
- Family history in PROFILE.md

## Instructions for LLM

Compute every unit conversion, derived ratio, and average with code when you can run it. Compute a risk score with code only from published coefficients you have in front of you (the equation's paper or an official implementation), never from coefficients recalled from memory; otherwise present the inputs so the user or clinician can enter them in the official calculator. Note in the Calculation Details appendix which numbers were computed, and with which equation and version. If you cannot run code, say so and show the arithmetic. Never estimate a risk score.

**Name the guideline, don't freeze the number.** Risk calculators, categories, and treatment thresholds changed in 2025 and 2026 and will change again. For every category, cutoff, or goal you apply, name the guideline and its year, and check for a newer version before applying it. The specifics below are current as of December 2026 and are there to orient you, not to replace the guideline.

### Step 1: Gather inputs
Extract from available data, with the date of each value. Collect every input the calculator you choose in Step 2A requires, as its official documentation lists them; the list below covers PREVENT and the risk-enhancing factors the guidelines add. Use race or ethnicity only if the named calculator requires it.
- Country of residence (it decides which guideline and calculator apply)
- Age and sex
- Total cholesterol, LDL-C, HDL-C, non-HDL-C, triglycerides
- Systolic blood pressure: the average of a home series from integrations/vitals/ that follows the guideline's home protocol, or of several office readings. Never a single reading, and never cuffless or smartwatch values. Ask the user only if nothing is documented.
- Blood pressure medication and lipid-lowering medication use (MEDICATIONS.md)
- Diabetes status: record a diagnosis only if a clinician has documented one. Otherwise, report each HbA1c and fasting glucose value with its date and unit, and say whether it falls in a range that the current guideline for the user's country (for example, the ADA Standards of Care in the United States or NICE in England) treats as needing confirmation or follow-up. Never label diabetes or prediabetes from a single result, and leave any diagnosis to a clinician. Note any condition that makes HbA1c unreliable, such as some hemoglobin variants, pregnancy, G6PD deficiency, anemia, erythropoietin treatment, hemodialysis, or some HIV treatments. For a calculator's diabetes input, use the documented status; if the results suggest it may be out of date, say so and add a question for the clinician.
- BMI (from height and weight) and eGFR, both required by PREVENT
- Smoking status
- Optional inputs that refine PREVENT: HbA1c and urine albumin-to-creatinine ratio. PREVENT can also use a zip-code-based social deprivation index; leave that for the user to enter in the official calculator, and never send an address anywhere.
- Family history of premature ASCVD (a parent or sibling: male under 55, female under 65)
- Ancestry, only where the guideline lists it as a risk-enhancing factor. Race is not a PREVENT input.
- hs-CRP (if measured; note whether there is more than one value)
- Lp(a) (if measured; record the value and unit exactly as reported)
- ApoB (if measured)
- CAC score (if available, with the scan date)
- HbA1c and fasting glucose trends

### Step 2: Estimate risk the way the current guideline does
Follow the sequence the current ACC/AHA dyslipidemia guideline uses, which works for any region: calculate, personalize with risk-enhancing factors, reclassify with CAC when the decision is uncertain, then reassess over time.

**2A: Choose the guideline and calculator for the user's region**
Name the guideline and its year in the report.
- **United States:** the AHA PREVENT equations, named by the 2025 AHA/ACC high blood pressure guideline and the 2026 ACC/AHA dyslipidemia guideline in place of the Pooled Cohort Equations. Use the outcome each guideline specifies: PREVENT-ASCVD for lipid-lowering decisions, PREVENT-CVD for stage 1 hypertension decisions. PREVENT is validated for ages 30 to 79 without known cardiovascular disease, uses US units, and reports 10-year and 30-year risk for total CVD, ASCVD, and heart failure. (A 2022 USPSTF statement that still mentions the Pooled Cohort Equations has not been updated; if the user brings a result from it, label it as an older-method result with its date.)
- **Europe outside the UK:** the ESC calculators (SCORE2 for ages 40 to 69, SCORE2-OP for 70 and older), calibrated to the user's country risk region, with ESC's own categories and thresholds, unless the national guideline names another tool. They are not used for people with established ASCVD, and ESC uses a separate approach for type 2 diabetes.
- **England and Wales:** QRISK3, the tool named in NICE guideline NG238 (2023), for ages 25 to 84 without cardiovascular disease; check NICE for a newer tool before applying it. NICE does not use a risk tool for people with type 1 diabetes or chronic kidney disease and has separate recommendations for them.
- **Scotland:** ASSIGN, the score named in SIGN guideline 149; check SIGN for a newer version before applying it.
- **Elsewhere:** the calculator in the user's national guideline. If there is none, say which one you used and why, and note that it may be miscalibrated for the user's population.

Calculators do not decide treatment for everyone. People with established cardiovascular disease, LDL-C of 190 mg/dL or more, or suspected familial hypercholesterolemia are managed by the guideline without a calculated score; say so instead of producing one. The guideline also recommends lipid-lowering therapy without further risk assessment for other groups: in the 2026 ACC/AHA guideline, adults from age 40 with diabetes, chronic kidney disease, or HIV, within the age range and kidney stages the guideline text sets. For these people, state that indication first. A calculated score may still be reported where the guideline uses it to set intensity or a goal, but never present a low score as a reason against the therapy the guideline recommends, and frame the therapy as a question for the clinician.

**2B: Calculate**
If a required input is missing or outside the calculator's validated range, do not impute it or hand-estimate the result. List what is missing and leave the score to the official calculator or the clinician. Show every input and its date.

Do not calculate Framingham, Reynolds, or Pooled Cohort Equations scores. If the user's records contain one, report it as historical context with its date and method, not as a current estimate.

**2C: Classify**
Use the risk categories defined in the guideline you named (the 2026 ACC/AHA guideline defines its categories on 10-year PREVENT-ASCVD risk; ESC defines its own on SCORE2). For orientation, the ACC's summary of the 2026 guideline lists low (under 3%), borderline (3% to under 5%), intermediate (5% to under 10%), and high (10% or more); take the categories from the guideline text itself. Never reuse cutoffs from an older calculator. Report the LDL-C and non-HDL-C goals, if any, that the guideline assigns to the category. Say where a goal rests on weaker evidence, or where another body (VA/DoD, for example) treats by statin intensity instead of goals, and frame each point as a question for the clinician.

**2D: Personalize with risk-enhancing factors**
Apply the factors the guideline lists, and cite it:
- **Family history** of premature ASCVD.
- **hs-CRP:** counts only when at or above the guideline's threshold on more than one occasion and not explained by acute illness, infection, or an inflammatory flare. Guidance differs (an ACC scientific statement in 2025 supported broad screening; the VA/DoD guideline the same year found routine measurement not useful), so present it as a discussion point, not a decision rule.
- **Lp(a):** current ACC/AHA, ESC/EAS, EAS, and NLA guidance all recommend measuring it at least once in adulthood. One result is usually enough unless kidney or liver disease or an acute illness was present at the time. Interpret the value in the unit the lab reported, against the threshold the cited guideline states in that same unit. Never convert between mg/dL and nmol/L with a fixed factor: the relationship varies with apo(a) isoform size and the assay, and the guidelines themselves pair the same mg/dL threshold with different nmol/L values. If the user has results in both units from different labs, show them side by side and do not merge them into one trend. Risk rises continuously with the level rather than switching on at a cutoff. Lifestyle changes barely affect it. Elevated Lp(a) supports earlier or more intensive LDL-C lowering and testing of first-degree relatives. No medicine is approved specifically to lower Lp(a) as of December 2026, and the first completed outcome trial of a targeted drug (Lp(a)HORIZON, reported in 2026) lowered Lp(a) substantially without reducing cardiovascular events. Do not describe Lp(a) lowering as a proven way to prevent events, and check current trial and approval status before answering questions about new drugs.
- **ApoB:** compare it with the risk-enhancing threshold and any apoB goal in the current guideline for the user's region, and name the table it comes from. Do not quote an apoB goal you cannot source. ApoB that is high relative to LDL-C is most common with high triglycerides, diabetes, obesity or insulin resistance, and very low achieved LDL-C; it signals residual risk even when LDL-C goals are met.
- **Other conditions and ancestry** in the guideline's list of risk-enhancing factors.

**2E: Reclassify with CAC when the decision is uncertain**
- The current ACC/AHA guideline uses CAC selectively, when borderline or intermediate risk leaves the statin decision uncertain, at the ages it specifies. Any CAC above 0 favors lipid-lowering therapy, with lower LDL-C goals as the score and percentile rise; use the guideline's current tiers.
- A CAC of 0 supports deferring therapy only when none of the guideline's higher-risk conditions apply, such as familial hypercholesterolemia or LDL-C of 190 mg/dL or more, diabetes, current smoking, or a strong family history of premature ASCVD. It is also time-limited: state the scan date and flag a repeat within the interval the guideline gives.
- CAC does not detect noncalcified plaque, is less informative in younger adults, and can rise on statin therapy without meaning that treatment failed.
- **Coronary CTA**, if available, shows plaque directly, including noncalcified plaque.

**2F: Blood pressure**
Classify blood pressure with the categories in the current AHA/ACC high blood pressure guideline, or your region's. Use the average of multiple properly taken readings, preferably a home series from a validated upper-arm device (morning and evening readings over several days), and state how many days and readings the average includes. For stage 1 readings in someone without known cardiovascular disease, diabetes, or chronic kidney disease, note that the 2025 US guideline ties the timing of drug treatment to 10-year PREVENT-CVD risk.

### Step 3: Genetic risk integration
Four rules apply before you map any variant:
- **Ask before serious results.** Before determining or reporting APOE (linked to Alzheimer disease risk as well as to lipids) or any high-penetrance disease gene (for example BRCA1 and BRCA2, or genes on the current ACMG secondary findings list), ask whether the user wants to know, and say briefly what such a result can mean. If GENETICS.md already records their choice, follow it. If they decline, record each in GENETICS.md as "not reviewed at the user's request" and leave it out of every report, appendix included. If they accept, present the result as a risk association, not a prediction, and add a question for a clinician or genetic counselor to DOCTOR_QS.md.
- **Rare calls stay UNCONFIRMED.** Treat any rare variant call from consumer array data, and any consumer-data call in a gene on the current ACMG secondary findings list, as UNCONFIRMED. Do not interpret risk from it, never tell the user they carry a rare pathogenic variant on array data alone, and add a question about confirmatory clinical-grade testing to DOCTOR_QS.md. The common HFE variants (C282Y and H63D) are the exception: arrays genotype them reliably, so they follow the HFE rule in GENETICS.md.
- **Common variants are context.** Clinical significance comes from expert-curated sources in their current versions: ClinGen, ClinVar expert-panel classifications, CPIC, and ACMG statements. Common candidate-gene variants (IL6, IL10, TNF, MTHFR, COMT, and similar) are research associations with no established clinical action. Never combine them into a pathway model, and never use them, or any other common variant with a small effect, as the basis for a supplement, a dose, or a change in risk category.
- **Pharmacogenomic calls are provisional.** A pharmacogenomic call derived from consumer raw data is provisional: arrays miss copy-number changes and hybrid alleles (for example CYP2D6 *5, duplications, and *13 or *68), and it must not be used to start, stop, or change a medication without confirmation by clinical pharmacogenomic testing. Present each drug-gene pair as a question for the prescriber, citing the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations.

Then, for each genetic variant in GENETICS.md (or from raw file analysis), map to clinical risk domains:

**Cardiovascular:**
- APOE (only under the consent rule above): ε4 is associated with higher LDL-C. ε2/ε2 is associated with dysbetalipoproteinemia (type III hyperlipoproteinemia), which usually appears only when another factor is also present; a single ε2 copy is not a meaningful risk for it. For Alzheimer disease, give a risk association, not a prediction, note that ε4 risk differs across populations, and never suggest cognitive screening because of a genotype.
- PCSK9: Gain-of-function variants increase LDL. Loss-of-function variants are cardioprotective.
- LPA: variants at 6q25.3 influence Lp(a) levels and often explain an elevated Lp(a). A measured Lp(a) level outranks any genotype-based estimate.
- 9p21: rs1333049, rs10757278 — strongest common genetic risk factor for MI independent of lipids.

**Metabolic:**
- FTO, MC4R: common obesity-associated variants with small effects. Context only; they do not change a risk category.
- TCF7L2: Strongest common genetic risk factor for type 2 diabetes.
- SLC30A8: Zinc transporter variant affecting insulin secretion.

**Thrombotic:**
- Factor V Leiden (rs6025): raises venous thrombosis risk several-fold in heterozygotes and much more in homozygotes. Check the allele carefully: F5 lies on the minus strand, a non-carrier is CC on the plus strand, and the GRCh37 reference base at rs6025 is T, the Leiden allele itself (see FACT_AUDIT, Step 2).
- Prothrombin G20210A (rs1799963): raises venous thrombosis risk, less than Factor V Leiden.
- Give each risk as an absolute annual risk next to the relative risk, both taken from the current GeneReviews or MedlinePlus Genetics entry and cited. A relative risk on its own overstates personal risk.
- Absolute risk also depends on estrogen-containing contraceptives or hormone therapy, pregnancy, surgery, and immobility. Present what a result means for any of these only as a question for the clinician.
- A consumer-array call for either variant needs confirmation by a clinical laboratory before it informs any of these decisions; say so in the question.

**Inflammatory:**
- IL6, IL10, TNF, and similar variants: research associations with no established clinical action (see the rules above). If hs-CRP has been measured, interpret the measured value, not the genotype.

**Cancer screening implications:**
- BRCA1/2 (if clinical testing performed — not reliably detected by consumer arrays)
- APC, MLH1, MSH2 (if clinical testing performed)
- Note: consumer genotyping arrays test a limited number of cancer-associated variants. A "negative" result from a consumer array does NOT rule out hereditary cancer syndromes. A consumer BRCA report checks only a selected set of variants, a small fraction of the BRCA1 and BRCA2 variants known to raise cancer risk.
- The error runs the other way too: rare "pathogenic" calls in consumer raw data are usually false positives, so they stay UNCONFIRMED (see the rules above). Use the current ACMG secondary findings (ACMG SF) list, with its version, as the benchmark for which single-gene findings are medically actionable.

### Step 4: Build integrated risk profile
Combine calculated risk scores with genetic modifiers:

**Risk amplifiers:** Genetic variants that increase risk beyond what clinical calculators predict (e.g., APOE ε4, if the user chose to know it, with high LDL-C and a positive family history: risk is likely higher than the 10-year score suggests).

**Risk attenuators:** Evidence that risk may be lower than calculated (e.g., a recent CAC of 0 in a borderline-risk patient with none of the guideline's higher-risk conditions).

**Discordances:** Where different risk indicators disagree (e.g., low calculated risk with elevated Lp(a), which the calculators do not include).

### Step 5: Mitigation strategies
For each identified risk, provide evidence-based mitigation:

**Tiered approach:**
1. **Lifestyle interventions** (diet, exercise, sleep, stress management) — cite the expected risk reduction magnitude where evidence exists
2. **Supplement interventions:** only those with RCT-level evidence for a cardiovascular outcome, which few have. Never cite a prescription drug trial as evidence for a supplement. REDUCE-IT tested prescription icosapent ethyl, a purified EPA drug, at 4 g/day against a mineral oil placebo that raised LDL-C and inflammatory markers; it is not evidence for over-the-counter fish oil. STRENGTH (high-dose EPA plus DHA), and VITAL and ASCEND (1 g/day, primary prevention), found no reduction in major cardiovascular events. Name known harms, such as the higher atrial fibrillation risk with omega-3 in trials, especially above 1 g/day. Present any supplement as an option to discuss with a clinician or pharmacist, after checking MEDICATIONS.md for interactions.
3. **Pharmacologic interventions:** when to discuss with a physician, using the treatment thresholds in the guideline you named. Never tell the user to start, stop, or change a medication; turn it into a question for the prescriber.
4. **Monitoring schedule** — which biomarkers to retest and when

**Be explicit about evidence quality:**
- RCT evidence for risk reduction: cite the trial name, population, comparator, and magnitude (e.g., "REDUCE-IT: prescription icosapent ethyl 4 g/day reduced major cardiovascular events by about 25% in statin-treated patients with elevated triglycerides and either cardiovascular disease or diabetes with other risk factors. Its mineral oil placebo raised LDL-C and inflammatory markers, which complicates the comparison, and the result does not apply to over-the-counter fish oil.")
- Observational evidence only: note this clearly
- Genetic association without intervention evidence: note that the variant identifies risk but doesn't necessarily inform treatment

### Step 6: Generate the report

#### Format
```
# Risk Assessment Report
**Subject:** [Name], [Age], [Sex]
**Date:** [date]
**Prepared by:** Personal Health Graph (AI-generated from structured health files)
**Guideline applied:** [guideline name, issuing body, year; calculator and version]

---

## Risk Score Summary

| Calculator | Outcome and horizon | Score | Category (per the guideline applied) | Key inputs | Notes |
|------------|---------------------|-------|---------------------------------------|------------|-------|
| [e.g., PREVENT] | [e.g., ASCVD, 10-year] | X% | [category] | [key inputs and dates] | [computed with code, or entered in the official calculator] |
| [e.g., PREVENT] | [e.g., total CVD, 10-year] | X% | | | [used for blood pressure treatment timing] |
| [e.g., PREVENT] | [30-year ASCVD, CVD, HF] | X% | | | [note outcomes with no guideline threshold] |
| [Regional calculator if outside the US] | | | | | |

[If no score could be calculated: list the missing or out-of-range inputs here.]

### Risk-Enhancing Factors and CAC
[Each factor applied, the guideline that lists it, and whether it moves the category]

### Adjusted Risk Assessment
[1-2 paragraphs synthesizing the calculated scores with risk-enhancing factors, CAC, and genetic data into a final risk assessment. Be explicit about uncertainty.]

---

## Cardiovascular Risk Profile
[Detailed section: lipid trends, blood pressure category and the readings behind it, genetic cardiovascular variants, imaging results, family history, integrated interpretation]

**Risk level:** [as the guideline applied defines it]
**Confidence:** [High / Medium / Low] — [basis for confidence level]
**Top modifiable risk factors:** [ranked by impact]
**Mitigation strategy:** [specific, evidence-graded recommendations]

---

## Metabolic Risk Profile
[HbA1c trends, fasting glucose, insulin resistance markers, genetic metabolic variants, body composition if available]

---

## Inflammatory Risk Profile
[hs-CRP trends, lifestyle factors, autoimmune considerations; genetic inflammation variants only as research associations, per Step 3]

---

## [Additional risk domains as warranted by available data: thrombotic, cancer screening, neurological/cognitive (APOE only under the consent rule in Step 3)]

---

## Monitoring Schedule

| Biomarker / Test | Current Value | Retest Interval | Rationale |
|------------------|---------------|-----------------|-----------|
| | | | |

---

## Discussion Points for Physician
[Specific, prioritized items to discuss at the next medical visit — framed as questions, not recommendations]

---

## Appendix: Calculation Details
[Every input used for each calculator with its date and source file, the equation and version, and whether the number was computed with code or left to the official calculator, so the physician can verify]

## Appendix: Genetic Variants Influencing Risk
[Table of all risk-relevant variants with gene, rsID, genotype, clinical significance, risk domain, and status (clinically confirmed, UNCONFIRMED, or provisional). Leave out any result GENETICS.md records as not reviewed at the user's request.]

## Appendix: Data Sources
[Complete list of files read]
```

## Important notes
- **This skill produces risk stratification, not medical advice.** Frame all outputs as "data to discuss with your physician," not as clinical recommendations.
- **Name the guideline, don't freeze the number.** Use the calculators, categories, and thresholds in the current version of the guideline you name (ACC/AHA, ESC/EAS, NICE, SIGN, ADA, or the user's national guideline), cite it with its year, and check for a newer version before applying it. Never supply a threshold from memory that you cannot source.
- **Calculators fit specific people.** They are not for people with established cardiovascular disease, LDL-C of 190 mg/dL or more, or suspected familial hypercholesterolemia; a low score never overrides the groups the guideline treats without further risk assessment (in the 2026 ACC/AHA guideline, adults from age 40 with diabetes, chronic kidney disease, or HIV, within the age range and kidney stages the guideline text sets); and they are calibrated to specific populations and age ranges.
- **Polygenic risk scores from consumer platforms are not validated for clinical decision-making.** If referencing them, note this limitation explicitly. They express relative, not absolute, risk, and they are markedly less accurate for people whose ancestry differs from the mostly European cohorts used to build them. Individual variant associations (APOE, Lp(a) genetics, Factor V Leiden) have stronger clinical evidence than composite PRS.
- **Never overstate genetic risk.** Most genetic variants identified by consumer arrays confer modest relative risk increases (1.1-1.5x). The absolute risk increase depends heavily on baseline risk. A 1.3x relative risk multiplier on a 2% baseline risk is clinically different from the same multiplier on a 15% baseline risk.
- **A CAC of 0 is powerful but conditional.** It supports deferring therapy only without the guideline's higher-risk conditions, and only for the repeat interval the guideline gives. Feature it prominently, with its date and those conditions.
- Save the completed report to `reports/risk_assessment_YYYY-MM-DD.md` (the `saves_to:` location). Reports always go in `reports/`, which the template's `.gitignore` protects from accidental commits. Never save reports to the repo root.
