---
name: ux
description: Vibe workflow Step 2.5 — UX design with Design with Intent, then product context with Impeccable (UI projects only)
disable-model-invocation: true
---
Run the UX step for this project. Do not write any code. Save every UX output in docs/ux/ (one file per topic) and leave docs/specs/ unchanged. There are four stops, marked STOP; work without waiting between them.

Part 0 — Optional skills:
Read docs/specs/ (and docs/ux/strategy.md if it exists). For each optional Design with Intent skill below, say "recommended" or "skip" with a one-line reason based on this project:
- /intent:localize — the specs mention more than one language or region
- /intent:transpose — the product targets several platforms (e.g. web + mobile)
- /intent:blueprint — several actors or systems are involved (customer, admin, staff, external services)
- /intent:investigate — I have access to real target users for interviews or tests
STOP 1: wait for my choice.

Part 1 — UX design with Design with Intent:
1. /intent:intent — set up context from docs/specs/ (reference it, do not duplicate it)
2. /intent:journey — main user flows
3. /intent:organize — information architecture (navigation, labels)
STOP 2: show me the flows and the structure together. Everything below depends on them.
4. /intent:wireframe — wireframes for the key screens
STOP 3: show me the wireframes.
5. /intent:fortify — states, edge cases and error recovery per screen
6. /intent:articulate — UX writing: voice, error messages, empty states, microcopy
7. /intent:include — accessibility (WCAG 2.2, keyboard, screen readers)
8. The optional skills I chose in Part 0
If we get stuck on a design question, suggest /intent:philosopher.

Part 2 — Handoff check:
Use /intent:specify on docs/ux/: check readiness for the build and run the ethical review against the anti-pattern catalog.
STOP 4: summarise the outputs of steps 5–8 and list the problems found. Fix the ones I approve.

Part 3 — Product and design context:
1. Run /impeccable init using docs/specs/ and docs/ux/ as the source — do not ask me anything already answered there. It writes PRODUCT.md.
2. Run /impeccable document --seed to write a first DESIGN.md, so the first UI phase has a visual direction. If the project already has a styled interface, run /impeccable document without --seed instead.
Impeccable may ask me about usage data, and to pick a look. Both are my decisions: ask, and wait for my answer.
Its design hook is off on purpose in this workflow. If the missing hook is the only setup issue it reports, do not suggest /impeccable doctor.

Finally, if Git is used: commit docs/ux/, PRODUCT.md, DESIGN.md and .impeccable/design.json (if it exists) with "docs: add UX design and product context". Then tell me to run /vibe:architecture.
