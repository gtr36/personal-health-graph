---
schema_version: "0.4.0"
type: integration
subtype: wearable_daily
tier: summary
period: # YYYY-MM
device: # e.g., WHOOP 4.0, Oura Gen 3, Apple Watch Ultra 2, Garmin Fenix 7
source: # e.g., "WHOOP 4.0 (via app export)"
created: # YYYY-MM-DDTHH:MM:SS±HH:MM
updated: # YYYY-MM-DDTHH:MM:SS±HH:MM
entry_count: 0
tags: [wearable, device-name, YYYY-MM]
---

# Wearable Daily — [Month Year]

<!--
HOW TO USE THIS FILE:
Copy this template and rename by month: 2026-01.md, 2026-02.md, etc.

See README.md in this directory for device-specific export instructions.

CRITICAL: HRV measurements are NOT comparable across devices. Devices differ in the metric
(RMSSD and SDNN are on different scales), the measurement window (overnight average, a
single reading, or a rolling average), and any proprietary score built on top. Check your
device's current documentation, record the metric in the HRV Type column, and note firmware
or app changes that alter the method. Never mix HRV values from different devices, or from
different methods on one device, in the same trend analysis.
-->

## Daily Metrics

| Date | Sleep (hr) | HRV (ms) | HRV Type | RHR (bpm) | Recovery | Strain/Activity | SpO2 (%) | Skin Temp (°F) | Notes |
|------|-----------|-----------|----------|-----------|----------|-----------------|----------|----------------|-------|
| | | | | | | | | | |

<!--
HRV Type: RMSSD | SDNN | composite (record which metric your device reports)
Recovery: device-specific score (e.g., WHOOP 0-100%, Oura "Optimal/Good/Pay Attention")
Strain: device-specific (e.g., WHOOP 0-21, Oura Activity Score, Garmin Body Battery)
SpO2: a device estimate. Accuracy varies by device, and the FDA notes that pulse oximeters may be less accurate with darker skin pigmentation, so a normal value does not rule out a problem. Severe trouble breathing, chest pain, or other emergency signs mean calling your local emergency number whatever the reading shows.
Notes: illness, travel, alcohol, poor sensor contact, unusual day, etc.
-->
