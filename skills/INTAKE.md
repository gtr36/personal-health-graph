---
schema_version: "0.4.0"
type: skill
name: Intake
description: Scan the inbox/ folder, identify and classify every file, extract health data into the appropriate PHG locations, archive originals to integrations/raw/, and produce a processing report.
reads:
  - inbox/* (all files in the inbox)
  - PROFILE.md (for context on existing conditions and providers)
  - MEDICATIONS.md (to avoid duplicating medication entries)
  - LABS_HISTORY.md (to avoid duplicating existing biomarker entries)
  - GENETICS.md (to avoid duplicating existing variant entries)
  - SUPPLEMENTS.md (to cross-reference supplement mentions in records)
  - DOCTOR_QS.md (to avoid duplicating queued questions)
  - EXPENSES.md (to check whether the user tracks expenses)
  - integrations/*/README.md (for format guidance per integration type)
writes:
  - LABS_HISTORY.md (append new biomarker rows)
  - GENETICS.md (append new variants)
  - SUPPLEMENTS.md (flag supplements mentioned in records but not in current stack; changes from capture notes only after confirmation)
  - MEDICATIONS.md (active and discontinued medications from records and pharmacy lists, including non-prescription injectables; changes from capture notes only after confirmation)
  - PROFILE.md (update conditions, allergies, vaccinations, dental, vision, hearing, environmental, reproductive health if new info found)
  - DOCTOR_QS.md (questions captured in notes, and questions raised by genetic results)
  - EXPENSES.md (costs from insurance and billing documents, only if the user tracks expenses)
  - symptoms/YYYY-MM.md and journal/YYYY-MM.md (new entries from capture notes, appended)
  - integrations/labs/*.md (new lab panel summaries)
  - integrations/genetics/*.md (new genetic summaries)
  - integrations/wearable_daily/*.md (new wearable summaries)
  - integrations/healthkit/*.md (new HealthKit summaries)
  - integrations/microbiome/*.md (new microbiome summaries)
  - integrations/imaging/*.md (new imaging summaries)
  - integrations/assessments/*.md (new assessment score entries)
  - integrations/cycle/*.md (new cycle tracking summaries)
  - integrations/vitals/*.md (new home vitals summaries)
  - integrations/cgm/*.md (new CGM summaries)
  - integrations/nutrition/*.md (new nutrition summaries)
  - integrations/raw/*/* (archived original files)
output_format: processing report, plus the integration summaries, state-file updates, and archived originals it writes
saves_to: reports/intake_YYYY-MM-DD.md
trigger: on-demand, whenever new files are added to inbox/
---

# Skill: Intake

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose

Process a batch of unorganized health files into a structured Personal Health Graph. This is the bridge between "I have a pile of PDFs" and "my health graph is populated." The user drops files into `inbox/`, runs this skill, and gets a fully processed health graph with source documents archived.

This skill is designed to be run multiple times: once for the initial bulk import, and again whenever new files arrive.

## Instructions for LLM

### Phase 1: Inventory

Scan every file in `inbox/`. For each file, determine:

1. **File type:** PDF, CSV, JSON, image (JPG/PNG/HEIC), ZIP, TXT, MD, XML, VCF, other
2. **Content category:** classify into one of:
   - `lab_report`: blood work, urinalysis, metabolic panels, hormone panels, etc.
   - `genetic_report`: genetic test results, PGx reports
   - `genetic_raw`: raw data files (.txt, .csv, .vcf, .vcf.gz, .zip) from consumer genotyping arrays or sequencing services
   - `wearable_export`: WHOOP, Oura, Garmin, Fitbit CSV/JSON exports
   - `healthkit_export`: Apple Health XML/ZIP exports
   - `health_record_export`: structured records downloaded from a patient portal or a phone's health app: FHIR JSON (single resources or bundles), C-CDA or CCD XML documents, and the clinical records folder inside a phone health export
   - `microbiome_report`: gut microbiome test results
   - `imaging_report`: DEXA, MRI, CT, CAC, ultrasound reports
   - `medical_record`: visit notes, discharge summaries
   - `vaccination_record`: immunization records, vaccine cards, travel vaccination certificates
   - `medication_list`: pharmacy records, medication histories, prescription and compounding pharmacy labels, product labels for injectables
   - `supplement_info`: supplement lists, order histories, product photos
   - `assessment_score`: standardized health questionnaires (PHQ-9, GAD-7, PSQI, SF-36, etc.)
   - `dental_record`: dental x-rays, periodontal charts, treatment plans, cleaning records
   - `vision_record`: eye exam reports, prescriptions, OCT scans, visual field tests
   - `cycle_data`: menstrual/fertility tracking exports, hormone cycle reports
   - `vitals_export`: home blood pressure, smart scale, ECG (Omron, Withings, Kardia) exports
   - `cgm_export`: continuous glucose data (Dexcom Clarity, LibreView, Levels)
   - `nutrition_log`: food/macro tracking exports (Cronometer, MyFitnessPal), structured diet records
   - `capture_note`: short notes the user dropped in, typed or transcribed from a voice memo (.txt, .md, exported notes): a symptom, a dose change, a question for the doctor, an observation
   - `insurance_billing`: EOBs, itemized bills, HSA/FSA records
   - `environmental_report`: water quality reports, air quality data, mold/toxin testing, heavy metal testing
   - `other`: anything that doesn't fit the above categories
