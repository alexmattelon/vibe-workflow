---
name: takeover
description: Vibe workflow — take over an existing project by rebuilding its specs, architecture, CLAUDE.md and PROJECT_STATE.md from the code
disable-model-invocation: true
argument-hint: "[what you plan to do with the project]"
---
This project was not built with the Vibe Coding Workflow. Rebuild the documents the workflow needs, describing the project as it exists today. Do not change any code.
What I plan to do next (may be empty): $ARGUMENTS

T1 — Audit. Read the folder structure, entry points, config files, package manifests and existing documentation, then the main code paths of each module. Skip generated files and dependencies. Give me a plain-language summary: what the project does; technologies with exact versions; structure; deployment, and whether there is direct server access or only FTP/SFTP; what is unfinished or broken; what documentation exists. In the same message, ask me whether to use Git for this project, and anything the code cannot tell you. Wait for my corrections.

T2 — Specs. If Git is used and the current branch is main or master, first create the branch docs/takeover in the main folder (no worktree); every document of this takeover goes there. Write one file per module or feature area in docs/specs/: purpose and users, features that exist, known missing or incomplete parts, constraints (server access, third-party dependencies, legacy decisions). Describe what is there, not what was intended. Wait for my review.

T3 — Architecture. Write docs/ARCHITECTURE.md, under 300 lines: folder structure, data model, API design, key dependencies and why they exist, decisions that cannot easily change, technical debt. Wait for my review.

T4 — CLAUDE.md. The section templates are in two other skills of this plugin; use their wording so that every project has the same file, and write the project name wherever they contain the arguments placeholder:
- ${CLAUDE_PLUGIN_ROOT}/skills/bootstrap/SKILL.md, step 3: base layer
- ${CLAUDE_PLUGIN_ROOT}/skills/context/SKILL.md, step 1: project layer
If a CLAUDE.md already exists, first save any roadmap, task or phase list it contains, word for word, in docs/PLAN_DRAFT.md, and keep the project rules that are still true. Show me the old and new versions before replacing it. Target: under 200 lines.

T5 — State. Create docs/PROJECT_STATE.md from the template in step 2 of the context skill, with these differences: "Phase completed" is "none — existing project taken over on [date]", "What has been done" summarises what works today, and "Known issues / deferred items" lists everything found in the audit. Show me T4 and T5 together and wait for my approval.

T6 — Existing design (only if there is a user interface). Run /impeccable init, then /impeccable document. Then use /intent:evaluate (Design with Intent) on the main flows and save the report as docs/ux/evaluation.md. List the problems, do not fix them. Add the main ones to the known issues in docs/PROJECT_STATE.md. Then summarise the three documents, and wait for my review before T7.

T7 — Tooling (optional). Compare the project with ${CLAUDE_PLUGIN_ROOT}/skills/context/SKILL.md, step 3: formatter and linter, .claude/settings.json with the formatting hook and permissions, .gitignore. If Git is used, also check that .gitignore covers .env and .env.*. If nothing is missing, say so in one line and go on to T8. Otherwise list what is missing, propose to add only that, and wait for my answer. No is a normal answer: then go on to T8.
- Use the formatter and linter the project already has. Propose new ones only if it has none: each is a dependency.
- Never format existing files. If some do not follow the formatter's rules yet, tell me that the hook will reformat a whole file the first time you edit it.

T8 — If Git is used, commit the new documents, including PRODUCT.md, DESIGN.md and .impeccable/design.json if they exist: "docs: retrofit workflow onto existing project". If T7 added tooling, commit it separately: "chore: add workflow tooling". Go on to T9 in the same reply.

T9 — Recommend where to enter the workflow, based on what I plan to do:
- Fix bugs only: /vibe:bug
- Small change: /vibe:quick
- Self-contained feature: /vibe:architecture [feature] (after /vibe:ux if it adds screens), then /vibe:plan [feature]
- New module, major refactor or rewrite: /vibe:brainstorm
- Maintenance across several areas, or a roadmap saved in docs/PLAN_DRAFT.md: /vibe:plan [scope]
Tell me to start it in a new chat. If you created docs/takeover, also offer /superpowers:finishing-a-development-branch in this chat: the branch has to be merged first, because the next step starts from a main branch that contains these documents. It can be merged without /vibe:validate: I reviewed each document, and a rule in CLAUDE.md about validating before a merge is for phase branches.
