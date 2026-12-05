---
schema_version: "0.4.0"
type: state
created: 2026-06-01T21:00:00-06:00
updated: 2026-08-01T09:10:00-06:00
tags: [experiments, n-of-1, sleep, supplements, sample]
---

<!-- FICTIONAL DEMO DATA — Sam Rivera is not a real person. -->

# N-of-1 Experiments

<!--
One entry per experiment. Design is written down BEFORE the intervention starts,
including the success criterion, so the verdict can't be moved after the fact.
-->

## Active

### EXP-002: Magnesium consolidation: pause NightWell, keep glycinate
- **Status:** active
- **Hypothesis:** Sleep metrics will hold without NightWell Sleep Complex; magnesium glycinate 400mg alone is enough. If true, that is $34/month and two fewer capsules a night.
- **Designed:** 2026-07-30
- **Baseline window:** 2026-07-01 to 2026-07-31 (both products in use; mean sleep 7.14h and mean latency 16.7 min, computed as day-weighted means of the July weekly rows in integrations/wearable_daily/2026-07.md)
- **Intervention window:** 2026-08-01 to 2026-08-31
- **Reversal/washout:** not planned; if sleep holds there is nothing to reverse, and if it drops, restarting NightWell in September works as a partial reversal
- **Blocks and order:** not a repeated design (one baseline month, then one intervention month)
- **Blinding:** not blinded; sleep duration and latency are passive WHOOP measures, and the journal notes are self-rated
- **The one variable changed:** NightWell Sleep Complex paused; everything else unchanged
- **Outcome metric:** mean sleep duration and mean sleep latency (WHOOP 4.0, integrations/wearable_daily/); subjective sleep quality notes in journal/
- **Success criterion (pre-committed):** August mean sleep duration within 15 minutes of the July baseline AND mean latency within 5 minutes → discontinue NightWell permanently
- **Kill criterion:** two consecutive weekly means more than 30 minutes below the July baseline → resume NightWell and close the experiment as inconclusive
- **Evaluation date:** 2026-09-01
- **Confounders to watch:** travel, illness, schedule changes, warm nights (see the 2026-07-12 note in integrations/wearable_daily/2026-07.md)

## Completed

### EXP-001: No caffeine after 12pm
- **Status:** completed
- **Hypothesis:** The second coffee (often 2-3pm) is stretching sleep latency and shortening total sleep.
- **Designed:** 2026-06-01
- **Baseline window:** 2026-06-01 to 2026-06-14, usual pattern (second coffee ~2-3pm)
- **Intervention window:** 2026-06-15 to 2026-06-28, no caffeine after 12pm
- **Reversal/washout:** not planned; two more weeks back on the afternoon coffee would strengthen the result, skipped to keep the trial short
- **Blocks and order:** not a repeated design (one baseline block, then one intervention block)
- **Blinding:** not blinded; sleep duration and latency are passive WHOOP measures
- **The one variable changed:** the second coffee moves before the 12pm cutoff; everything else unchanged
- **Outcome metric:** mean sleep duration (WHOOP 4.0, integrations/wearable_daily/2026-06.md); sleep latency secondary
- **Success criterion (pre-committed):** intervention mean sleep duration at least 20 minutes longer than baseline → adopt the cutoff permanently
- **Kill criterion:** stop early if caffeine-withdrawal headaches or afternoon sleepiness disrupt work
- **Evaluation date:** 2026-06-29
- **Confounders to watch:** travel, illness, changes in training load
- **Result:** Baseline mean sleep 6.8h, mean latency 28 min. Intervention mean sleep 7.2h, mean latency 16 min. Difference: +24 minutes mean sleep, so the criterion was met. Computed from the full daily WHOOP export archived in integrations/raw/ (not included in this sample). The wearable files date a night by the morning it ends, so baseline nights are those ending 2026-06-02 to 2026-06-15 and intervention nights those ending 2026-06-16 to 2026-06-29.
- **Verdict:** confirmed
- **Decision:** adopted 2026-06-29; logged in the PROTOCOLS.md change log
- **Notes:** no travel or illness during either window
