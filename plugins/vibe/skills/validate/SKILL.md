---
name: validate
description: Vibe workflow Step 5.0–5.5 — validation ritual, optional code review, running the app, spec validation, fixes and record, in a fresh chat
disable-model-invocation: true
argument-hint: <phase number, or "polish"> [review]
---
Validate this work: $ARGUMENTS
(A phase number or the word "polish", then optionally the word "review".)

5.0 — Ritual. CLAUDE.md is already loaded.
- For a phase number, read: docs/PROJECT_STATE.md, the phase file in docs/plans/, the spec files it lists, docs/ARCHITECTURE.md, and docs/ux/ + PRODUCT.md + DESIGN.md if the plan says UI: yes.
- For "polish", there is no plan file. Read: docs/PROJECT_STATE.md (the design polish entry lists what was approved and changed), docs/ux/, PRODUCT.md, DESIGN.md, and, if Git is used, the changes on this branch compared with main. The expected result is: every approved change is done, and features and behaviour are otherwise unchanged.
Confirm in 3 bullets: what the work was supposed to deliver, what PROJECT_STATE.md says was built, known issues. Wait for my OK.

5.1 — Only if my arguments contain "review": use requesting-code-review on everything done in this work against the listed specs and docs/ARCHITECTURE.md. Report by severity (🔴 critical / 🟡 major / 🟢 minor). Wait.
5.2 — Then use receiving-code-review to evaluate those issues and fix the valid ones with minimal changes. Nothing outside the reported issues.

5.3 — Validation. Do not fix anything yet.
a. Run it. Run the full test suite, then start the app (or call the CLI, API or library) and go through each done condition of the plan, plus at least one error case per flow. For a user interface, use a browser or simulator tool if you have one; otherwise give me a short click-through checklist and wait for my results. Use test data on your own server and a free port, reachable only from this computer (127.0.0.1), never an address where I may already use the app. Stop that server when you are done, and check that it is stopped.
b. Compare with the listed specs and docs/ARCHITECTURE.md.
c. Check the Rulings, Deferred minors, Failed or untested, and Assumptions recorded in PROJECT_STATE.md: say which ones should change.
Report: what you ran and what you saw; what is implemented correctly; what is missing or incomplete; what deviates; risks or bugs introduced; what you could not run. Wait for me.

5.4 — Fix the issues I approve with minimal changes, nothing outside them. Then run the full test suite again and repeat the checks from 5.3a that the fixes touch.

5.5 — Record the result in the entry for this work in docs/PROJECT_STATE.md, even if there was nothing to fix: the issues found and fixed, the ones left and why, and what was not tested. Under ## Current status, write that the /vibe:validate checks are done and what comes next, but keep the work marked NOT yet validated: only /vibe:finish changes that. If the file goes over 100 lines, leave it: /vibe:finish moves the older notes. The next step may run in a new chat that can't see this one.

Do not commit anything in this skill, including the fixes from 5.2 and 5.4: /vibe:finish commits them all at once.

Finally: if this is a phase and its plan says UI: yes, tell me to run /context, then /vibe:design-review [N]: in this chat if it is less than about half full, otherwise in a new chat with the same model. Otherwise tell me to run /vibe:finish.