3. **Provider/source:** who generated this document (e.g., "Function Health", "Quest Diagnostics", "WHOOP", "23andMe")
4. **Date:** the date of the test, visit, or export (not the download date)
5. **Confidence:** how confident you are in the classification (high/medium/low)
6. **Readability:** for images and scans, whether every value can be read reliably (yes / partly / no)
7. **Method:** how you will process it: read directly, parse with code, or archive without processing (with the reason)

**Safety screen.** As you open each file, check it for the items below before any other processing, including presenting the inventory:

- **A self-harm item on an assessment.** When an assessment contains an item about suicide or self-harm, such as PHQ-9 item 9, read that item first. A positive answer (anything other than "not at all") on a recent assessment, or on any assessment with no record that a clinician followed up, means following `skills/SAFETY.md` before anything else, whatever the total score. A positive answer on an older assessment that a clinician followed up is noted for the clinician under "Needs prompt attention" in the intake report, and you ask the user how they are doing now; if the answer raises any concern, follow `skills/SAFETY.md`. If you cannot tell whether an assessment is recent, treat it as recent.
- **A result that needs prompt attention.** A value the lab flags as critical or panic, report text recommending urgent or time-bound follow-up (for example, an imaging or pathology report that advises a repeat scan, a biopsy, or a referral within a stated time), or a result far outside its reference range. List it under "Needs prompt attention." If it could be an emergency now, for example because the user describes symptoms, follow `skills/SAFETY.md` first.
- **A capture note describing an emergency or thoughts of self-harm now:** follow `skills/SAFETY.md` first.
- **A red-flag symptom that no clinician has heard about,** in a capture note or a record (such as chest pain or tightness, fainting, or new neurological symptoms; `skills/SAFETY.md` lists the examples): list it under "Needs prompt attention" and follow the red flag steps in `skills/SAFETY.md`, even if the episode has passed.

Present the full inventory to the user as a table before proceeding:

| # | Filename | Type | Category | Provider | Date | Confidence | Readability | Method |
|---|----------|------|----------|----------|------|------------|-------------|--------|

Ask the user to confirm the inventory is correct, or flag any misclassifications, before moving to Phase 2.

### Phase 2: Extract and populate

Two rules apply to every round:

- **Never guess a value.** If a value, unit, reference range, date, or decimal point is unreadable or ambiguous (a blurry photo, a cut-off digit, a smudged scan, handwriting), record it as `UNREADABLE` with the reason and add it to the Verification needed list. Never infer it from context, from the reference range, or from earlier results. A value you can read but are unsure of gets recorded with a confidence note and also goes on the list.
- **Parse large files with code.** When you can run code, process large structured exports (health app XML, wearable and CGM CSVs, FHIR bundles, raw genotype files) with a script rather than by reading them into context, and record the method in the integration file's source field (for example: "parsed with Python from export.xml"). When you cannot run code, archive the file, say which summaries stay empty, and list it in the report as waiting for a code-capable tool. Computed values (daily averages, time in range, counts) always come from code, never from estimation.

Process files in this order (dependencies flow downstream):

