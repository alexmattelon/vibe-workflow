---
name: release
description: Vibe workflow Step 8 — prepare a versioned release (audit, version, changelog, build, tag)
disable-model-invocation: true
argument-hint: <version, e.g. 1.0.0>
---
Prepare release v$ARGUMENTS. Stop and report at the first failed check.

1. Checks: on main with a clean working tree (if Git is used), all phases complete in docs/PROJECT_STATE.md, full test suite passes.
2. Dependency audit with this stack's tool (e.g. npm audit). Report issues; never upgrade a major version without asking me.
3. Set the version to $ARGUMENTS in the project manifest(s). Add a CHANGELOG.md entry (Keep a Changelog format) built from all the commits since the last tag, or from the whole history if there is no tag. If the project does not use Git, build it from docs/PROJECT_STATE.md and docs/history.md. A command proxy such as RTK can shorten the list: count the commits with `git rev-list --count`, and if some are missing, list them again with `-n` and that number.
4. Build the production artifacts described in docs/ARCHITECTURE.md (installers, packages, bundles).
5. If the app is distributed (desktop/mobile installer): list the signing / notarization steps for each platform as commands for me to run. Never handle certificates, keys or passwords yourself.
6. Give me a clean-machine smoke test checklist (install, launch, core flow, uninstall).
7. First public release only, and only if docs/ux/metrics.md does not exist: ask me whether to define success metrics now, and wait for my answer before step 8. If yes, use /intent:measure (Design with Intent) to map goals → signals → metrics (HEART) and save docs/ux/metrics.md. Do not add analytics code without asking (it is a dependency and a privacy decision). The release is not finished once the metrics are saved: go on to step 8 in the same reply.
8. Show a summary with the list of changed files, ask me to approve the commit and the tag, and wait for my answer. Then commit "chore(release): v$ARGUMENTS" and tag v$ARGUMENTS. Do not push unless I confirm. If the project does not use Git, ask me to approve the changes instead, then give me the command to zip the project folder, with the zip next to it, named [project]_v$ARGUMENTS.zip.
