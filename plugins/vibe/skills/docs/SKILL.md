---
name: docs
description: Vibe workflow Step 7 — bring the project docs up to date with what was built, then write the user-facing documentation
disable-model-invocation: true
argument-hint: "[audience, e.g. end users, developers, admins]"
---
Write the documentation of this finished project. Audience (may be empty): $ARGUMENTS

1. Read docs/PROJECT_STATE.md, docs/specs/, docs/ARCHITECTURE.md and the code. List what is outdated, incomplete or missing in docs/ compared with what was really built. Wait for my OK. Then, if Git is used and the current branch is main or master, create the Git branch `docs/project-documentation` (no worktree), and update those files.
2. Propose the documentation this project needs, choosing only what is useful: README, getting started, user guide, API or command reference, configuration, troubleshooting. In the same message, ask me what is missing: audience, format (Markdown by default), language. Wait for my answer.
3. Write it. README.md goes at the project root, the rest in docs/guide/. Write for the chosen audience, starting with what the reader wants to do. Describe only what exists in the code.
4. Check it: run every install step, command and code example you can, and compare every option, route and screen name with the code. Fix what is wrong, and tell me what you could not check.
5. Update docs/PROJECT_STATE.md: add a 2-line entry to ## Session notes, and remove from ## Known issues / deferred items what this work solved. If the file goes over 100 lines, move its oldest session notes to docs/history.md.
6. Show me the list of files and wait for my approval. If Git is used, commit: "docs: add project documentation", then offer /superpowers:finishing-a-development-branch. This branch can be merged without /vibe:validate: step 4 is its validation, and a rule in CLAUDE.md about validating before a merge is for phase branches.
