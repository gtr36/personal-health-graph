---
schema_version: "0.4.0"
type: skill
name: Upgrade
description: Bring an existing, filled-in Personal Health Graph up to a newer template release. Backs up the graph, replaces template-owned files with the new versions, adds the files, state-file sections, and fields the release lists as new without changing existing entries, applies documented migrations, verifies that nothing was lost, and reports what changed.
reads:
  - the user's graph folder (all files, including hidden folders)
  - the new release folder (all files, including hidden folders)
  - SCHEMA.md in the release folder (File Ownership and Version history sections)
  - CHANGELOG.md in the release folder
writes:
  - template-owned files in the graph (replaced from the new release, or removed when the release lists them as renamed or retired)
  - state files (new sections and empty fields, refreshed guidance comments, and schema_version and updated in frontmatter)
  - new files and directories introduced by the release
  - .gitignore and .claude/settings.json (merged, never reset)
default_range: not applicable
output_format: upgrade report
saves_to: reports/upgrade_YYYY-MM-DD.md
trigger: on demand, after downloading a new release
---

# Skill: Upgrade

> **Safety stop.** If anything the user says, or any recent entry in the files you read, suggests current thoughts of suicide, self-harm, or harming someone else, or symptoms of a medical emergency happening now, stop the task and follow `skills/SAFETY.md`. If you cannot open that file, tell the user to call their local emergency number now (911 in the US and Canada, 112 in the EU, 999 in the UK, 000 in Australia; in the US and Canada, call or text 988 for a mental health crisis), and do not continue the task.

## Purpose

New releases improve the methodology: better skills, corrected clinical guidance, new integration types. Your graph holds years of your data. An upgrade has to move the first forward without putting the second at risk.

This skill works in a fixed order (back up, classify, replace, add, merge, migrate, verify, report) and stops to ask whenever something does not fit the rules. It never analyzes, interprets, or edits your health data. Changes to your state files are limited to new empty sections and fields, refreshed template comments, and the frontmatter version and date, plus migrations you approve one at a time.

## Before you start (for the user)

1. Download the new release and unzip it into its own folder, separate from your graph. Never unzip it inside your graph.
2. Pause anything that might write to your graph during the upgrade, such as a sync app mid-sync or an editor with unsaved changes.
3. Open both folders in an AI tool that can read and write files, and say: *"Read skills/UPGRADE.md in the new release folder and upgrade my graph at [path to your graph]."* Run the copy in the new release, not the one in your graph: it knows the new structure.

The skill works best in a tool that can also run code, because exact copying and comparing is a job for code. Without code execution, it can still walk you through each step by hand.

If your graph is a git repository, read "If your graph is a git repository" at the end first.

## Instructions for LLM

Work in this order and do not skip ahead. If any step fails, or something does not fit the rules, stop and ask the user.

### Step 1: Identify the two folders and their versions

- **Graph folder:** the user's working graph. **Release folder:** the newly downloaded template.
- Confirm which is which by content: the graph has filled-in state files and dated logs; the release has blank templates. If both look like templates, or both look filled in, stop and ask.
- Read the template release and schema version from the Schema Version line of `MANIFEST.md` in each folder (the first release lists a single number, which is both). Take the graph's starting schema from its `MANIFEST.md`, never from its state files: each state file keeps the `schema_version` of the release that last changed it, so older values there are normal. If the graph's `MANIFEST.md` is missing or has no Schema Version line, stop and ask the user which release they installed.
- If the release is not newer than the graph, stop: there is nothing to upgrade.
- Read `CHANGELOG.md` and the Version history in `SCHEMA.md` in the release folder for every version between the two, and summarize for the user what will change. From those entries, note three lists for later steps: files renamed or retired (Step 4), state-file sections and fields added (Step 5), and items to check after upgrading (Step 9).
- Look for a copy of the old release, the one the graph's `MANIFEST.md` names: the graph's own git history, if it is a git repository that contains that release, or a download of it that the user provides. It is optional. When you have it, it is the old-release reference in Steps 4 and 5.
- Ask the user once: "Did you edit any of the template's own files, such as skills, AGENTS.md, CLAUDE.md, or READMEs?" Note the answer for Step 4. If you have the old-release reference, also compare each template-owned file in the graph with its version there, with code, and add every file that differs.

