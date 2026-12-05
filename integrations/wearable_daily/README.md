# Wearable Data — Integration Guide

## What goes here
Daily summaries from wearable devices: WHOOP, Oura Ring, Garmin, Apple Watch, Fitbit, Eight Sleep, etc. One file per month containing daily entries.

## How to structure a wearable summary file

Name files by month: `2026-01.md`, `2026-02.md`, etc.

```markdown
---
schema_version: "0.4.0"
type: integration
tier: summary
source: "[Device] (via [method: app export, Terra API, manual])"
period: YYYY-MM
sync_frequency: daily
tags: [wearable, device-name, YYYY-MM]
---

# Wearable Daily — [Month Year]

## Device: [WHOOP 4.0 / Oura Gen 3 / Garmin / Apple Watch / etc.]

### YYYY-MM-DD
- **Sleep:** [duration] hrs | HRV: [value] ms | Recovery: [score]%
- **Resting HR:** [value] bpm
- **Strain/Activity:** [score or calories]
- **Steps:** [count]
- **Notes:** [anything notable — travel, illness, alcohol, missed wearing]

### YYYY-MM-DD
...
```

## Field reference by device

### WHOOP
- Sleep: duration, efficiency, latency, disturbances, sleep stages
- Recovery: recovery score (%), HRV (ms RMSSD), resting HR, SpO2, skin temp
- Strain: day strain (0-21), calories

### Oura Ring
- Sleep: total sleep, efficiency, latency, REM/deep/light, HRV
- Readiness: readiness score, HRV balance, body temperature deviation
- Activity: activity score, steps, calories, training frequency

### Apple Watch
- Sleep: duration, stages (if enabled)
- Heart: resting HR, HRV, walking HR
- Activity: move/exercise/stand rings, steps, workouts

### Garmin
- Sleep: duration, sleep score, body battery
- Heart: resting HR, HRV status, stress score
- Activity: steps, intensity minutes, training status/load

## How to get your data

### Manual daily logging
Simplest approach: each morning, open your wearable app and transcribe yesterday's key metrics.

### Export from app
Most wearables allow CSV export. Store in `raw/wearable/` and summarize here.

### Terra API (programmatic)
If you have a Terra API integration, it can write directly to these files.

### Apple Health export
Settings → Health → Export All Health Data → store the .xml in `raw/healthkit/`

## Critical: HRV and sleep-stage caveats

**HRV values from different devices are not directly comparable.** HRV depends on the metric (RMSSD, SDNN, or a proprietary score), when it is measured (overnight, in a short daytime sample, or only while you are still), and the vendor's algorithm. Vendors document and change these, so check your device's own documentation rather than relying on a list here. As general orientation:

- Many sleep-focused rings and straps report HRV measured overnight, often as RMSSD (Root Mean Square of Successive Differences).
- Apple's Health app stores HRV as SDNN (Standard Deviation of NN intervals), and newer watches add views that may be measured differently.
- Some watches present a proprietary "HRV status" score built on overnight measurements.

**Do not compare an HRV of 45 ms from one device with 45 ms from another.** They are not equivalent.

**Best practice:** Pick one device as your canonical HRV source and use it consistently. Record the device, model, and the HRV metric as the vendor documents it in your wearable files. If you switch devices, or the vendor ships a major algorithm change, annotate the date and expect a baseline shift.

**Sleep stages are estimates.** Consumer wearables estimate sleep versus wake reasonably well but tend to miss time awake, and their light, deep, and REM estimates agree only moderately with laboratory sleep studies, and less on disrupted nights. Rely on total sleep and multi-week trends from one device rather than single nights, and treat stage minutes as estimates.

## Notes
- Daily logging is the most valuable habit in Personal Health Graph. Even 30 seconds of transcribing your sleep score and HRV builds a dataset that powers every analysis skill.
- If you miss a day, leave a gap. Don't backfill from memory.
- The symptom analysis and pattern detection skills heavily depend on this data.
