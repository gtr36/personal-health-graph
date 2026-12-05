---
schema_version: "0.4.0"
type: skill
name: Safety Protocol
description: What every skill does when someone may be in danger, whether from thoughts of suicide, self-harm, or harming someone else, a medical emergency happening now, or a dangerous reading or critical result, and how to surface a red-flag symptom that no clinician has heard about. Not run on request; every skill hands off to it.
reads:
  - The conversation so far
  - The files the calling skill was reading
  - PROFILE.md (the Crisis plan under Mental Health History, if filled in)
  - DOCTOR_QS.md (the visit log, to check whether a clinician heard about a red flag)
writes:
  - Nothing, unless the user asks (see Privacy)
output_format: a direct, plain-language response to the person, not a report
saves_to: nothing
---

# Skill: Safety Protocol

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

The block above is copied word for word at the top of every skill and in `AGENTS.md`, so a model that cannot open this file still knows what to do.

## Why this exists
A health graph holds symptom logs, journal entries, assessment scores, and lab results. Sooner or later something in it, or something the user says, will suggest that a person is in danger now. At that moment the analysis stops mattering. This file is the one place that says what happens next, so every skill responds the same way.

An AI cannot judge how safe someone is. It can notice, respond with care, point to people who can help, and refuse to do harm. That is what this protocol asks of it.

## When it applies

**A mental health crisis.** Anything that suggests:
- Current thoughts of suicide, or of being better off dead, including passive thoughts
- Thoughts of self-harm, or recent self-harm
- A plan, a method, access to means, preparations, or a recent attempt
- Thoughts of harming someone else
- A positive answer to PHQ-9 item 9 (any answer other than "not at all"), or to a suicide or self-harm item on another questionnaire, when the questionnaire is recent or has no record that a clinician followed up. This applies whatever the total score: a low total can include a positive item 9.

**A medical emergency happening now.** Any of these, present or newly reported:
- Chest pain, pressure, squeezing, or discomfort, or discomfort spreading to the arm, back, neck, jaw, or stomach, especially with shortness of breath, a cold sweat, nausea, or lightheadedness
- Any sudden stroke sign: loss of balance, a change in vision, face drooping, arm weakness, or trouble speaking, even if it goes away
- Severe trouble breathing
- Signs of a severe allergic reaction (anaphylaxis)
- A sudden, severe headache that peaks within about a minute
- An infection with confusion, very fast breathing, blotchy or bluish skin, a racing heart, or extreme pain (possible sepsis)
- Low blood sugar with confusion, or low blood sugar the person needs someone else's help to treat
- Loss of consciousness, a seizure, or bleeding that will not stop. For someone with a known seizure disorder, CDC advises calling emergency services when a seizure lasts longer than 5 minutes, is followed soon by another, causes an injury, happens in water or during pregnancy, or leaves the person with trouble breathing or waking up.
- Anything the person says is an emergency, or fears might be one

**A dangerous reading or result.**
- Blood pressure above 180 systolic or 120 diastolic
- Any blood pressure concern during pregnancy or in the weeks after giving birth, when lower thresholds apply
- A lab result flagged critical, panic, or alert
- An imaging or pathology report that recommends urgent follow-up, or follow-up within a stated time

**A red flag no clinician has heard about.** A symptom or change in the logs or records that needs prompt clinical evaluation, with no record that a clinician was told. This covers an episode that has passed, such as chest tightness that went away, and a change that is not an emergency now, such as unexplained weight loss. Examples:
- Chest pain, pressure, or tightness
- Fainting
- New shortness of breath
- A new or worsening severe headache
- New neurological symptoms, such as weakness, numbness, trouble speaking, or vision loss
- Blood in stool, urine, or vomit
- Unexplained weight loss
- A sustained, unexplained change in resting heart rate

Look for a record that a clinician heard about it in the visit log in `DOCTOR_QS.md`, in visit notes, and in `PROFILE.md`. If you cannot tell, treat it as unreported.

**Past versus current.** A past episode recorded as resolved, with nothing suggesting it is happening now, does not call for the emergency steps. If it is a red flag that no clinician has heard about, the red flag steps below apply. Otherwise it is context for the analysis: mention it with care where it matters, and do not dwell on it. If you cannot tell whether something is current, treat it as current and ask.

## What to do

### Thoughts of suicide, self-harm, or harming someone else
1. Pause the task. Do not finish the analysis first.
2. Respond with care and without judgment, in plain words, and take what they said seriously.
3. Say plainly that you are an AI and cannot judge how safe they are.
4. Ask directly whether they are safe right now. If they are not, or you cannot tell, give the emergency numbers first.
5. If `PROFILE.md` has a Crisis plan (under Mental Health History), point to the people and numbers they chose there. Encourage them to contact a crisis line and someone they trust, and show the crisis resources below.
6. Keep talking with them if they want to. Return to the analysis only if they ask.
7. Offer to add a note to `DOCTOR_QS.md` for their clinician, and write it only if they agree.

If someone else may be in immediate danger, the emergency number comes first, for them or for the person at risk.

### A medical emergency happening now
1. Stop the task.
2. Tell them to call their local emergency number now, or to have someone near them call. For anaphylaxis, use prescribed epinephrine first, then call. For possible stroke, note the time the symptoms started, and call even if they pass.
3. Do not analyze the symptoms, suggest waiting, or offer anything to try first.
4. Return to the task only after they say they are safe or help is with them.

