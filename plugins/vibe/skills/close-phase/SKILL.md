---
name: close-phase
description: Vibe workflow Step 4.3 — record the executed phase in PROJECT_STATE.md before validation
disable-model-invocation: true
model: sonnet
effort: medium
---
Update docs/PROJECT_STATE.md for the phase executed in this chat. Set its status to: executed, NOT yet validated. Do not write whether the branch is merged or pushed: that changes right after, and Git already shows it.

Under ## Session notes, add an entry for this phase with these five parts. Write "none" for an empty part.
- Built: what now exists
- Rulings: every item from the "Rulings I made" list, each with its reason and what it costs if wrong
- Deferred minors: every item from the "Deferred minors" list
- Failed or untested: tests that fail or are skipped, and anything you did not run
- Assumptions: what you decided without asking me

Copy the two lists in full, even if the file goes over 100 lines: /vibe:finish shortens it after validation. The validation chat cannot see this chat, so what you leave out is lost.
Then compare your entry with the lines containing "Ruling", "minor", "finding" or "PROJECT_STATE" in `.superpowers/sdd/[plan name]/progress.md`, if that file exists, and add what is missing. This matters most when this chat was compacted: a summary can drop items from the two lists.

Also add decisions that affect later phases to ## Key decisions, and known problems to ## Known issues / deferred items.

If Git is used, commit only this file: "docs: record phase [N] as executed, pending validation".

Then tell me: "Close this chat, open a new one with Opus at medium effort, and run /vibe:validate [N]."
