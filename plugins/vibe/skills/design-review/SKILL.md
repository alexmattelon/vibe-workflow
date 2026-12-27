---
name: design-review
description: Vibe workflow Step 5.6 — UX and visual review of a UI phase
disable-model-invocation: true
argument-hint: <phase number>
---
Review the UI built in phase $ARGUMENTS.

If this phase was not validated in this chat, first read docs/PROJECT_STATE.md, the phase file in docs/plans/, docs/ux/, PRODUCT.md and DESIGN.md. If PROJECT_STATE.md does not show that the /vibe:validate checks were done for this phase, stop and tell me. Uncommitted changes are normal here: they are the validation fixes, and /vibe:finish commits them. Do not report again an issue that PROJECT_STATE.md says I chose to leave, unless it is worse than described there.

1. Use /intent:evaluate (Design with Intent) against docs/ux/ — heuristics, flows, anti-patterns, accessibility.
2. Use /impeccable critique on the screens built in this phase, naming each screen. Look at the rendered screens if you have a browser tool. Do both of its assessments yourself in this chat, without subagents: I chose this to save tokens. If it makes you start the report with a "DEGRADED" line, say next to it that this is expected.
Report both reviews in one list, by severity. Do not fix yet; wait for me.

Then fix the issues I approve with minimal changes. Change what the app does only where an approved issue needs it, and touch nothing else. If a fix changes a text or a rule written in docs/ux/ or DESIGN.md, update that file too. Run the full test suite again. Do not commit: /vibe:finish does it.

If DESIGN.md or .impeccable/design.json is missing, run /impeccable document to record the visual system from what was built. (A DESIGN.md created earlier with --seed has no design.json: it was written before any screen existed and needs this full scan.)

If both exist but DESIGN.md has changed since design.json was written, or Impeccable reports design.json as out of date, do not rebuild DESIGN.md: do the sidecar-only refresh described in Impeccable's document reference. It updates design.json to match DESIGN.md, then stamps it.

Record the result in the entry for this phase in docs/PROJECT_STATE.md, even if there was nothing to fix: the issues fixed, the ones I chose to leave and why, and what was not tested. Under ## Current status, write that the design review is done and that /vibe:finish comes next, but keep the phase marked NOT yet validated: only /vibe:finish changes that. This chat may be compacted before the next step, and the file is what remains.

Then tell me to run /vibe:finish.