### Step 2: Back up the graph (no exceptions)

- Copy the entire graph folder, including hidden files and folders (names starting with a dot), to a sibling folder named `[graph folder name]-backup-YYYY-MM-DD` (add `-2`, `-3`, and so on if that name exists). Never put the backup inside the graph.
- Verify the backup: the same number of files, and every file identical. With code, compare checksums. Without code, compare file counts and total size and show the user both.
- If you cannot make or verify the backup, stop. Tell the user how to make one themselves (copy the folder in their file manager), and wait for them to confirm before going further.
- Nothing in the graph changes before this step succeeds.

### Step 3: Classify every file

Use the File Ownership section of the release's `SCHEMA.md`:

- **Template-owned:** the methodology and documentation files the release ships, which it replaces wholesale, plus any file that a version crossed lists as renamed or retired.
- **Merged:** files that carry template structure and user content: the ten state files, `.gitignore`, and `.claude/settings.json`.
- **User-owned:** the user's data. Never overwritten, moved, renamed, or deleted.

A file inside a template-owned folder that the release does not contain, and that no version crossed lists as renamed or retired, may be one the user created, such as a custom skill or its wrappers: it is user-owned. Any file the list does not cover is user-owned. Build the three lists and show the user the counts before changing anything.

### Step 4: Replace template-owned files

- Copy each template-owned file from the release into the graph, replacing the old version.
- Remove a file from the graph only if the CHANGELOG or Version history for a version crossed lists it as renamed or retired (for schema 0.4.0, the 13 wrapper folders in `.claude/skills/` whose names used underscores). The backup keeps it. List every removal in the report.
- Keep every other file in a template-owned folder that the release does not contain, list it under "Check these," and remove it only if the user asks.
- Files the user said they edited, and files that differ from the old-release reference, are still replaced. List them under "Check these" with their backup path, so the user can carry their edits forward.

### Step 5: Add what is new

- Copy in new state files, integration directories, READMEs, and templates that the graph does not have yet.
- For each of the ten state files, insert only the sections (`##` and `###` headings) and labeled field lines (such as `- **Height:**`) that the Version history lists as added in a version crossed. Put a new section, with its guidance comments and empty template rows, at the same relative position as in the release. Put a new field, empty, directly after the field that precedes it in the release.
- Do not insert any other release section or field that the graph lacks: the user may have deleted it, or renamed a placeholder heading such as `### For [Specialist] (next visit)`. Never insert a heading that contains a bracketed placeholder. List these differences under "Check these," and if you cannot tell whether something is new or was removed by the user, ask.
- Do not add rows to the user's tables; mention new template rows in the report instead.
- Never change, reorder, reformat, or delete existing content, including sections the release no longer has.
- Guidance comments (the `<!-- ... -->` blocks that explain a section and hold its copy-me template) are how new template fields reach the user. Give each section the release version of its guidance comment, including a section that has no comment left. Remove an old comment only if (a) after normalizing whitespace, it matches a comment in the same section of the release or of the old-release reference, or (b) its first line matches a comment in that section of the release and nothing in it looks like the user's own writing (names, dates, values, status or provenance notes, first-person notes). Keep every other old comment directly below the release's comment and list it under "Check these."
- If the release renamed a heading, do not rename the user's section; mention the rename in the report.
- Update `schema_version` and `updated` in the frontmatter of each state file you changed. Leave log files, integration files, and reports exactly as they are: they record the schema they were written under, and files from earlier schemas stay valid.

### Step 6: Merge `.gitignore` and settings

