---
name: polish
description: Vibe workflow — final design polish of the whole interface before documentation (UI projects)
disable-model-invocation: true
---
Polish the whole interface, using docs/ux/, PRODUCT.md and DESIGN.md as the reference.

1. If Git is used and the current branch is main or master, create feat/design-polish in the main folder.
2. Run /impeccable audit on the whole interface. It reports accessibility, performance, theming, responsive and implementation issues without changing code.
3. Show me two lists and wait for my choice:
   - Audit issues, by priority (P0 to P3)
   - Visual and copy refinements you recommend, screen by screen
4. Fix the audit issues I approve, using the Impeccable command the audit suggests for each. These fixes may touch code, but keep features and user flows as they are.
5. Run /impeccable polish for the refinements I approve. Make the visuals look clearly better, not just tidier: typography, spacing, hierarchy, colour, states and motion, within DESIGN.md.
6. Run /impeccable audit again in full, on the screens as they are now, and look for problems the changes brought as well as the ones you fixed. Compare the scores with step 2. Run the full test suite.
7. If a change affects a text or a rule written in docs/ux/ or DESIGN.md, update that file. If .impeccable/design.json exists and is older than DESIGN.md, do the sidecar-only refresh described in Impeccable's document reference: it updates design.json to match DESIGN.md, then stamps it.
8. Add a "Design polish" entry under ## Session notes in docs/PROJECT_STATE.md: what I approved, what changed, what is left, both audit scores. Name each approved item in a few words, not only by its number: the validation chat cannot see the two lists. Mark it: executed, NOT yet validated. If Git is used, commit: "style: polish interface".

Then tell me to open a new chat and run /vibe:validate polish, then /vibe:finish, then, if Git is used, merge (Step 6).
