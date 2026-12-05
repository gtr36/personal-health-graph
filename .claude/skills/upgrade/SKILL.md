---
name: upgrade
description: "Upgrade an existing Personal Health Graph to a newer template release without touching the user's data: back up the graph, replace template files, add new sections to state files, apply documented migrations, and verify nothing was lost. Use when the user has downloaded a new version of the template, asks how to update their graph, or asks to upgrade."
---

Read `skills/UPGRADE.md` at the root of this repository (not inside this skill's folder) and execute the skill as specified. When the user has downloaded a newer release, run the UPGRADE.md that ships inside the new release folder, because it knows that release's structure. Never change the graph before the backup is verified, never overwrite a user-owned file, and save the upgrade report to the location specified in its `saves_to:` field.
