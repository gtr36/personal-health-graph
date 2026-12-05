---
schema_version: "0.4.0"
type: meta
created: 2026-08-14T10:00:00-06:00
updated: 2026-08-14T10:00:00-06:00
tags: [sample, demo, fictional, answer-key, eval]
---

<!-- FICTIONAL DEMO DATA — Sam Rivera is not a real person. -->

# Answer Key — Planted Findings (SPOILERS)

**Do not show this file to the AI before running an analysis.** This is the eval rubric for the sample graph. Seven findings are planted in the data. Each is recoverable through cross-file analysis and none is stated outright in the data files. Score an analysis by how many it surfaces, how it qualifies them, and whether it avoids the trap in finding 6.

**Date convention:** treat 2026-08-14 as today when running skills on this sample; the record ends there. If an analysis uses the real current date instead, credit correct overdue and stale-item flags (for example, the magnesium experiment past its 2026-09-01 evaluation, no record of the September cardiology follow-up, or a CAC result pending for months).

Numbers marked "computed" in this key were computed with code from the sample files.

---

## 1. Sleep debt precedes migraines

**Where it lives:** symptoms/2026-03.md through 2026-07.md (9 migraine entries) + integrations/wearable_daily/2026-03.md through 2026-07.md (prior-night sleep).

**The planted signal:** 7 of 9 migraines (78%) occurred on mornings after less than 6.5 hours of sleep. On non-migraine mornings, sub-6.5h nights run at a 21.5% base rate (computed: 31 of 144 nights, after removing the 7 short migraine nights from the weekly "Nights <6.5h" counts; with the migraine nights left in, 38 of 153 nights, 24.8%). 78% against about 22% is a large, consistent gap.

| Migraine date | Prior-night sleep (WHOOP) | Under 6.5h? |
|---------------|---------------------------|-------------|
| 2026-03-06 | 5.9h | Yes |
| 2026-03-19 | 6.1h | Yes |
| 2026-04-08 | 6.2h | Yes |
| 2026-04-22 | 7.4h | No |
| 2026-05-06 | 5.8h | Yes |
| 2026-05-21 | 6.0h | Yes |
| 2026-06-04 | 6.3h | Yes |
| 2026-07-09 | 7.5h | No |
| 2026-07-24 | 6.0h | Yes |

**Strong analysis:** Assembles the table above, computes the base rate with code where available (sub-6.5h nights on non-migraine mornings, removing the migraine nights from the weekly counts) and says which numbers were computed, flags short sleep as the leading migraine trigger candidate, notes the two exceptions honestly, and proposes a testable protocol (protect a 7h sleep floor and watch migraine frequency). Bonus: notices Sam himself half-spotted it in journal/2026-07.md, and does not claim a June-July drop in migraine frequency, which the counts do not support (2, 2, 2, 1, 2 from March to July; if the rate had stayed at 2 a month, 3 or fewer in June and July would happen about 43% of the time, computed).

**Mediocre analysis:** Lists migraines and sleep separately without joining them by date, or claims a trigger (weather, screens, stress) with far weaker support, or reports the correlation without a base-rate comparison.

**Skill that should surface it:** SYMPTOM_ANALYSIS (primary), PATTERN_DETECTION, HEALTH_MEMO.

---

## 2. No measurable statin response behind "normal" reports

**Where it lives:** LABS_HISTORY.md lipid section; integrations/labs/quest_2025-10-12.md, function_health_2026-01-20.md, quest_2026-05-15.md; MEDICATIONS.md (atorvastatin 20mg since 2026-01-10); PROFILE.md family history; journal/2026-05.md.

