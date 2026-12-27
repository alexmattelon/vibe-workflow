---
name: context
description: Vibe workflow Step 2.7 — add the project layer to CLAUDE.md, create PROJECT_STATE.md, set up formatter/linter hooks and permissions
disable-model-invocation: true
---
Read docs/specs/, docs/ux/ (if it exists) and docs/ARCHITECTURE.md. Then do parts 1 and 2. In one message, show me the new sections of CLAUDE.md in full, a short summary of docs/PROJECT_STATE.md, and your proposal for part 3. Ask me to check the locked decisions, because later sessions follow them. Wait for my approval before doing part 3.

1. CLAUDE.md — replace the "## Docs" placeholder comment with these sections. Do not touch any other section. If the project has no user interface, leave out the UX and Design lines under Project context.

## Stack
Exact technologies, versions and frameworks decided.

## Server access
- Direct SSH/shell access confirmed: "Can execute commands directly on server."
- Files on a remote server via FTP/SFTP mount: "Cannot execute commands on the server. For every command that must run on the server, output it as a numbered shell script block with a plain-language explanation, then ask me to run it and paste back the full output before continuing."
- Unclear: "Server access not confirmed — ask before running any command."

## Project context
- Specs: docs/specs/ — one file per feature area; read the ones listed in the current plan before any implementation task
- Architecture: docs/ARCHITECTURE.md — never deviate without explicit approval
- Plans: docs/plans/ — not generated yet
- State: docs/PROJECT_STATE.md — read at the start of every session
- UX: docs/ux/ — read before any UI task
- Design: PRODUCT.md and DESIGN.md — read by Impeccable

## Architecture decisions (locked)
Every hard technical decision that must not drift across sessions.

Output the total line count of CLAUDE.md (target: under 200).

2. docs/PROJECT_STATE.md — create it:

# Project state
<!-- Keep this file under 100 lines. Older session notes move to docs/history.md -->

## Current status
- Phase completed: none
- Next phase: (plans not yet generated)

## What has been done
- Specs: docs/specs/ ✅
- Architecture: docs/ARCHITECTURE.md ✅
- CLAUDE.md enriched ✅
- Plans: docs/plans/ not yet generated

## Key decisions
[Stack, auth, deployment, server access…]

## Known issues / deferred items
None yet.

## Session notes
[When this file goes over 100 lines, the notes of validated phases move to docs/history.md]

3. Tooling for the chosen stack — propose, then wait for my approval (each new tool is a dependency):
   a. A formatter and a linter for this stack, with their config files.
   b. .claude/settings.json (merge if it exists):
      - a PostToolUse hook on Write|Edit that runs the formatter on the edited file (fast; never the full test suite). Hooks receive JSON on stdin; read .tool_input.file_path from it with jq if it is installed, otherwise with the runtime this stack already uses
      - with that hook, one line in CLAUDE.md under Stack: "Create and change files with the Write and Edit tools, not with shell commands: the formatting hook only runs on those two tools."
      - permissions.allow rules for this project's test, lint and format commands only
   c. If Git is used, add the stack's dependency and build folders to .gitignore.

4. If Git is used, commit: "docs: add project context, state file and tooling"

Then tell me to run /vibe:plan.
