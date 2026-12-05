---
name: meeting-to-protocol
description: Transform a doctor visit transcript into PHG file updates, calendar events, and tracked follow-ups. Use after a medical appointment when the user wants the visit processed into their health graph.
---

Read `skills/workflows/MEETING_TO_PROTOCOL.md` at the root of this repository (not inside this skill's folder) and execute the workflow as specified. This workflow works from a pasted transcript, the user's notes, or an after-visit summary, or from the Granola connector (meeting transcripts) when it is connected. Gmail, Google Calendar or Fantastical, Linear, and Apple Reminders are optional enhancements; the workflow degrades gracefully without them. Follow the phase-by-phase instructions in the workflow file and save outputs to the locations it specifies.