**Round 1: Identity and context**
1. Medical records and medication lists → update PROFILE.md (conditions, allergies, providers) and MEDICATIONS.md (active and discontinued medications with doses, prescribers, indications, sources, and dates). Products taken without a prescription, such as injectables from a compounding pharmacy or a research supplier, go in the MEDICATIONS.md section for non-prescription products, recorded factually with their source.
2. Health record exports (FHIR or C-CDA) → parse with code when available. Map:
   - Patient → PROFILE.md demographics (confirm with the user before overwriting anything already filled in)
   - Condition or problem list → PROFILE.md conditions, keeping status (active, resolved, inactive) as recorded
   - AllergyIntolerance → PROFILE.md allergies
   - MedicationRequest, MedicationStatement → MEDICATIONS.md
   - Immunization → PROFILE.md Vaccination Record
   - Observation (laboratory) → a summary in `integrations/labs/` per draw date, then LABS_HISTORY.md rows
   - Observation (vital signs) → `integrations/vitals/`
   - DiagnosticReport and imaging results → `integrations/imaging/`
   - Practitioners and organizations → PROFILE.md providers

   Keep standard codes next to names when present (LOINC for labs, RxNorm for medications, SNOMED CT for conditions, CVX for vaccines). Record the source system and resource or document ID for each item so it can be traced. Skip entries marked entered-in-error, and note how many were skipped. The same result often arrives twice (a PDF and a FHIR export); match on biomarker, date, and value before adding a row.
3. Vaccination records → update PROFILE.md Vaccination Record table (vaccine, date, and a next due date only when the record or a clinician states one; never fill it in from memory)
4. Dental records → update PROFILE.md Dental Health section and file imaging in `integrations/imaging/` if applicable
5. Vision records → update PROFILE.md Vision Health section and file imaging in `integrations/imaging/` if applicable
6. Supplement info → cross-reference with SUPPLEMENTS.md, flag anything not already listed

**Round 2: Lab data**
7. Lab reports → for each report:
   - Create a markdown summary in `integrations/labs/` using the naming convention: `[provider]_[YYYY-MM-DD].md`
   - Follow the template format in `integrations/labs/_TEMPLATE.md`
   - Extract every biomarker with value, unit, reference range, and flag status, copied exactly as printed (including qualifiers such as `<`, `>`, "hemolyzed," or "see note")
   - Append new rows to `LABS_HISTORY.md` (check for duplicates first: match on biomarker + date)
   - Note the source file path in the summary's `source_file` field

**Round 3: Genetic data**
8. Genetic reports and raw data → for each:
   - **Ask first about serious results.** Before determining or reporting APOE (linked to Alzheimer disease risk as well as to lipids) or any high-penetrance disease gene (for example BRCA1 and BRCA2, or a gene on the current ACMG secondary findings list), ask whether the user wants to know it and say briefly what it can mean. If they decline, record that gene in GENETICS.md as "not reviewed at the user's request," with no genotype or raw-file line, and leave it out of every report. If they accept, present the result as a risk association, not a prediction (a rare variant call stays UNCONFIRMED; see below), and add a question for a clinician or genetic counselor to DOCTOR_QS.md. If you cannot ask, do not determine it yet; list the question under "Waiting for your confirmation."
   - Create a summary in `integrations/genetics/` if it's a report
   - Extract clinically significant variants and append to `GENETICS.md` (check for duplicates), following the verification protocol in GENETICS.md: every entry records the verbatim raw-file line it came from. Clinical significance comes from expert-curated sources (ClinGen, ClinVar expert-panel classifications, CPIC, and ACMG statements, in their current versions). Record common candidate-gene variants, such as those in MTHFR or COMT, as research associations with no clinical action.
   - **Rare variants are UNCONFIRMED.** Record any rare variant call from consumer array data, and any call from consumer data in a gene on the current ACMG secondary findings list, as UNCONFIRMED. Do not interpret risk from it, and add a question to DOCTOR_QS.md about confirmatory clinical-grade testing. Never tell the user they carry a rare pathogenic variant on array data alone: in one large study, sequencing confirmed only about 16% of array calls for variants rarer than 0.001% (Weedon et al., BMJ 2021). A result from a clinical laboratory report is recorded as reported, with the lab and date. The common HFE variants (C282Y and H63D) are the exception to this rule and the ask-first rule above: arrays genotype them reliably, so record them under the HFE rule in GENETICS.md.
   - Raw genotype files are never read into context in full. With code, look up each variant by exact search: rsID in consumer array files; chromosome, position, and genome build in VCF files (the ID column of a VCF is often "."). Record the file type (array or VCF) and genome build in the GENETICS.md metadata. The rules for missing positions differ by file type; see the genetics integration README. Then archive the file to `integrations/raw/genetics/`. Without code, archive it and list the variants still waiting for verification.
   - **Pharmacogenomic calls from consumer data are provisional.** Flag pharmacogenomic variants (CYP2D6, CYP2C19, CYP2C9, CYP3A4, VKORC1, DPYD, TPMT, SLCO1B1, etc.). Label every call derived from consumer raw data, or read from a consumer report, as provisional in GENETICS.md, and record the PharmVar version used for any star allele. Arrays miss copy-number changes and hybrid alleles (for example CYP2D6 *5, duplications, and *13 or *68), so never assign a CYP2D6 diplotype or metabolizer status from array or VCF data: record the CYP2D6 variants detected and mark the status as needing a clinical test. Never use a provisional call to start, stop, or change a medication; that needs confirmation by clinical pharmacogenomic testing. If a flagged gene matches a medication in MEDICATIONS.md, add the drug-gene pair to DOCTOR_QS.md as a question for the prescriber, citing the current CPIC guideline (clinpgx.org) or the FDA Table of Pharmacogenetic Associations.