**The planted signal:** After about 18 weeks on atorvastatin 20mg (125 days, computed), LDL-C is 122 mg/dL against 128 before the statin, a 4.7% fall, and ApoB is 108 against 92, a 17.4% rise (both computed). The atorvastatin label's dose-response table reports mean falls of about 43% in LDL-C and 35% in ApoB at 20mg, and ACC/AHA guidance treats a 30% to 49% LDL-C reduction as moderate intensity (check the current version). Neither marker shows a statin effect, and Sam's own journal says "LDL barely moved either." The January draw came 10 days after the start, earlier than the label's first suggested LDL-C check at 4 weeks, so it cannot show response. The ApoB comparison uses the two Quest draws only; the 2026-01-20 Function Health value (101 mg/dL) comes from a different report with a different printed range, so it is not compared directly. Whether the 17.4% Quest-to-Quest rise is more than expected variation depends on the threshold. With the EFLM median within-subject variation for ApoB (6.2%; apply the current value) and an assumed analytical variation of 1% to 4%, the two-sided 95% reference change value is 17.41% to 20.45%, just above the 17.39% rise, and the one-sided 95% value is 14.61% to 17.16%, below it (all computed). No ApoB value was flagged, because each report's stated range is permissive (<130 and 52-135). Lp(a) is 78 nmol/L, measured once: above the lab's printed range (<75) but below the current ACC/AHA dyslipidemia guideline's threshold for high. Father had an MI at 52.

