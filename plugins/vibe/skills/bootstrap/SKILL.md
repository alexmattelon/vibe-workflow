---
name: bootstrap
description: Vibe workflow Step 1.3 — set up .gitignore and the base CLAUDE.md for a new project
disable-model-invocation: true
argument-hint: <project name>
---
Set up this project for the Vibe Coding Workflow. Project name: $ARGUMENTS

1. Ask me: "Do you want to use Git for this project?" (yes/no). Wait for the answer.
2. If Git = yes and the current branch is master with no commits yet, rename it with `git branch -m main`: this workflow uses main everywhere. If .gitignore is missing, create it with these lines, in this order: .env, .env.*, !.env.example, node_modules/, .superpowers/, .vscode/, .idea/, .DS_Store
3. Generate CLAUDE.md at the repo root. Do not include any stack or technology choices — they are decided later.
   First line: # Project: $ARGUMENTS
   Then exactly these sections. If Git = no, the Version control section holds only this line: `- Git: no — never run a git command in this project`, and the commit format line under Conventions is left out

## Conventions
- Conventional commit format (feat/fix/chore/docs), English only
- Never duplicate content that already exists in a doc file — reference the file instead

## Agent rules
- Never implement beyond the current phase scope
- Follow the Superpowers test-driven-development and verification-before-completion skills; never mark a phase complete without running the full test suite
- If you cannot run a command (no server access), output it as a numbered shell script block with a plain-language explanation, then ask me to run it and paste back the full output before continuing

## Version control
- Git: yes — one feature branch per phase (feat/[phase-name]), created in the main folder. Do not use git worktrees. Never merge a phase branch before it has been validated (/vibe:validate). Branches made by /vibe:quick and /vibe:bug are checked in their own chat and can be merged without it

## Superpowers paths
- Specs: docs/specs/ — one file per feature area. Plans: docs/plans/ — one file per phase. Never use docs/superpowers/

## Docs
<!-- Stack, server access, project context and locked decisions are added in Step 2.7 -->

4. Keep CLAUDE.md under 60 lines. Show me both files and wait for my approval.
5. After approval, if Git = yes, commit: chore: add base CLAUDE.md and .gitignore
