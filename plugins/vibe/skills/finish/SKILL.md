---
name: finish
description: Vibe workflow Step 5.7 — update and prune PROJECT_STATE.md, then commit the validated work
disable-model-invocation: true
---
1. Update docs/PROJECT_STATE.md: issues found, corrections made, deferred items; mark this phase (or the design polish) validated and complete; set the next phase, or "all phases complete". Do not write whether the branch is merged or pushed: that changes right after, and Git already shows it.
2. Keep it lean: if PROJECT_STATE.md is over 100 lines, move the full notes of validated phases to docs/history.md, oldest first, until it is under 100. The phase you just validated can move too. Append each note under a dated heading and leave one line in its place: the phase, what it built, and a link to docs/history.md. Before moving a note, copy any ruling that later phases still depend on to ## Key decisions, and any problem still open and any check never done to ## Known issues / deferred items. Similar ones can share a line.
3. Check docs/ARCHITECTURE.md is under 300 lines; if not, tell me which sections could move to docs/architecture/.
4. If the project has a formatter, run it on the files this work changed: the formatting hook misses files changed with shell commands. Then run the linter, if there is one, and the full test suite. If anything fails, stop and report.
5. If Git is used: list the changed and new files with git status, check that none is a .env or secrets file, then stage and commit them.
   - Phase: "feat: complete phase [N] — [short description]"
   - Design polish: "style: complete design polish"
6. Tell me the next step.
   - On a feature branch: Step 6 (/superpowers:finishing-a-development-branch).
   - If the project does not use Git: remind me to zip the project folder now, because the zip is my only restore point. Give me the command for my system, with the zip next to the project folder, not inside it, named [project]_phase[N]_done.zip (or [project]_polish_done.zip). Do not run it yourself.
