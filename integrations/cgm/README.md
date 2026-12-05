# Continuous Glucose Monitoring — Integration Guide

Daily summaries from continuous glucose monitors: Dexcom Stelo and G-series, Abbott FreeStyle Libre and Lingo, Levels, and similar. One file per month containing daily rows plus notable events.

## Why this matters

CGM is one of the most information-dense consumer health data streams, and it does not fit the daily wearable format: it is a continuous time-series whose value lives in variability, time-in-range, and the meal and activity context around excursions. Glucose response is also one of the most individual metrics in health — the same meal produces different curves in different people — which makes it a natural fit for N=1 pattern analysis.

## File naming

One file per month: `2026-08.md`, `2026-09.md`

## What to record daily

- **Mean glucose:** the day's average
- **Time in range (TIR):** percentage of the day within a stated band. Note which band you use and its units (mg/dL or mmol/L), and keep it consistent. If you have diabetes or are pregnant, use the band your clinician sets. Without diabetes there is no validated target: a band such as 70-140 mg/dL (3.9-7.8 mmol/L) describes where most people without diabetes spend most of the day, not a goal, and rises after meals are normal.
- **Variability (CV):** coefficient of variation; the stability of the day
- **Min / max:** the day's extremes
- **Device and sensor:** the model, and any change of sensor brand or model, since readings differ between devices
- **Notable excursions:** spikes or dips worth remembering, with their context (the meal, the workout, the stress, the poor night of sleep)

Not every day needs annotation. The daily numbers plus a handful of well-annotated events per week is the right density.

## Data sources

- **Dexcom (Stelo, G6, G7)** — Dexcom Clarity exports CSV reports; Stelo syncs to Apple Health
- **Abbott (FreeStyle Libre, Lingo)** — LibreView exports CSV; Lingo syncs to Apple Health
- **Levels** — in-app data export, or the monthly summary reports
- Archive raw exports to `integrations/raw/cgm/`

## Interpretation cautions

- Consumer CGM wear is usually intermittent (a month here, a month there). Note wear periods explicitly — an empty month means "not worn," not "no data worth having."
- Sensor readings lag blood glucose and individual sensors vary; single readings matter less than patterns. Compare patterns only within one device, and mark any device change.
- In people without diabetes, CGM data has no validated targets linked to health outcomes, and a 2026 review in JAMA Internal Medicine found no evidence that wearing one improves health. Normal fluctuations are easy to overinterpret. No skill labels spikes, variability, or time in range as disease, or suggests cutting foods based on glucose curves alone.
- Diabetes and prediabetes are diagnosed with laboratory tests interpreted by a clinician. Persistent readings outside the usual range belong in DOCTOR_QS.md, not in a self-directed protocol change.
- Over-the-counter CGMs are cleared for people who do not use insulin and are not meant for diagnosis. Glucose estimates from watches or rings without a skin sensor are not reliable; the FDA has warned that it has not authorized any such device.
- Low readings while asleep can be a sensor artifact from lying on it, so confirm a surprising reading with a fingerstick meter, if you have one, before changing anything. Do not wait to confirm when there are symptoms: low blood sugar with confusion, or one you need help to treat, is an emergency (see `skills/SAFETY.md`), and high readings with vomiting, marked thirst, frequent urination, or unexplained weight loss need prompt medical care.

## Cross-referencing with PHG

- **Meal responses + nutrition log** — the core pairing: which foods produce which curves
- **Glucose stability + sleep** — poor sleep measurably degrades next-day glucose control; PATTERN_DETECTION can quantify yours
- **HbA1c + mean glucose** — the lab value and the CGM average should tell a consistent story; discordance is worth a clinical conversation
- **Exercise timing + excursions** — post-meal movement effects are individually measurable
