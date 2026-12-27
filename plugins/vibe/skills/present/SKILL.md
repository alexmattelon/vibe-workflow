---
name: present
description: Vibe workflow — build a presentation deck about the project with Design with Intent
disable-model-invocation: true
argument-hint: <audience and goal, e.g. "client demo" or "portfolio case study">
---
Audience and goal: $ARGUMENTS

1. Ask me in ONE message what is missing: who watches, what they should decide or remember, length (minutes or slides), format (Google Slides via .pptx, PowerPoint, Figma Slides, or reveal.js), and whether there is a live demo.
2. Use only these sources: docs/specs/, docs/ux/ (strategy, journeys, wireframes, metrics), docs/ARCHITECTURE.md (only if the audience is technical), CHANGELOG.md, docs/PROJECT_STATE.md, and screenshots I provide, or that you take from the running app with made-up data if I agree. Never invent numbers, users or results.
3. Use /intent:storytelling (Design with Intent) to propose 2 narrative structures as outlines. Wait for my choice.
4. Use /intent:present to build the deck in the chosen format. Save it in docs/presentations/[date]-[audience]/. Ask me before installing anything, and never add it to the project's dependencies.
5. Add speaker notes, and a short list of likely questions with answers.
6. Tell me where the files are, what you could not check, and which answers are mine to write. If Git is used, do not commit by yourself: ask me whether to commit them on the current branch ("docs: add presentation") or keep them out of Git by adding docs/presentations/ to .gitignore. Tell me if they contain names or other personal details, because everyone who can see the repository will see them.