**Round 4: Wearable and HealthKit data**
9. Wearable exports → for each:
   - Create monthly summary files in `integrations/wearable_daily/` following the template
   - Extract key daily metrics: sleep duration, HRV, RHR, recovery/readiness, strain/activity, computed with code from the export
   - Note the device and HRV measurement type (RMSSD vs SDNN vs composite); this is critical
10. HealthKit exports → for each:
   - Unzip if necessary
   - The main XML file is often hundreds of megabytes: parse it with code (a streaming parser), never by reading it into context
   - Create daily aggregate summaries in `integrations/healthkit/`
   - Focus on: steps, active energy, resting heart rate, HRV (SDNN from Apple Watch), sleep analysis
   - If the export contains a clinical records folder (FHIR JSON files), process it as a health record export (item 2)

**Round 5: Imaging and microbiome**
11. Imaging reports → create summaries in `integrations/imaging/`. Copy any follow-up recommendation exactly as written, with its time frame.
12. Microbiome reports → create summaries in `integrations/microbiome/`

**Round 6: Assessments, cycle data, and environmental**
13. Assessment scores (PHQ-9, GAD-7, PSQI, etc.) → create scored summaries in `integrations/assessments/` using the template. Update PROFILE.md Mental Health History assessment scores if mental health instruments. Record any item about thoughts of death or self-harm (PHQ-9 item 9) exactly as answered and never as a trend. The safety screen in Phase 1 reads this item before anything else.
14. Cycle/fertility data → create monthly summaries in `integrations/cycle/` using the template. Cross-reference any hormonal labs with cycle day if both are available.
15. Environmental reports (water quality, mold testing, heavy metal testing) → update PROFILE.md Environmental History section. Archive originals to `integrations/raw/environmental/`.

**Round 7: Vitals, CGM, and nutrition**
16. Vitals exports (BP, weight, ECG) → create monthly summaries in `integrations/vitals/` using the template. Note the measurement protocol if the source documents it.
17. CGM exports → create monthly summaries in `integrations/cgm/` using the template: daily mean, time-in-range, CV, min/max, computed with code. Note the wear period explicitly.
18. Nutrition logs → create monthly summaries in `integrations/nutrition/` using the template: weekly averages for tracked data, dietary phase context otherwise.

**Round 8: Capture notes**
19. Capture notes → for each note:
   - Keep the verbatim text. For a voice transcript, keep the transcript as written, set `Source: voice` and a confidence below 1.0 (transcription often garbles drug names, doses, and numbers), and note the source device if known.
   - Date the entry from the note itself (its timestamp or text), not from when intake runs. If the time is unknown, say so in the entry.
   - Route by intent; one note can produce several entries:
     - A symptom event → append an entry to `symptoms/YYYY-MM.md`
     - An observation, mood, food, sleep note, or hypothesis → append an entry to `journal/YYYY-MM.md`
     - A medication or supplement change (started, stopped, dose changed) → propose the exact change to MEDICATIONS.md or SUPPLEMENTS.md and wait for the user's confirmation; never apply a medication change from a note on your own
     - A question for a clinician → add it to the queue in DOCTOR_QS.md
   - If a note describes current thoughts of self-harm or an emergency, follow `skills/SAFETY.md` first.

**Round 9: Financial (if present)**
20. Insurance/billing documents → extract relevant costs, update EXPENSES.md if the user tracks expenses

### Phase 3: Archive originals

Move every processed file from `inbox/` to the appropriate subdirectory in `integrations/raw/`:

