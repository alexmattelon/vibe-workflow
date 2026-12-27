---
name: architecture
description: Vibe workflow Step 2.6 — propose 2–3 system architectures from the specs, then write docs/ARCHITECTURE.md
disable-model-invocation: true
argument-hint: "[feature or change, for an existing project]"
---
Feature or change (empty = the whole project): $ARGUMENTS

1. Read docs/specs/, and docs/ux/ if it exists.
2. Propose 2–3 system architectures. For each one, outline: folder structure, data model, API design, core modules and data flow, and what it trades off. Then recommend one, with a justification based on the constraints in the specs. Wait for my choice.
3. Write docs/ARCHITECTURE.md with the chosen architecture and the reasons for it. Keep it under 300 lines, because it is read at every session start; put deep detail in docs/architecture/ and link it. Wait for my approval.
4. If Git is used, commit: "docs: add architecture design".

If docs/ARCHITECTURE.md already exists, this is a change to a running project: read it first, propose 2–3 ways to fit the change into it, and update the affected sections instead of rewriting the file. Say which locked decisions in CLAUDE.md the change touches, and update them after my approval.

Then tell me the next step: /vibe:context for a new project, or /vibe:plan if CLAUDE.md already has a "## Project context" section.
