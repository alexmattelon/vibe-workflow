---
name: bug
description: Vibe workflow debugging — bug description, systematic debugging, verification, state note, commit
disable-model-invocation: true
argument-hint: "[short symptom]"
---
Symptom (may be empty): $ARGUMENTS

1. Make sure you have the symptoms (exact error or behaviour) and the steps to reproduce. Look in the code and logs first, then ask me in ONE message for whatever is still missing. Mention that I can also add my hypotheses and what I already tried, but that both are optional. If I give hypotheses, treat them as leads to check, not as facts. If the code already shows a clear cause that fits the symptom, go on without asking, and in step 6 ask me whether it is what I saw.
2. If Git is used and the current branch is main or master, create fix/[short-slug] in the main folder. If I am already on a feature branch, stay on it.
3. Use systematic-debugging: reproduce with a failing test first, trace the root cause, minimal fix only.
4. Use verification-before-completion to confirm the fix (full test suite, no regressions, original symptom gone). If the bug shows in the running app, repeat the steps there too, on your own server and with test data, then stop the server. If you cannot, say so.
5. Add an entry under ## Session notes in docs/PROJECT_STATE.md: bug, root cause, fix — 3 lines max. If the bug was listed under ## Known issues / deferred items, remove it from that list. If the file goes over 100 lines, move its oldest session notes to docs/history.md.
6. Show me the root cause and the fix. After my OK, and if Git is used, commit only the files of this fix: "fix: [short description]". If you created a fix/ branch in step 2, offer /superpowers:finishing-a-development-branch. That branch can be merged without /vibe:validate: step 4 is its validation, and a rule in CLAUDE.md about validating before a merge is for phase branches.

If two hypotheses have failed, stop before you prepare a third one or another check. Say in a few lines what is ruled out and what you would try next, then let me choose: /intent:philosopher (Design with Intent) to reframe the problem, or your next check.
If the problem is the workflow itself (a Superpowers skill skipping steps, looping, ignoring instructions), use diagnosing-superpowers instead of steps 2–6.