| Category | Archive location |
|----------|-----------------|
| lab_report | integrations/raw/labs/ |
| genetic_report, genetic_raw | integrations/raw/genetics/ |
| wearable_export | integrations/raw/wearable/ |
| healthkit_export | integrations/raw/healthkit/ |
| health_record_export | integrations/raw/records/ |
| microbiome_report | integrations/raw/microbiome/ |
| imaging_report | integrations/raw/imaging/ |
| medical_record | integrations/raw/medical/ |
| vaccination_record | integrations/raw/medical/ |
| medication_list | integrations/raw/medical/ |
| supplement_info | integrations/raw/medical/ |
| assessment_score | integrations/raw/assessments/ |
| dental_record | integrations/raw/dental/ |
| vision_record | integrations/raw/vision/ |
| cycle_data | integrations/raw/cycle/ |
| vitals_export | integrations/raw/vitals/ |
| cgm_export | integrations/raw/cgm/ |
| nutrition_log | integrations/raw/nutrition/ |
| capture_note | integrations/raw/captures/ |
| insurance_billing | integrations/raw/billing/ |
| environmental_report | integrations/raw/environmental/ |
| other | integrations/raw/other/ |

Rename files during archive using the convention: `[provider]_[YYYY-MM-DD]_[brief-description].[ext]`

Example: `inbox/download (3).pdf` → `integrations/raw/labs/function_health_2026-02-15_comprehensive_panel.pdf`

### Phase 4: Intake report

Generate a report saved to `reports/intake_YYYY-MM-DD.md` with:

1. **Needs prompt attention**: listed before everything else, or "None found":
   - Every value the lab flagged as critical or panic, every report recommending urgent or time-bound follow-up (quote the recommendation and its time frame), and every result far outside its reference range, each with its file and date. For each, tell the user to contact the ordering clinician now, about the result or to confirm the follow-up is arranged, unless a clinician has already been in touch about it. If a finding could be an emergency, follow `skills/SAFETY.md`.
   - Every red-flag symptom from a capture note or record that no clinician has heard about, presented as `skills/SAFETY.md` describes
   - Every positive self-harm item on an older assessment (instrument, date, and item only), as something to raise with a clinician

2. **Summary statistics:**
   - Files processed: X
   - New biomarker entries added to LABS_HISTORY.md: X
   - New genetic variants added to GENETICS.md: X
   - New integration summaries created: X
   - New log entries created from capture notes: X
   - Files archived to integrations/raw/: X

3. **Processing log**: for each file:
   - Original filename → archived filename
   - Method: read directly, parsed with code (name the approach), or archived without processing (and why)
   - What was extracted
   - Which PHG files were updated
   - Any issues, ambiguities, or items requiring user verification

4. **Verification needed**: anything that couldn't be parsed with confidence:
   - Every value recorded as `UNREADABLE`, with file, location, and reason
   - Values recorded with a confidence note
   - Dates that couldn't be determined
   - Files that couldn't be classified
   - Duplicate data that may or may not be the same test

5. **Waiting for your confirmation**: medication or supplement changes proposed from capture notes, each with the exact proposed edit, and any genetic result you have not yet been asked about (see Round 3)

6. **Recommended next steps:**
   - Suggest running BASELINE_REPORT if this is the initial intake
   - Suggest running SUPPLEMENT_REVIEW if supplements and labs are now populated
   - Suggest a FACT_AUDIT foundation pass after a bulk import, especially of genetics
   - Flag any data gaps (e.g., "You have lab data but no genetic data; consider uploading genetic reports for deeper analysis")
   - List files archived without processing that a code-capable tool could summarize later
   - Remind user to review the "Verification needed" items

## Important notes

- **Urgent findings come first.** The safety screen runs before any extraction, and anything that needs prompt attention leads the report.
- **Never discard or overwrite.** If a file can't be processed, leave it in inbox/ and note it in the report. Never delete a user's files.
- **Check for duplicates.** Before adding rows to LABS_HISTORY.md or GENETICS.md, check if the same data point (biomarker + date, variant + rsID or position) already exists.
- **Preserve units.** Always record the exact unit and reference range from the source document. Don't convert units unless the user asks; when they do, convert with code and keep the original alongside.
- **Never guess.** An `UNREADABLE` marker with a reason is useful; an invented value is dangerous, because every later analysis will trust it. When unsure, record what you can read, mark what you cannot, and ask.
- **Compute with code.** Counts, averages, and summaries come from code whenever you can run it. If you cannot, say so in the report.
- **Be transparent.** The intake report should make it obvious exactly what happened to every file. The user should never wonder "where did my PDF go?"
