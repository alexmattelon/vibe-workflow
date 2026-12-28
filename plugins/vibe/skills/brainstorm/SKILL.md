---
name: brainstorm
description: Vibe workflow Step 2.1–2.4 — brainstorm the whole project (or a new feature) into one spec file per feature area
disable-model-invocation: true
argument-hint: "[short:] <what you want to build>"
---
Use the superpowers brainstorming skill. I want to build: $ARGUMENTS

Let's work out the full spec before touching any code. These project rules replace the matching defaults of the skill:

- If docs/ux/strategy.md exists, read it first: the problem, audience and positioning are already decided there. If docs/specs/ already has files, read them and docs/ARCHITECTURE.md: this is an addition to an existing project.
- Unless my text starts with "short:", question me until every decision is settled. This replaces asking one question at a time:
  - Ask in rounds. In each round, group all the questions you can ask now, numbered, and keep those that depend on another answer for a later round.
  - Give your recommended answer to each question, and why, so that I can reply "yes" or correct it.
  - Challenge my answers when they are vague, risky or contradict each other.
  - Look up facts yourself. Ask me only for decisions.
  - Stop when nothing is left to assume. Then list every decision from all the rounds, including what happens when something fails or is refused, and wait for my OK before writing the specs.
- If it starts with "short:", ask only the questions whose answer changes what gets built, one at a time.
- Cover all the features before writing any architecture or implementation.
- The design docs are the files in docs/specs/, one per feature area (e.g. tracking.md, reports.md, export.md). Do not create a separate design doc elsewhere.
- Keep system architecture out of the specs: it is decided once, in the next step. Do not split the work into phases: that happens at the planning step.
- After each feature area is approved, move to the next one. Do not use the writing-plans skill, even once all specs are approved.

Make sure these are settled, by asking me or proposing options:
- Technology stack (nothing is decided unless I said so)
- Deployment environment: do I have direct SSH/shell access to the server, or are the project files on a remote server I reach through an FTP/SFTP mount?
- Any other infrastructure constraint that affects how commands are run

When all specs are written, show me the list of files and wait for my approval. Then, if Git is used, commit docs/specs/: "docs: add project specs".

Then tell me the next step: /vibe:ux if the project has a user interface, otherwise /vibe:architecture.