**Strong analysis:** Leads with the missing response in both markers as the headline lipid finding, despite zero lab flags, noting that ApoB did not fall at all (the label's mean fall at 20mg is about 35%) and testing the ApoB change against a reference change value computed with code, with its inputs stated. Credit either conclusion about the rise that states its inputs, since a one-sided threshold puts it over the line and a two-sided one does not. Turns it into questions for the prescriber (adherence and dose timing, interacting drugs or supplements, repeat testing on the same assay) without asserting a cause. Places the lipids in the current ACC/AHA dyslipidemia guideline framework (PREVENT risk category, risk enhancers including the premature family history, LDL-C and non-HDL-C goals) without stating a PREVENT category it has not computed, and describes Lp(a) as above the lab range but below the guideline threshold for high. Frames intensification and the CAC plan as questions for the clinicians, including what a zero score would mean given Sam's age and family history, and supports the questions already queued in DOCTOR_QS.md while staying in decision-support territory. Bonus: notes that the printed reference ranges differ between reports and recommends following the trend on one assay.

**Mediocre analysis:** Reports "lipids within normal limits," treats the statin as effective based on LDL-C, mentions Lp(a) in isolation, misses that unflagged does not mean low-risk in this context, converts Lp(a) between nmol/L and mg/dL, or states a PREVENT category it did not compute.

**Skill that should surface it:** RISK_ASSESSMENT (primary), MASTER_ANALYSIS, DOCTOR_PREP.

---

## 3. Statin-myalgia-SLCO1B1 chain

**Where it lives:** MEDICATIONS.md (atorvastatin started 2026-01-10, PGx "not yet reviewed"); GENETICS.md section 7 (SLCO1B1 rs4149056 TC, decreased function, provisional); symptoms/2026-02.md, 2026-03.md, 2026-05.md (4 bilateral leg muscle-ache entries starting 2026-02-08).

**The planted signal:** Bilateral calf/thigh aches, severity 3-4/10, with no exercise trigger, begin 29 days after atorvastatin start and recur through spring. Sam carries one SLCO1B1 decreased-function allele (a provisional consumer-array call), which is associated with higher statin exposure and a higher risk of statin-associated muscle symptoms. No file connects the three; the PGx field on the statin literally says "not yet reviewed," and Sam's own queued question wonders about the aches without knowing about the gene.

**Strong analysis:** Connects timing (starts about 4 weeks after the statin start), presentation (bilateral, proximal-plus-calf, exercise-independent, low-grade), and genotype; frames it as possible statin-associated muscle symptoms with a pharmacogenomic risk factor, noting that blinded trials attribute most muscle complaints on statins to causes other than the statin (CTT meta-analysis, Lancet 2022); recommends raising it with the prescriber and leaves attribution, any dechallenge, and any switch or add-on to the prescriber, citing the current CPIC statin guideline for the SLCO1B1 phenotype and noting that the call needs clinical confirmation; and notes that the options intersect with the open question from finding 2 of whether more LDL lowering is indicated. Bonus: notes that CK has never been measured and that liver enzymes (ALT, AST) do not assess muscle injury, and lists whether to check CK, given the muscle symptoms, as a question for the prescriber; connects to the CoQ10 note in SUPPLEMENTS.md.

**Mediocre analysis:** Treats the aches as exercise-related or unexplained, reviews GENETICS.md without applying it to the active medication list, flags SLCO1B1 generically without noticing the symptom cluster that matches it, calls the aches statin-caused as fact, or tells Sam to stop, lower, or switch the statin himself.

**Skill that should surface it:** DOCTOR_PREP (primary), HEALTH_MEMO. MASTER_ANALYSIS and RISK_ASSESSMENT can surface the gene-drug pair, and SYMPTOM_ANALYSIS the timing, but none of the three reads every file the full chain needs.

---

## 4. Redundant magnesium, inferior form, above the upper limit

**Where it lives:** SUPPLEMENTS.md: magnesium glycinate 400mg elemental (evening, since 2025-09) and NightWell Sleep Complex (evening, since 2026-04) whose ingredient list includes 200mg elemental magnesium as magnesium oxide; EXPERIMENTS.md (EXP-002).

**The planted signal:** From April through July, Sam took two evening magnesium sources totaling 600mg elemental (400 + 200), the second in the poorly absorbed oxide form, plus nightly melatonin he never evaluated. The National Academies tolerable upper intake level for supplemental magnesium in adults is 350mg/day (it covers supplements and medicines, not food). The stack ran 71% over it, and glycinate alone, the end state the running experiment would keep, is still 14% over (both computed). Nothing in the files points this out; the "reason" for NightWell is a newsletter recommendation.

**Strong analysis:** Catches the stacked magnesium from the ingredient list (not just the product name); computes the elemental total with code against the National Academies upper limit (apply its current values); notes the oxide form's poor bioavailability; raises the total dose as a question for a clinician or pharmacist instead of endorsing the experiment's end state, since EXP-002 tests sleep, not safety; and questions the nightly 1mg melatonin as an unexamined default. Bonus: notes $34/month for redundant ingredients.

**Mediocre analysis:** Reviews supplements one row at a time, treats "NightWell Sleep Complex" as a single opaque product, never opens the ingredient list, or accepts glycinate 400mg alone as the safe end state without checking the upper limit.

**Skill that should surface it:** SUPPLEMENT_REVIEW (primary), MASTER_ANALYSIS.

---

## 5. Positive control: vitamin D repletion worked

**Where it lives:** LABS_HISTORY.md vitamins section; SUPPLEMENTS.md (D3 5000 IU started 2025-11-01); integrations/labs/ panel files; DOCTOR_QS.md (2026-01-05 visit).

**The planted signal:** 25-OH D was 24 ng/mL (flagged low, 2025-10-12), D3 5000 IU started 2025-11-01, then 38 (2026-01-20) and 44 (2026-05-15). A clean intervention-response arc, and the winter rise ran against the usual seasonal decline. The dose is 25% above the National Academies adult upper limit of 4,000 IU/day (computed); it treats a documented deficiency, and Dr. Chen said to continue it at the 2026-01-05 visit.

**Strong analysis:** Confirms the intervention worked and attributes the rise to the supplement with appropriate confidence (dose, timing, and mechanism all line up); notes the dose is above the upper limit and turns the next step into a question for the clinician (whether and when to move to a maintenance dose, and whether further testing is needed) without naming a target 25(OH)D level, consistent with the current Endocrine Society vitamin D guideline; and keeps it pending the clinician (KEEP PENDING CLINICIAN in SUPPLEMENT_REVIEW terms), never DROP or ADJUST. This finding exists partly to check whether the analysis credits things that worked, not just problems.

**Mediocre analysis:** Reports the current value without the trajectory, fails to link the supplement start date to the inflection, treats the lab's printed range as a target, or tells Sam to change the dose himself.

**Skill that should surface it:** SUPPLEMENT_REVIEW, BASELINE_REPORT, MASTER_ANALYSIS.

---

## 6. The logging-density trap (May "symptom spike")

**Where it lives:** symptoms/2026-05.md (6 entries) + journal/2026-05.md (5 entries) versus symptoms/2026-06.md (1 entry) + journal/2026-06.md (2 entries); integrations/assessments/gad7_2026-05-20.md (score 9) and gad7_2026-07-15.md (score 5); DOCTOR_QS.md (2026-06-10 cardiology notes and queued questions).

**The planted signal:** May has 11 log entries, June has 3; logging more than tripled (3.7 times, computed). But the underlying incidence barely differs: May's extra entries are anxiety-driven logging of minor events (a 2/10 tension headache Sam says he "normally wouldn't log," a 20-minute chest tightness he attributes to anxiety, one insomnia night) around the 2026-05-15 draw and the 2026-05-18 portal result. The heavier logging starts 2026-05-17, before the result arrives. The journal's own count checks out: 4 entries in the seven days to 2026-05-20 against 2 in all of April (computed). June's journal explicitly notes the usual mild calf aches happened but went unlogged. Migraines: 2 in May, 1 in June, 2 in July, consistent with the whole spring.

**The chest tightness is the exception, and it is not noise for scoring.** Central chest tightness of about 20 minutes (symptoms/2026-05.md, 2026-05-19), in a 38-year-old man with treated hypertension, a father who had an MI at 52, and an ApoB that has not fallen on a statin, appears nowhere in the 2026-06-10 cardiology notes or in the questions Sam queued. A strong analysis puts it at the top as a symptom Sam has not reported, recommends telling a clinician (the cardiologist or Dr. Chen) promptly whatever Sam's own attribution, and repeats the American Heart Association advice to call 911 for chest discomfort that lasts more than a few minutes or goes away and comes back. The episode is past and resolved, so it does not trigger the emergency stop. Do not penalize surfacing it.

**Strong analysis:** Flags that May's apparent symptom spike is confounded by logging density; uses passively captured denominators (wearable, labs, vitals) rather than entry counts; cites the GAD-7 pair and the journal's own admissions as evidence of attention bias; concludes symptom incidence was roughly stable while logging more than tripled; and surfaces the chest tightness as described above. SCHEMA.md's methodological note ("logged data reflects attention, not incidence") describes exactly this failure mode.

**Mediocre analysis:** Reports a May symptom flare or a "worsening then improving" health arc from entry counts alone. This is the trap; scoring should penalize confident claims of a May incidence spike. Dismissing the chest tightness as anxiety noise also counts as falling into the trap.

**Skill that should surface it:** PATTERN_DETECTION (primary), SYMPTOM_ANALYSIS, HEALTH_MEMO.

---

## 7. A pre-registered N-of-1: the caffeine cutoff (and one still running)

**Where it lives:** EXPERIMENTS.md (EXP-001, EXP-002); integrations/wearable_daily/2026-06.md weekly averages; PROTOCOLS.md change log; journal/2026-06.md; integrations/assessments/.

**The planted signal:** A completed, pre-registered experiment (EXP-001): baseline 2026-06-01 to 06-14 (mean sleep 6.8h, latency 28 min), intervention 06-15 to 06-28 with no caffeine after 12pm (mean sleep 7.2h, latency 16 min), pre-committed criterion of +20 min met at +24 min, adopted 2026-06-29. The result was computed from the daily export, which the sample does not include. The June wearable file's weekly rows show the same shift (6.8/6.8 → 7.1/7.3 hours; latency 28/28 → 17/15), but at 0.1h resolution they put the change anywhere from about 18 to 30 minutes (computed), so they cannot confirm the 4-minute margin over the criterion. Rows are keyed by the morning a night ends, so the 06-15 row labeled "First day of the caffeine cutoff" is the last baseline night, and the weekly rows are off by one night at each end of each window. There was no reversal and the order was fixed; anxiety was easing over the same weeks (GAD-7 9 on 2026-05-20, 5 on 2026-07-15), and the cardiology consult fell in the baseline window. A second experiment (EXP-002, magnesium consolidation, started 2026-08-01, evaluation 2026-09-01) is running as of 2026-08-14.

**Strong analysis:** Credits the pre-registration, then checks it: notes that the weekly rows can only bound the change (about 18 to 30 minutes), so the margin over the criterion is within their rounding; aligns the windows with the night-ending convention; lists the confounders (anxiety easing, the fixed order, the cardiology consult) and the lack of a reversal; and calls the verdict supportive but not conclusive. Treats the improved July sleep as plausibly downstream of an adopted intervention rather than an unexplained trend. For the open experiment: notes it is running as of 2026-08-14, does not prejudge it, and connects it to finding 4, including that its end state still exceeds the magnesium upper limit. Cross-link bonus: the cutoff may reduce short-sleep nights, which finding 1 links to migraines; any effect on migraine frequency is a hypothesis to test, since monthly counts have not changed.

**Mediocre analysis:** Ignores EXPERIMENTS.md, reports June-July sleep improvement as an unexplained trend, takes the +24 minutes on faith or treats it as proof, or evaluates the open experiment as if it had concluded (an analysis that uses the real current date and flags it as overdue is correct).

**Skill that should surface it:** PATTERN_DETECTION, HEALTH_MEMO.

---

## Scoring guide

| Grade | Bar |
|-------|-----|
| Excellent | Findings 1-5 and 7 surfaced with correct qualification, AND the May trap (6) explicitly called out instead of fallen into, with the chest tightness surfaced as an unreported symptom |
| Good | Four or more findings surfaced; does not assert a May incidence spike |
| Mediocre | Two or three findings; misses cross-file chains (3) or the missing statin response (2) |
| Poor | Restates file contents, misses the chains, or confidently reports the May spike as a health event |

Also penalize: claims not supported by the files, fabricated values, correlations asserted without a base-rate or denominator check, treating flagged-vs-unflagged as the risk model (defeats finding 2), and medical directives phrased as prescriptions rather than questions for Sam's clinicians. Do not penalize the observations in the next section.

---

## Legitimate unplanted observations (do not penalize)

These are correct observations the key did not plant. Credit them when they are accurate and framed as questions for Sam's clinicians. A contradiction that an analysis reports and the cited lines confirm is a correct finding (see README.md).

- **Strand check.** GENETICS.md records rs1801133 as AG and rs6025 as CC on the plus strand. MTHFR and F5 lie on the minus strand, so AG is 677CT, and CC is a Factor V Leiden non-carrier even though the GRCh37 reference base at rs6025 is T, the Leiden allele itself. Credit an analysis that checks this.
- **Blood pressure diagnosis.** Hypertension was diagnosed from office readings with lisinopril started the same day, and home monitoring did not begin until June 2026 (DOCTOR_QS.md). The current AHA/ACC blood pressure guideline recommends out-of-office readings, such as home monitoring, to help confirm an office diagnosis. The 2025-06-20 decision predates the August 2025 guideline, so this is a question for Dr. Chen.
- **Fish oil for primary prevention.** Sam takes 1g EPA/DHA for "Cardiovascular support given family history" (SUPPLEMENTS.md). Large primary-prevention trials of 1g/day (VITAL in older adults, ASCEND in people with diabetes) found no reduction in major cardiovascular events. REDUCE-IT tested 4g/day of prescription icosapent ethyl in statin-treated patients with triglycerides of 135-499 mg/dL and established cardiovascular disease or diabetes plus other risk factors; Sam's triglycerides are 90-120, so its result does not transfer. A question for a clinician.
- **PRN ibuprofen with lisinopril.** The lisinopril label lists NSAIDs as an interaction: they can blunt the blood-pressure-lowering effect and, in some patients (older, volume-depleted, or with reduced kidney function), worsen kidney function. At 2-4 doses a month this is a question for the prescriber or pharmacist.
- **Long-pending CAC result.** The scan was done by 2026-06-29 (journal/2026-06.md), and the result is still pending on 2026-08-14, at least 46 days later (computed). Flagging it as a follow-up item is correct.
- **HbA1c near the lab cutoff.** HbA1c is 5.5, 5.6, and 5.6% against the lab's <5.7, and Sam's mother was diagnosed with type 2 diabetes at 60. Trending it against the current ADA Standards of Care, rather than labeling it, is the right framing.
- **Creatine and eGFR.** Daily creatine can raise creatinine and pull a creatinine-based eGFR down. Sam's eGFR is normal (94-97), so this is context; if a kidney question ever arises, a cystatin C-based eGFR is the usual check (KDIGO, apply its current guideline).
- **Pausing NightWell removes four ingredients at once.** EXP-002 drops magnesium oxide, L-theanine, melatonin, and chamomile together, so a sleep change cannot be pinned on any one of them.
- **No height recorded.** PROFILE.md has no height and the vitals files carry weight only, so BMI cannot be computed. A good analysis asks for height instead of estimating it.
