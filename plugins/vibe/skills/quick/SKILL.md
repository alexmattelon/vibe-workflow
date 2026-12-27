---
name: quick
description: Vibe workflow fast lane — triage a change and propose quick lane or full loop
disable-model-invocation: true
argument-hint: <describe the change>
---
Change I want: $ARGUMENTS

Triage first. Do not change anything yet.
Read docs/PROJECT_STATE.md and docs/ARCHITECTURE.md (and glance at the code areas involved). Then recommend one lane:

- Fast lane — only if all of these are true: fits in one session; touches no locked architecture decision; no new dependency; no new screen or user flow; no data model or migration change; no security-sensitive code (auth, payments, secrets).
- Full loop — otherwise. Say where to enter: /vibe:brainstorm for new features, /vibe:architecture for structural changes, /vibe:plan for known-scope work.

Answer with: the lane, 2–3 reasons, the files likely touched, and the main risk. Then wait for my decision.

If I accept the fast lane:
1. If Git is used, create branch feat/quick-[short-slug] from main.
2. Ask only the questions whose answer changes the result.
3. Write a short checklist plan in this chat (no plan file).
4. Implement with test-driven-development; run the full test suite, then try the change in the running app.
5. Check the result against the relevant spec file; if behaviour changed, update that spec file.
6. Add a 2-line entry to ## Session notes in docs/PROJECT_STATE.md. If this change solves something listed under ## Known issues / deferred items, remove it from that list. If the file goes over 100 lines, move its oldest session notes to docs/history.md.
7. If Git is used, commit with a conventional message, then offer /superpowers:finishing-a-development-branch. This branch can be merged without /vibe:validate: steps 4 and 5 are its validation, and a rule in CLAUDE.md about validating before a merge is for phase branches.
