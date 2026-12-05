# CLAUDE.md

Guidance for Claude Code in this repository. The shared, tool-agnostic instructions live in `AGENTS.md` and are imported below, so Claude Code and every other AI agent follow the same rules. Put project rules in `AGENTS.md`; this file holds only what is specific to Claude Code.

@AGENTS.md

## Claude Code specifics

### Native skills and slash commands

Every PHG skill is a native Claude Code skill. The wrappers in `.claude/skills/<name>/SKILL.md` are thin pointers: each tells Claude to read and execute the canonical skill file in `skills/`. So:

- `/intake` runs `skills/INTAKE.md`
- `/health-memo` runs `skills/HEALTH_MEMO.md`
- `/physician-report` runs `skills/workflows/PHYSICIAN_REPORT.md`
- Claude can also invoke a skill on its own when a request matches the skill's description

Because the wrappers are committed, they also load in Claude cloud sessions that clone the repository. Those sessions see only what is committed, never a private local graph.

Skill names use hyphens as of v0.5.0. The older underscore commands in `.claude/commands/` (`/health_memo` and the rest) remain as aliases for one release and will be removed in v0.6.0.

**Naming note:** `skills/` (the human-readable methodology) and `.claude/skills/` (the Claude Code wrappers) are different layers. Canonical content lives only in `skills/`, so a skill can change without its wrappers changing.

**New skills** need a wrapper here and a matching one in `.agents/skills/`, each with an auto-trigger `description:` (see the existing wrappers), and never a copy of the skill content.

### Memory

`.claude/settings.json` turns off auto memory for this folder, so health details from a session are not copied into memory files outside it. To turn it back on for your own copy, add `"autoMemoryEnabled": true` to `.claude/settings.local.json`, which overrides the shared file, stays on your machine, and is gitignored here. Settings managed by an organization override both.

Auto memory off does not stop Claude Code from keeping session transcripts on your computer; it deletes them after its retention period. If auto memory was ever on while you worked here, review the memory files it kept (under `~/.claude/projects/` by default) and delete anything you do not want.

### Scheduled runs

MAINTENANCE can run on a schedule from the Claude desktop app's local scheduled tasks, set to run only on this computer, which can read your local files. Leave the per-run worktree option off: a new worktree does not contain gitignored health files. Cloud scheduled tasks and other Claude cloud sessions run on a fresh clone of a GitHub repository and cannot see a private local graph. Never push a graph to make a cloud schedule work.

### Cowork

Cowork tasks on current Claude plans run on Anthropic's servers and copy in the files a task needs from a connected folder. Cowork's skills come from your Claude account rather than this folder, so in Cowork, ask Claude to read the skill file directly (for example, "Read skills/INTAKE.md and run it"). For work that runs on your own computer, use Claude Code.
