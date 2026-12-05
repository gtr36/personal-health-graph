---
description: Legacy alias for /fact-audit (removed in v0.6.0). Adversarially verify health data accuracy. Report mode re-checks a prior analysis report's claims against primary sources; foundation mode audits the graph itself, re-deriving every genetic call from the raw file and every lab row from the original document
---

Legacy command kept for one release and removed in v0.6.0; the native skill is `/fact-audit`. Read `skills/FACT_AUDIT.md` at the root of this repository and execute the skill as specified. Infer the mode: "audit this report" is report mode; "verify my genetics," "check the graph," or a first audit after bulk intake is foundation mode. Follow the error-class checklist, record results in the Verification Logs, propose corrections rather than silently applying them, and save the audit to the location specified in its `saves_to:` field.