- `.gitignore`: start from the release version, then re-apply the user's own changes, such as state-file lines they uncommented to keep their data out of git, or rules they added. Never drop a rule that keeps personal data out of git.
- `.claude/settings.json`: keep every value the user set; add a key from the release only where the user has not set it. Never touch `.claude/settings.local.json`.

### Step 7: Apply migrations

Follow the migration notes in the release's `SCHEMA.md` Version history for every version crossed, oldest first. Show each migration to the user and get a yes before applying it. A version with no migration note needs none.

### Step 8: Verify nothing was lost

With code wherever possible:

- Every user-owned file in the backup exists in the graph and is byte-identical.
- For every state file: every line of the backed-up version outside guidance comments is still present in the upgraded file, in the same order.
- Every comment line in the backed-up state files is still present, except in old comments that Step 5 removed as template matches.
- New sections and fields, refreshed guidance comments, and the frontmatter `schema_version` and `updated` values are the only differences in state files.
- Every template-owned file in the graph is identical to the release version, and the only files removed are the ones the release lists as renamed or retired.

If any check fails, stop, tell the user exactly what differs, and offer to restore that file or the whole graph from the backup.

### Step 9: Write the upgrade report

Save to `reports/upgrade_YYYY-MM-DD.md`:

```
# Upgrade Report
**Date:** [date]
**From:** template [old release], schema [old schema]
**To:** template [new release], schema [new schema]
**Backup:** [full path to the backup folder] (verified: [method])

## What changed in this release
[Short summary from CHANGELOG.md, in plain language]

## Files
| Action | Count | Details |
|--------|-------|---------|
| Replaced (template-owned) | X | [list or "see below"] |
| Added (new in this release) | X | |
| Removed (renamed or retired template files; kept in the backup) | X | |
| State files with new sections or fields | X | [file: sections and fields added] |
| Guidance comments refreshed | X | [file: sections] |
| Merged (.gitignore, settings) | X | [what was kept, what was added] |
| User-owned, untouched | X | |

## Migrations
[Each migration applied, with the user's approval, or "None required"]

## Check these
- The previous version of every replaced file is in the backup at [full path to the backup folder].
- [Template files the user said they edited, or that differ from the old release, with their backup paths]
- [Files kept in template folders that the release does not contain; release sections and fields not inserted, and why; old comments kept; renamed sections; anything that did not fit the rules]
- [Entries that describe current state and lack a field this release added: active and as-needed medications with no Source or Monitoring line (or no Titration log where the dose has changed), and active multi-ingredient supplements with no Nutrients per day line. Never suggest adding fields to an experiment design after it started, or to past visit records.]
- [The items the Version history lists to check after upgrading, found with code where possible. Name the file and row; never copy a value or genotype into this report.]

## Verification
[Each Step 8 check and its result]

## Next steps
- Run MAINTENANCE to refresh the manifest and check the graph
- Re-run any analysis skills whose methodology changed in this release (listed in the changelog)
- Keep the backup until you are satisfied, then delete it yourself
```

## If your graph is a git repository

If you cloned the template with git and keep your data in the same repository, template changes and your personal data are mixed together. Commit your current state locally first, and never push a repository that holds personal data to a public remote. Pulling the new release directly can produce merge conflicts in your state files. The safer path is the same as everyone else's: download the release into a separate folder, run this skill, then commit the result locally.

## Important notes

- **Backup first, always.** No step that changes the graph runs before the backup is verified.
- **This skill never touches health data.** It does not analyze, correct, re-format, or re-interpret anything. If the new release changes how something should be interpreted, re-run the relevant analysis skill afterward; the old reports stay as they were written.
- **When in doubt, a file is user-owned.** The cost of keeping an obsolete file is a little clutter; the cost of overwriting a data file is lost history.
- **Restoring is simple.** The backup folder is a complete copy. If anything looks wrong, the user can delete the upgraded graph and rename the backup to take its place.
- **The backup is yours to delete.** This skill never deletes it.
