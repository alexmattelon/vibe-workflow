---
name: plan
description: Vibe workflow Step 3 — cut the specs into phases and write one plan file per phase, then link them
disable-model-invocation: true
argument-hint: "[scope of the work, for an existing project]"
---
Scope (empty = the whole project): $ARGUMENTS

Use the superpowers writing-plans skill, with these project rules. The execution method is already chosen: Native, started later with /vibe:execute. Do not ask me to choose one. This chat produces plan files only: the first implementation of any phase, including a trial or throwaway version outside the project, is written by /vibe:execute. Check the plans, and the tests in them, by reading.

1. Read docs/specs/, docs/ux/ (if it exists) and docs/ARCHITECTURE.md. If a scope is given, plan only that work, not the existing codebase. If docs/PLAN_DRAFT.md exists, start from it: drop what is already done, add what is clearly missing, and tell me what you dropped.
2. Propose the list of development phases (name, goal, which spec files each phase implements, relative size: small, medium or large). Wait for my approval of the list.
3. Write the first plan file in docs/plans/ (e.g. docs/plans/01-auth-scaffold.md). Wait for my review: it sets the level of detail for the others. Each plan file must start with these two lines, before the Superpowers header:
   Specs: [the docs/specs/ files this phase implements]
   UI: yes/no
4. Write all the other plan files without stopping. Then check them together: every spec requirement belongs to a phase, and the names and interfaces a phase uses match what an earlier phase produces. Give me a short summary per plan and wait for my review.
5. When all plans are approved:
   - In CLAUDE.md ## Project context, replace the Plans line with: "- Plans: docs/plans/ — read the current phase file before starting any phase"
   - In docs/PROJECT_STATE.md, mark plans as generated, set "Next phase" to the first plan file, and list under "Known issues / deferred items" everything we agreed to leave out of the plans or do after the last phase, one line each with the reason.
6. If Git is used, commit: "docs: add phase plans, update CLAUDE.md and PROJECT_STATE"
