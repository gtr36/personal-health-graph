# Home Vitals — Integration Guide

Home-measured vital signs: blood pressure, weight and body composition, ECG events, SpO2, temperature, and glucose spot checks. One file per month containing dated readings.

## Why this matters

Blood pressure is a required input for every cardiovascular risk calculator the RISK_ASSESSMENT skill runs, yet it is the measurement most often missing from personal health data — a single reading from an annual physical is not a baseline. Home measurements, taken consistently, produce the trend data that makes risk assessment meaningful. The same applies to weight trend (metabolic context), resting ECG events (rhythm context), and morning SpO2 (sleep-quality context).

## File naming

One file per month: `2026-08.md`, `2026-09.md`

## What to track

### Blood pressure (the priority)
Follow the home protocol from the current AHA/ACC high blood pressure guideline and its companion materials, or your region's equivalent:
- Use a validated automatic upper-arm monitor with the correct cuff size (validatebp.org lists validated devices in the US). Wrist and finger monitors, cuffless devices, and smartwatches are not used to classify blood pressure.
- For 30 minutes before measuring, skip caffeine, smoking, alcohol, and exercise, and empty your bladder.
- Sit quietly for 5 minutes with your back supported, feet flat, legs uncrossed, arm resting at heart level, and the cuff on bare skin. Don't talk during the reading.
- Take at least two readings one minute apart in the morning, before taking medications and before eating, and again in the evening before your evening meal. Record every reading (systolic, diastolic, pulse), not just the best one.
- A week of morning and evening readings makes a solid baseline. Repeat the series a couple of weeks after a medication change and in the week before a visit; between series, a few readings a week keep the trend alive.
- Note context when a reading is unusual (stress, poor sleep, caffeine, pain).
- Never stop or change a blood pressure medication because of home readings. Bring them to your clinician.
- A very high reading, especially with symptoms such as chest pain, shortness of breath, weakness or numbness, vision change, or trouble speaking, can be an emergency: see `skills/SAFETY.md`.

### Weight and body composition
- Smart-scale exports (Withings, Renpho, Eufy) or manual entries
- Weight trend matters more than any single reading; log weekly averages if daily noise bothers you
- Body fat percentage from consumer scales is imprecise; track its trend, not its absolute value

### ECG events
- Apple Watch or KardiaMobile recordings: date, device classification (sinus rhythm, AFib detected, inconclusive), duration, symptoms at the time
- A device ECG is screening information about heart rhythm, and a normal result does not rule out a heart attack or a stroke. Chest pain or pressure, fainting, severe shortness of breath, or stroke signs mean calling your local emergency number whatever the device shows (see `skills/SAFETY.md`).
- A new AFib or other abnormal classification without symptoms goes to your clinician promptly, and into DOCTOR_QS.md.

### Spot checks
- SpO2, temperature, fingerstick glucose — date, value, context
- SpO2 from a fingertip oximeter or a wearable is an estimate. Accuracy varies by device, and the FDA notes that pulse oximeters may be less accurate in people with darker skin pigmentation, so a normal value does not rule out a problem. Severe trouble breathing, chest pain, or other emergency signs mean calling your local emergency number whatever the reading shows.

## Data sources

- **Omron Connect** — export readings as CSV from the app
- **Withings Health Mate** — Settings, then download your data
- **QardioArm** — export from the Qardio app
- **Apple Health** — BP and weight from connected devices flow into HealthKit; the full export includes them
- **KardiaMobile** — email or export PDFs of ECG recordings; archive to `integrations/raw/vitals/`

## Cross-referencing with PHG

- **BP trend + RISK_ASSESSMENT:** a home series taken with the protocol above replaces a single office reading as the blood pressure input, and RISK_ASSESSMENT states whether the average came from home or office readings and how many it includes. Out-of-office readings also help a clinician confirm a diagnosis.
- **BP + medication changes:** MEDICATIONS.md start/stop dates against BP trend is a core efficacy check
- **Weight trend + nutrition and protocol changes:** PATTERN_DETECTION correlates across all three
- **Morning SpO2 + sleep data:** persistent low morning readings alongside poor sleep metrics are worth a clinical conversation, for example about sleep apnea. Keep the SpO2 caution under Spot checks in mind: a normal reading does not rule out a problem.
