---
name: execute
description: Vibe workflow Step 4.1 — load the phase context, check the branch, then execute one phase and stop before any merge
disable-model-invocation: true
argument-hint: <phase number> [pause] [subagents]
model: sonnet
effort: medium
---
Execute one phase of this project. Arguments: $ARGUMENTS
(The phase number, then optionally the words "pause" and "subagents".)

1. Context. Read (CLAUDE.md is already loaded): docs/PROJECT_STATE.md, the phase file in docs/plans/, the spec files listed at the top of that plan, docs/ARCHITECTURE.md, and docs/ux/ + PRODUCT.md + DESIGN.md if the plan says UI: yes.

2. Branch (only if the project uses Git). If the plan file is missing or an earlier phase is not validated yet, create no branch and go to step 3, which stops there. If the current branch is main or master, create feat/[phase-name] in the main folder with `git switch -c`. This workflow does not use worktrees, so skip the using-git-worktrees skill. If there are uncommitted changes that do not belong to this phase, stop and tell me.
   If the project does not use Git, skip every Git step in the Superpowers skills and have the final reviewer read the changed files directly.

3. Summary. When the context is read and the branch is ready, check these five points. I use them to see that you loaded the right context.
   - **Project:** what it is, in one sentence
   - **Phase:** its number and name, and what it covers
   - **Watch out:** the known issues and locked decisions that matter for this phase, or "none"
   - **Branch:** the current branch, or "no Git"
   - **Progress:** "not started", or, if an earlier chat already started this phase, the tasks it completed, the task you will resume at, and any uncommitted work it left. Read this from `.superpowers/sdd/[plan name]/progress.md` (Git ignores it, so `git status` does not show it), and compare it with `git log`

   Then:
   - If my arguments contain "pause", send me the five points as a list, each line starting with its label, and end your turn there. Wait for my OK.
   - If the plan file is missing, or PROJECT_STATE.md shows an earlier phase that is not validated yet, send me the same list, end your turn there and ask me what to do.
   - Otherwise tell me the phase, the branch, the progress and the main thing to watch out for in one or two sentences, then continue straight to step 4. Messages sent while you keep working can reach me shortened, so the full list is only for the two cases above.

4. Execute with the superpowers executing-plans skill (Native, sequential). If my arguments contain "subagents", use subagent-driven-development instead. Work on this phase only.
   Finish and commit one task before you start the next, in the order of the plan. Each task has its own commit, even when several tasks change the same file: add only what the current task needs.
   Create and change project files with the Write and Edit tools, not with shell commands or scripts. The hooks for formatting and design checks only run on those two tools.
   To try the app, start your own server on a free port, reachable only from this computer (127.0.0.1). Do not open an address where I may already use the app, such as a server I started: my own data can be there. Stop every server you started before the task ends, and check that its port is free again.
   Subagents do not see these instructions: when you use them, copy the rule about Write and Edit and the rule about servers into each brief.
   This phase also includes the items under "Known issues / deferred items" in PROJECT_STATE.md that are due in it, even when the plan has no task for them: do each one test-first, as its own task, at the point where the item says it is needed. Where "Key decisions" contradicts the plan, follow "Key decisions": it is more recent.
   Where the Superpowers skill asks for the most capable model, such as for the final review, use Opus and name it explicitly. Use Fable only if I ask for it: it can need paid usage credits.
   If the plan says UI: yes, follow DESIGN.md and docs/ux/, and make the screens look polished, not only functional: typography, spacing, hierarchy, and hover, focus, empty, loading and error states.

5. Stop after the final review and its fixes. This replaces the last step of the Superpowers skill: do not use finishing-a-development-branch, and do not merge, push or open a pull request. The phase is validated in a fresh chat first; the merge happens in Step 6. Keep the `.superpowers/sdd/[plan name]/` folder: /vibe:close-phase reads it.
   End with the complete "Rulings I made" and "Deferred minors" lists, then tell me to run /vibe:close-phase in this same chat.
