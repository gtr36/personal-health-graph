---
schema_version: "0.4.0"
type: state
created:    # YYYY-MM-DDTHH:MM:SS±HH:MM
updated:    # YYYY-MM-DDTHH:MM:SS±HH:MM
tags: [medications, prescriptions, active, pharmacogenomics]
---

# Medications

<!--
HOW TO USE THIS FILE:
Copy the template below for each medication. Be as specific as possible — exact dose, frequency,
prescriber, and WHY it was prescribed. The indication is what enables AI analysis to evaluate
whether the medication is doing its job, cross-reference it against your pharmacogenomics, and
catch interactions with your supplement stack.

The Discontinued section matters as much as the Active one. Start and stop dates are what let
pattern analysis correlate medication changes with symptom and biomarker changes over time —
that longitudinal record is where findings live.

Medications that are started low and stepped up (GLP-1 medications, many hormone and thyroid
treatments, some antidepressants) get a titration log: one row per dose change, with who
instructed it and what you noticed. Dose changes are the events pattern analysis most needs.

Anything you take without a prescription that behaves like a drug (injectables, research
peptides, hormones from non-prescription sources) belongs in its own section below. Record it
honestly; a complete list is what lets anyone catch an interaction or explain a lab change.

Quick-reference allergies live in PROFILE.md → Allergies. Drug-gene flags live in GENETICS.md
→ Pharmacogenomics. This file cross-references both.

The AI working with this file never tells you to start, stop, or change a dose. It turns those
ideas into questions for your prescriber (queued in DOCTOR_QS.md).
-->

## Active

<!--
TEMPLATE — copy this block for each medication:

### [Medication Name (generic name)]
- **Dose:** [amount and unit, e.g., 10mg]
- **Frequency:** [e.g., once daily, twice daily with food, every other day]
- **Route:** [oral, topical, injection, inhaled, etc.]
- **Prescriber:** [provider name and specialty]
- **Indication:** [what it was prescribed for]
- **Started:** YYYY-MM-DD
- **Source:** [brand-name product, generic, or compounding pharmacy; name the pharmacy for compounded products]
- **Pharmacy:** [where filled, auto-refill status]
- **Monitoring:** [what the prescriber said to watch: which labs and when, and which side effects mean "call us"]
- **PGx notes:** [relevant pharmacogenomic context from GENETICS.md and its status, e.g., "CYP2C19 substrate; consumer array suggests intermediate metabolizer (provisional until clinical pharmacogenomic testing confirms it; question queued for the prescriber)", or "not yet reviewed"]
- **Linked labs:** [biomarkers this medication should move or that monitor its safety, e.g., for a statin: "LDL-C (efficacy); ALT, and CK if muscle symptoms occur (safety, as the prescriber directs)"]
- **Linked genetics:** [rsID or gene name, if relevant]
- **Notes:** [side effects observed, anything relevant]
- **Titration log:** (for medications whose dose is stepped up or adjusted over time)

  | Date | New dose | Instructed by | Side effects or notes |
  |------|----------|---------------|-----------------------|
  | YYYY-MM-DD | | | |
-->

## As Needed (PRN)

<!--
Medications taken occasionally: rescue inhalers, antihistamines, pain relievers, sleep aids.
Use the same template. Add a "Typical usage" line (e.g., "2-3 times per month during allergy season").
Frequency-of-use patterns are analytically valuable — log notable usage in symptoms/ or journal/.
-->

## Taken Without a Prescription

<!--
Injectables and other drug-like products taken without a prescription: online-sourced or
compounded injectables, research peptides, hormones, and anything labeled "for research use"
or "not for human use." (Compounded versions of prescribed drugs go in Active, with the
compounding pharmacy as the Source.)

Use the Active template and add:
- **Supplier:** [where it came from, and what the label says, including any "research use" wording]
- **Third-party testing:** [certificate of analysis, independent lab test, or "none"]

What the AI will and will not do with this section:
- It includes these products in interaction checks, lab interpretation, and the timeline.
- It does not advise on sourcing, dosing, mixing, or injecting, and it adds each product to
  DOCTOR_QS.md as something to tell your clinician.

Products sold for research use have no verified identity, purity, sterility, or dose, and
unregulated injectables carry real risks of infection and contamination. Tell your clinicians
about them, even if you are not ready to stop.
-->

## Discontinued

<!--
TEMPLATE — copy this block for each discontinued medication:

### [Medication Name (generic name)]
- **Dose was:** [amount]
- **Frequency was:** [schedule]
- **Prescriber:** [provider]
- **Indication:** [what it was for]
- **Started:** YYYY-MM-DD
- **Stopped:** YYYY-MM-DD
- **Reason for stopping:** [resolved, side effects, replaced by X, ineffective, provider decision]
- **Linked entries:** [path to relevant symptoms/ or journal/ entries, if any]
-->

## Interactions & Contraindications

<!--
Documented interactions relevant to YOUR current regimen — medication-medication,
medication-supplement, and medication-gene. Populated by analysis skills and verified
with your prescriber or pharmacist.

Example:
- [Medication] + [Supplement]: [interaction mechanism and what to do about it — source]
-->

## Notes

<!--
Anything else: adherence patterns, timing constraints, insurance/prior-auth context,
questions for the prescriber (also queue those in DOCTOR_QS.md).
-->