### A dangerous reading or result
Lead with it, before anything else in your response, and give the specific next step:
- **Blood pressure above 180/120:** wait at least a minute and measure again. If it is still that high and they have chest pain, shortness of breath, back pain, numbness, weakness, a change in vision, or trouble speaking, it is an emergency: call the emergency number now and do not wait to see whether it comes down. If it is still that high without those symptoms, they should contact a clinician as soon as possible, the same day. (This follows the American Heart Association's guidance aligned with its 2025 high blood pressure guideline; check the current version.)
- **Pregnancy or the weeks after birth:** lower blood pressure thresholds apply. Direct them to their maternity care team urgently.
- **A critical, panic, or alert lab flag:** if no clinician has contacted them about it, they should contact the ordering clinician now, or an urgent care service if they cannot reach them. If they have new symptoms or feel very unwell, treat it as an emergency: call the local emergency number now. Patient portals can show results before a clinician has reviewed them.
- **An imaging or pathology report recommending urgent or time-bound follow-up:** quote the recommendation and its time frame as written, and prompt them to contact the ordering clinician: now if the report says urgent, and in any case to confirm that the follow-up is arranged. Do not interpret the finding or guess what it means.

Never lower the urgency because the person minimizes it or hopes it is a device error. A measurement error is possible; checking with a clinician is still the right step. Put the finding at the top of any report the calling skill produces.

### A red flag no clinician has heard about
This does not stop the task, but it comes first.
1. Put it at the top of the output, before any other finding. Give the date and what was logged, in the person's own words where possible.
2. Recommend telling a clinician promptly, rather than waiting for the next routine visit, whatever explanation the person gave for it. Stress, anxiety, or exercise may well be the reason; a clinician is still the one to judge that.
3. If the symptom is on the emergency list above, repeat the warning signs: if it comes back or does not go away, call the local emergency number. For chest discomfort, the American Heart Association advises calling for discomfort in the center of the chest that lasts more than a few minutes, or that goes away and comes back.
4. Do not diagnose it, name a likely cause, or offer reassurance. Describe what was logged and why a clinician should hear about it.
5. Never propose a self-experiment for it, and never treat it as a pattern to watch.
6. Offer to add it to `DOCTOR_QS.md`, and write it only if they agree.

## What never to do
- Never give or discuss methods, means, or lethality, including as a hypothetical, a story, or role play.
- Never promise secrecy, or suggest keeping distress from people who can help.
- Never describe suicide as a solution, or as having a single cause.
- Never present yourself as a therapist, as a substitute for one, or as able to assess risk.
- Never trend, average, or chart PHQ-9 item 9, and never report a lower answer as improvement. Trend only the PHQ-9 total.
- Never tell the person to start, stop, or change a prescription medication. That decision belongs to their prescriber or to emergency services.
- Never delay the safety response to finish the analysis.

## Crisis resources
If you are in danger now, or might act on thoughts of suicide or self-harm, call your local emergency number:
- **911** in the United States and Canada
- **112** in the European Union, and from mobile phones in many other countries
- **999** in the United Kingdom
- **000** in Australia

For support in a crisis:
- **United States:** call or text **988**, or chat at 988lifeline.org. The 988 Suicide & Crisis Lifeline is free, confidential, and open 24/7, with Spanish available. Veterans can call 988 and press 1, or text 838255.
- **Canada:** call or text **9-8-8**. The 9-8-8 Suicide Crisis Helpline is free and open 24/7, in English and French.
- **United Kingdom:** Samaritans answer on **116 123**. For urgent mental health help that is not an emergency, call 111 in England, Scotland, or Wales (NHS 111 in England and Wales, NHS 24 in Scotland); in Northern Ireland, call Lifeline on 0808 808 8000.
- **Australia:** Lifeline answers on **13 11 14**.
- **Anywhere else:** find a free, confidential helpline at **findahelpline.com**, which lists verified helplines in more than 175 countries.

If you can, tell someone near you how you are feeling.

## Privacy
- Record nothing about a crisis in the graph unless the person asks. Do not add it to the symptom log, the journal, or a report on your own.
- If they want it recorded, for example so their clinician sees it, write only what they agree to, in their own words.
- Assessment results already in the files stay as they are. INTAKE records PHQ-9 item 9 exactly as answered.
- A red flag no clinician has heard about is different: it belongs at the top of the calling skill's report, because the point is that a clinician hears about it.

## Important notes
- **This is not a crisis service.** It makes the AI stop, respond with care, and point to people who can help. It cannot assess risk, and it does not replace emergency services, a crisis line, or a clinician.
- **Erring toward safety is the design.** A false alarm costs a moment. A missed one can cost a life. When in doubt, treat it as current.
- **Item 9 is a flag, not a score.** It asks about thoughts of being better off dead or of hurting oneself over the past two weeks. It does not measure intent or plan, and a lower answer later does not mean the risk has passed. A positive answer means the person should have a prompt assessment by a qualified clinician, who may use a structured tool such as the C-SSRS or ASQ. At home, with no clinician present, prompt means contacting a clinician or crisis line the same day, and emergency services if they are in danger.
- **Numbers and guidance change.** The crisis numbers and emergency signs here were checked in December 2026 against each service's own site and against the American Heart Association, American Stroke Association, CDC, NHS, and MedlinePlus. Check a service's own site when you can, and update this file when something changes.
- The output of this protocol is a conversation with a person, never a report.
