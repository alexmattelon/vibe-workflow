# Vibe Coding Workflow

> A step-by-step process for every new project, from blank folder to documented, production-ready app.<br />Example project used throughout: **"WorkDay"** — an app that lets users get a detailed view of the time they spend working or doing other things on their computer.

---

## Contents

- [The loop at a glance](#the-loop-at-a-glance)
- [Key principles](#key-principles)
- [Prerequisites](#prerequisites)
- [On AI models and effort](#on-ai-models-and-effort)
- [On version control](#on-version-control)
- [On global CLAUDE.md file configuration](#on-global-claudemd-file-configuration)
- [Section 1 — Project start](#section-1--project-start)
  - [Step 0 — One-time global install](#step-0--one-time-global-install)
  - [Step 1 — Project bootstrap](#step-1--project-bootstrap)
    - [1.1 Create and enter the project folder](#11-create-and-enter-the-project-folder)
    - [1.2 Open Claude Code inside that folder](#12-open-claude-code-inside-that-folder)
    - [1.3 Generate your base CLAUDE.md](#13-generate-your-base-claudemd)
  - [Step 2 — Brainstorming, spec, and architecture](#step-2--brainstorming-spec-and-architecture)
    - [2.0 Product strategy (optional)](#20-product-strategy-optional)
    - [2.1 Trigger the brainstorming skill](#21-trigger-the-brainstorming-skill)
    - [2.2 Answer all questions honestly](#22-answer-all-questions-honestly)
    - [2.3 Validate the spec in sections](#23-validate-the-spec-in-sections)
    - [2.4 Save the spec](#24-save-the-spec)
    - [2.5 UX & design direction (UI projects only)](#25-ux--design-direction-ui-projects-only)
    - [2.6 Architecture design](#26-architecture-design)
    - [2.7 Update `CLAUDE.md` and create `PROJECT_STATE.md`](#27-update-claudemd-and-create-project_statemd)
  - [Step 3 — Implementation plan](#step-3--implementation-plan)
    - [3.1 Generate the plan](#31-generate-the-plan)
    - [3.2 Review, save, and link docs/plans/ files](#32-review-save-and-link-docsplans-files)
- [Section 2 — Development](#section-2--development)
  - [Step 4 — Development (phase by phase)](#step-4--development-phase-by-phase)
    - [4.0 Session start ritual](#40-session-start-ritual)
    - [4.1 Start a phase](#41-start-a-phase)
    - [4.2 Your job during execution](#42-your-job-during-execution)
    - [4.3 End of phase — update state, then go to Step 5](#43-end-of-phase--update-state-then-go-to-step-5)
  - [Step 5 — Validation and review (runs before every merge)](#step-5--validation-and-review-runs-before-every-merge)
  - [Step 6 — Finishing a branch](#step-6--finishing-a-branch)
    - [When and why to use a feature branch](#when-and-why-to-use-a-feature-branch)
- [Section 3 — Finalisation](#section-3--finalisation)
  - [Final audit](#final-audit)
  - [Final design polish (UI projects only)](#final-design-polish-ui-projects-only)
  - [Step 7 — Documentation](#step-7--documentation)
  - [Step 8 — Release (optional)](#step-8--release-optional)
- [Standalone sections](#standalone-sections)
  - [Quick changes (fast lane)](#quick-changes-fast-lane)
  - [Taking over an existing project](#taking-over-an-existing-project)
    - [Where to enter the workflow](#where-to-enter-the-workflow)
  - [Debugging](#debugging)
  - [Presenting the project](#presenting-the-project)
  - [Turning the Impeccable hook off](#turning-the-impeccable-hook-off)
  - [File structure after full workflow](#file-structure-after-full-workflow)

---

## The loop at a glance

| When | Run | Model / effort |
| --- | --- | --- |
| Once per computer | [Step 0](#step-0--one-time-global-install) installs ([Superpowers](https://github.com/obra/superpowers), [Impeccable](https://impeccable.style), [Design with Intent](https://github.com/ghaida/intent), [RTK](https://github.com/rtk-ai/rtk), [`vibe`](https://github.com/alexmattelon/vibe-workflow) plugin, [ponytail-audit](https://github.com/DietrichGebert/ponytail), safety settings) | — |
| New project — one chat per command | `/vibe:bootstrap [ProjectName]` → `/intent:strategize` (products to sell) → `/vibe:brainstorm` → `/vibe:ux` (UI only) → `/vibe:architecture` → `/vibe:context` → `/vibe:plan` | <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> for strategize, brainstorm, UX, architecture and plan, <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> <img src="assets/low.svg" alt="low" height="20" align="absmiddle"> for bootstrap and context |
| Each phase — chat 1 | `/vibe:execute N` → `/vibe:close-phase` | <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> |
| Each phase — chat 2 | `/vibe:validate N` → `/vibe:design-review N` (UI) → `/vibe:finish` → `/superpowers:finishing-a-development-branch` | <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> |
| Small change | `/vibe:quick` followed by your change — Claude proposes fast lane or full loop | <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> |
| Bug | `/vibe:bug` | <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> |
| End of project | `/ponytail-audit` → `/vibe:polish` (UI) → `/vibe:docs` → `/vibe:release X.Y.Z` | <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> for the audit, <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> for the rest |
| Existing project | `/vibe:takeover` followed by what you plan to do | <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> |
| Showing the project | `/vibe:present` followed by the audience | <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> |

> [!WARNING]
> **Type the command, then paste the rest.** In the terminal, if you paste a long prompt with its command, Claude Code can treat it all as plain text, and the command doesn't run. Claude may then say that the command isn't installed. If that happens, run `/clear`, type the command and a space, then paste your text.

---

## Key principles

**Always do new tasks in a new chat, and keep one model per chat.** A new chat brings down the token usage. Switching model in the middle of a chat does the opposite: the new model has to re-read the whole conversation without the cache, and it loses the previous model's reasoning. In a long chat, check how full the context is with `/context`.

**Spec → Architecture → Plan → Code.** This order is not negotiable. Each document depends on the previous one being locked.

**`CLAUDE.md` has two layers, generated at two different times.** Base layer (conventions, rules, version control) in [Step 1.3](#13-generate-your-base-claudemd) — no stack yet. Project layer (stack, server access, context, decisions) in [Step 2.7](#27-update-claudemd-and-create-project_statemd) after brainstorming. Never write either manually.

**Keep `CLAUDE.md` under 200 lines.** It is loaded at the start of every session and stays in context. A longer file costs more tokens and is followed less closely. Point to docs — never duplicate what is already in them.

**Every session starts with the ritual.** Read → summarise → confirm. `/vibe:execute` and `/vibe:validate` include it; in any other chat, run `/vibe:ritual`. Wrong summary means bad context. Stop and restart.

**PROJECT\_STATE.md is the handoff file.** Updated at the end of every phase. Read at the start of every session. This is what makes multi-session, per-phase workflows seamless.

**Validation runs before the merge, not after.** [Step 5](#step-5--validation-and-review-runs-before-every-merge) is the gate. Superpowers commits each task on the phase branch while it works; the branch only reaches main once the phase is confirmed clean. Fixes and small changes made with `/vibe:bug` and `/vibe:quick` are checked in their own chat, so they can be merged without Step 5.

**Sequential (Native) execution is the default.** Subagent-driven execution costs far more tokens (every subagent loads its own context). Only use it for long phases where speed genuinely matters more than cost.

**Describe the bug before debugging it.** Exact symptoms and reproduction steps first. Hypotheses are optional: Claude treats them as leads to check, not as facts.

**Git is recommended, zip snapshots are the fallback.** Either way, capture a restore point at the end of every phase before starting the next.

**Enforce, don't ask.** Rules Claude must never break (secret files, formatting) go in settings and hooks, which Claude Code applies every time. `CLAUDE.md` is for how to work, not for safety.

**Size the process to the change.** Whole features go through the full loop. Small changes go through `/vibe:quick`, which proposes the lane.

**Prompts live in the `vibe` plugin.** Each step names its command; the full prompt is the matching `SKILL.md` file in `plugins/vibe/skills/`.

---

## Prerequisites

- [Claude Code](https://code.claude.com/docs/en/overview) 2.1.354 or later, the first version with Opus 5.6 and Sonnet 5.6 (check with `claude --version`, update with `claude update`)
- [Node.js](https://nodejs.org) 22.20 or later (required to install Impeccable and the two extra skills)
- [`jq`](https://jqlang.org), a small command-line tool that the example formatting hook in Step 2.7 uses to read JSON
- Version control: **[Git](https://git-scm.com) recommended** — see note below

---

## On AI models and effort

This guide was last updated in December 2026 for Claude Opus 5.6 and Claude Sonnet 5.6. For each task a recommended model and effort is given to optimize the results. Choose the model with `/model` and the effort with `/effort`; there are five levels: `low`, `medium`, `high`, `xhigh`, `max`. Both models default to `medium`, so set it explicitly when a step asks for something else. Claude Code saves the effort separately for each model, so check it again when you change model. A level doesn't mean the same amount of thinking from one model version to the next: levels chosen for an older model need a fresh try.

**Before you start, read [AI Subscription Usage Limits](https://aicodingdaily.com/subscription-usage) and adapt the model and effort to your plan.** This page runs the same coding prompts on each model and effort level, then shows the score and how much of the 5-hour and weekly limits they used, on a $20 and a $100 plan. It is updated often, so when it disagrees with a recommendation in this guide, trust the more recent of the two. In December 2026, Opus 5.6 scored about the same at medium as at high and used less of the limit, so this guide recommends Opus at medium effort. The test only covers coding prompts: if a plan or a review feels shallow, try a higher effort.

At each step there will be something like the callout below to give you the recommended model, effort and why this recommendation:

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/low.svg" alt="low" height="20" align="absmiddle"> effort. Mechanical, no reasoning needed.

If there is no recommendation in that step, use the last recommendation.

Set the model and effort when you open the chat, then keep them until you close it. `/vibe:execute` and `/vibe:close-phase` also ask for Sonnet at medium effort by themselves, but Claude Code can ignore a skill's model in plan mode and auto mode.

Rule of thumb: **<img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> for anything that locks a decision other sessions inherit** (*brainstorm*, *UX*, *architecture*, *plan*, *debug root-cause*, *validation and code review*): <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. **<img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> for everything mechanical/templated** (*file gen*, *ritual*, *routine phase execution*, *docs*). If <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> gets stuck or a phase touches architecture-level tradeoffs, close the chat and restart it on <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> (see Step 4.1).

---

## On version control

Git is the recommended approach throughout this workflow. It gives you a rollback point at the end of every phase and a clear history of every decision Claude made.

**If git is not available** (e.g. the project lives on a remote server you access via FTP/SFTP mount): at the end of each phase, zip the project folder as `projectname_phaseN_done.zip` before starting the next phase. You get the same rollback safety without needing git.

> [!WARNING]
> All `git add / git commit` steps in this workflow can be skipped or replaced with a zip snapshot. The workflow is designed around git — if you use the zip alternative, simply ignore all git commands.

---

## On global CLAUDE.md file configuration

Your global `CLAUDE.md` file should have the following content inside it. It is located at `~/.claude/CLAUDE.md` on macOS and Linux, and at `%USERPROFILE%\.claude\CLAUDE.md` on Windows.

```markdown
# Global Agent Rules

## Scope
These rules apply to every project unless explicitly overridden in the project-level CLAUDE.md.

## Version control
- Before starting any work on a new project or feature, ask explicitly: "Do you want to use Git for this project?"
- If the answer is no: do not run any git command for the remainder of the session. No git init, no commits, no branches, no worktrees.
- If the answer is yes: use one feature branch per phase, created in the main project folder with git checkout -b. Do not use git worktrees (do not invoke the using-git-worktrees skill).
- If a project-level CLAUDE.md already specifies the git preference, respect it and do not ask again.
- This overrides any SuperPowers skill that assumes git is available (including using-git-worktrees and finishing-a-development-branch).

## Dependency discipline
- Always ask before adding any dependency, regardless of type or size.
- This applies globally even if a project CLAUDE.md does not repeat it.

## Safety defaults
- Never delete files without explicit confirmation.
- Never run destructive operations (migrations, DROP, data wipes) without showing the exact command and waiting for my go-ahead.
- Never touch .env or environment configuration files directly without explicit confirmation (also enforced by permissions in ~/.claude/settings.json).

## Failsafe
- If context seems lost or ambiguous, say so explicitly rather than guessing.

## Ask before risky actions
- Ask before an action that is hard to undo or reaches outside this project: overwriting files I did not mention, rewriting git history, pushing, merging, publishing or deploying, sending messages, changing shared data or services, spending money.
- Name the exact action and its target, then wait for my answer. A yes covers only that action.
- For anything not covered here or in the rules above, choose the most sensible option, continue, and tell me what you chose.
```

> [!WARNING]
> If you installed RTK (Step 0), `rtk init -g` adds an `@RTK.md` line to this file. Keep that line when you paste the content above.

---

# Section 1 — Project start

Everything before a single line of code is written. You leave this section with locked spec, a chosen architecture, a generated plan and a fully populated CLAUDE.md. Steps 0–3.

---

## Step 0 — One-time global install

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/low.svg" alt="low" height="20" align="absmiddle"> effort. Mechanical, no reasoning needed.

Run this once. Everything below installs globally and persists across all future projects.

**Run every install command of this step in a normal terminal, not inside Claude Code.** The plugins are installed for your user account, so they work in the terminal, in VS Code and in the desktop app, in all your projects.

[**Superpowers**](https://github.com/obra/superpowers) — the core workflow engine:

```bash
claude plugin marketplace add obra/superpowers-marketplace
claude plugin install superpowers@superpowers-marketplace --scope user
# Use this marketplace: this workflow was written for version 7.1.0 or later,
# and Anthropic's own marketplace can be behind
```

[**Impeccable**](https://impeccable.style) ([GitHub](https://github.com/pbakaus/impeccable)) — design skill for UI work. Recommendation: use it instead of Anthropic's [frontend-design](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) skill rather than alongside it, so that Claude gets one set of design rules (if frontend-design is installed, remove it with `claude plugin uninstall frontend-design@claude-plugins-official`). Adds design commands (critique, audit, polish…) and reads `PRODUCT.md` / `DESIGN.md` for context. Only relevant if your projects have a user interface:

```bash
npx impeccable install --no-hooks
# Choose Claude Code, and "all your projects" to install it globally
# Later, to update it: npx impeccable update --no-hooks
```

> [!WARNING]
> **You don't need the Impeccable design hook.** This workflow is made to run with it off: design checks run in Step 5.6 instead, which saves tokens. `--no-hooks` skips the hook at install. To check, run `/impeccable hooks status`: `wiring .claude: not wired` means that the hook does not run, even if the first line says `state: enabled`.
>
> If it gets turned on, for example by an install without `--no-hooks`, it runs in **all** your projects. To remove it, follow [Turning the Impeccable hook off](#turning-the-impeccable-hook-off).
>
> Because the hook is off, Impeccable may say that it found setup issues and suggest `/impeccable doctor`. Three causes are harmless: the missing hook, a build path that was never set (it only concerns landing pages), and a `.impeccable/design.json` older than `DESIGN.md` (`/vibe:design-review` updates it). If there is nothing else, ignore the message.

[**Design with Intent**](https://github.com/ghaida/intent) — UX strategy skills: user flows, information architecture, wireframes, edge cases, accessibility, ethics. Only relevant if your projects have a user interface:

```bash
claude plugin marketplace add ghaida/intent
claude plugin install intent@intent --scope user
# Its commands start with /intent: (for example /intent:journey)
```

[**RTK**](https://github.com/rtk-ai/rtk) — token-saving add-on, always on: filters and compresses command outputs (ls, tree, git…) before they reach the LLM context. The first command uses [Homebrew](https://brew.sh):

```bash
brew install rtk   # macOS or Linux with Homebrew
# or: curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
rtk init -g
# Answer "y" when asked to patch settings.json
```

> [!NOTE]
> Two RTK messages look like problems but aren't:
>
> - **In auto mode**, a command can be refused with "a hook changed this call's input" or "another call in this response was changed", because RTK rewrote it after the safety check. Claude sends it again in the rewritten form. You have nothing to do unless it is refused again.
> - **"JSON parse failed"** after a lint or test command means that RTK couldn't read the tool's output, not that the check failed. Ask Claude to run it again with `rtk proxy` in front, which shows the full output.

[**vibe**](https://github.com/alexmattelon/vibe-workflow) — the workflow prompts as Claude Code skills, kept in this repository:

```bash
claude plugin marketplace add alexmattelon/vibe-workflow
claude plugin install vibe@workflow-tools --scope user
```

Commands are `/vibe:…` (see the table at the top of this page).

<details>
<summary>Updating the vibe plugin</summary>

For maintainers, or if you work on your own fork. To only receive updates, do step 5.

1. Edit the skill files in a local clone of the repo (`plugins/vibe/skills/`).
2. Test your local version before you push it. From the clone's folder, run `claude plugin marketplace add ./` then `claude plugin install vibe@workflow-tools --scope user` (if the GitHub version is already installed, run `claude plugin marketplace remove workflow-tools` first). Your edits are used from the next chat.
3. Bump `version` in `plugins/vibe/.claude-plugin/plugin.json` (e.g. 1.0.0 → 1.1.0). Without a new version number, installed copies don't update.
4. Commit, tag (`git tag vibe--v1.1.0`) and push (`git push && git push --tags`).
5. On each computer: `claude plugin marketplace update workflow-tools`, then `claude plugin update vibe@workflow-tools`. Open a new chat to use the new version.

To roll back: restore the files from the previous tag, bump the version again, push.

</details>

[**ponytail-audit**](https://github.com/DietrichGebert/ponytail) — checks the whole project at the end, before the design polish and the documentation:

```bash
npx skills@latest add DietrichGebert/ponytail --skill ponytail-audit -g -a claude-code
# Installs this skill only. You don't need the full Ponytail plugin, which is always on
```

> [!NOTE]
> The installer may show a **High** risk from Snyk for `ponytail-audit`. The reason is that the audit reads the whole project and looks for passwords or keys left in the code, so Claude could see one. Set up the safety settings below before you run it. If it finds a real password or key, replace it with a new one: deleting it from the code isn't enough.

[**break-ui**](https://github.com/emilkowalski/skills) (optional) — tests screens with difficult data. Only relevant if your projects have a user interface:

```bash
npx skills@latest add emilkowalski/skills --skill break-ui -g -a claude-code
```

Neither skill adds a hook. Claude can also start them by itself when your request matches, for example "audit this codebase".

**Global safety settings** — these rules stop Claude from reading or changing your secret files, in every project. They go in `~/.claude/settings.json` (`%USERPROFILE%\.claude\settings.json` on Windows).

**If the file does not exist or is empty**, paste this as the whole file:

```json
{
  "permissions": {
    "deny": [
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Read(!.env.example)",
      "Edit(**/.env)",
      "Edit(**/.env.*)",
      "Edit(!.env.example)",
      "Read(**/secrets/**)"
    ]
  }
}
```

**If the file already has settings**, keep them and add only the `deny` list, inside `permissions`. This example shows where it goes. The `model`, `allow` and `hooks` lines stand for your own settings, so don't copy them:

```json
{
  "model": "opus",
  "permissions": {
    "allow": [
      "Bash(npm test)"
    ],
    "deny": [
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Read(!.env.example)",
      "Edit(**/.env)",
      "Edit(**/.env.*)",
      "Edit(!.env.example)",
      "Read(**/secrets/**)"
    ]
  },
  "hooks": {}
}
```

- If there is no `permissions` block yet, add it at the same level as `model` and `hooks`.
- If there is already a `deny` list, add these lines at the end of it.
- Put a comma between two entries, but not after the last one.

What the rules do:

- `**/` covers subfolders too.
- `.env.*` blocks files such as `.env.local`. It would also block `.env.example`, which contains no secrets and which Claude needs to read. The two lines with `!` make that exception, and must stay **after** the rules they relax.

> [!WARNING]
> These rules are an extra layer, not a guarantee. They cover Claude's file tools and common commands such as `cat`, but a script or a recursive search can still read the file. Only Claude Code's [sandbox](https://code.claude.com/docs/en/sandboxing) blocks that. Keep `.env` in `.gitignore` too, and check active rules with `/permissions`.

> [!WARNING]
> **Third-party tools.** Superpowers, Impeccable, Design with Intent, RTK, ponytail-audit and break-ui run with your permissions (RTK even rewrites your shell commands). Before installing or updating, skim the repo and its release notes. Leave auto-update off for third-party marketplaces and update deliberately.

Verify in your terminal:

```bash
claude plugin list
# Should list superpowers, intent and vibe, all enabled
rtk gain
# Should show token savings stats, not "command not found"
```

Then quit and reopen Claude Code (or VS Code, or the desktop app), and open a new chat:

- Type `/vibe:`. You should see `/vibe:execute` and the other vibe commands.
- Type `/impeccable`. You should see the Impeccable skill.
- Type `/ponytail-audit`. You should see the audit skill.

> [!WARNING]
> You only do Step 0 once. Every new project starts at Step 1. Superpowers skills (brainstorming, writing-plans, executing-plans…) trigger automatically, when you name them in a prompt, or when you type them as `/superpowers:brainstorming`.

---

## Step 1 — Project bootstrap

### 1.1 Create and enter the project folder

```bash
mkdir workday && cd workday
git init -b main
printf '.env\n.env.*\n!.env.example\nnode_modules/\n.superpowers/\n.vscode/\n.idea/\n.DS_Store\n' > .gitignore
```

If using the zip alternative instead of git, just create the folder and skip `git init` and the `.gitignore`. In Windows PowerShell, run `mkdir workday; cd workday; git init -b main` and skip the `printf` line: `/vibe:bootstrap` creates the `.gitignore` if it's missing. Your stack's own build and dependency folders get added to `.gitignore` in Step 2.7, once the stack is chosen. `.vscode/` and `.idea/` are editor settings: ignoring them keeps `/vibe:execute` from stopping on files that don't belong to the phase. Remove those two lines if your team shares its editor settings.

`-b main` names the first branch `main`, as in the rest of this workflow. Without it, Git may call it `master`. If that has already happened, and before you push anything, run `git branch -m master main`.

**Remote (recommended):** if you want one (GitHub, GitLab…), create an empty repository there and link it now with `git remote add origin [url]`. Superpowers' code review compares your work against `origin/main`, and Step 6 pushes to it.

### 1.2 Open Claude Code inside that folder

```bash
claude
```

**Why here, not in claude.ai?** Everything produced — specs, plans, docs, code — lives as files in the project folder. Future sessions and subagents read those files directly. You never need to copy-paste context from a browser chat.

### 1.3 Generate your base CLAUDE.md

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/low.svg" alt="low" height="20" align="absmiddle"> effort. Templated, short output.

This is the **permanent layer** of `CLAUDE.md` — conventions, agent safety rules and version control. One command generates it; you review and approve it.

> [!WARNING]
> **Target: keep `CLAUDE.md` under 200 lines total** (including everything added later in steps 2.7 and 3.2). It is loaded at session start, stays in context for the whole session and survives `/compact`, so every line has a cost. Treat it as an index that points to docs, not a dump of content.

> [!WARNING]
> **No stack section yet.** Technology choices are made during brainstorming. The stack gets added in step 2.7 after it is known.

Run:

```bash
/vibe:bootstrap WorkDay
```

It asks whether you use Git, creates the `.gitignore` if it's missing, writes `CLAUDE.md` (conventions, agent rules, version control, Superpowers paths), shows you both files and commits after your approval. Adjust any rule wording before approving.

---

## Step 2 — Brainstorming, spec, and architecture

### 2.0 Product strategy (optional)

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Wrong problem or wrong audience = everything after is wasted.

> [!WARNING]
> Do this for products you plan to sell or ship publicly, or when the problem itself is still unclear. Skip it for personal tools and clear, small projects.

Run this, replacing the description with your own project. Keep the last three lines as they are:

```markdown
/intent:strategize Project idea: WorkDay — a desktop app that shows people how much of their computer time really goes to work. It notices which window or website is active, asks whether it counts as work, remembers the answer, and turns the result into simple graphs. I think it is for freelancers and remote workers who bill by the hour or feel their day disappears, but I am not sure they are the right audience. Existing options I know of: RescueTime, Toggl Track and ActivityWatch. My doubts: will people accept an app that watches what they do, will they keep answering its questions after the first week, and would they pay for it?

Cover the problem, who it is for, alternatives and competitors, and whether the opportunity is worth building.
Save the result in docs/ux/strategy.md.
Do not write specs or code.
```

Say who you think it is for, which alternatives you know, and what you doubt. This gives Claude something to challenge, instead of agreeing with the idea.

Brainstorming (2.1) then reads `docs/ux/strategy.md`: strategy covers **why and for whom**, brainstorming covers **what and how**.

### 2.1 Trigger the brainstorming skill

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort, for all of Steps 2.1 to 2.5. A wrong call here affects the whole project, but you review every answer, so mistakes are caught as they appear.

Run this, replacing the description with your own project:

```markdown
/vibe:brainstorm WorkDay — an app that shows people how much of their computer time really goes to work. I don't know yet how it should decide what counts as work, how often it can ask before it gets annoying, or what the first version really needs.
```

Your idea can still be vague: say what you don't know yet. Claude questions you in rounds, with a recommended answer each time, until every decision is settled. You can answer a whole round in one message, for example: "1 yes, 2 yes, 3 no, only on weekdays". It then lists all the decisions and waits for your OK before writing the specs.

**Already clear on everything?** Start with `short:`. Claude then asks one question at a time, and only when the answer changes what gets built:

```markdown
/vibe:brainstorm short: WorkDay — a work tracking app. It detects the active window (or the tab, if it's a browser) and asks the user whether it's for work or not, and whether that is always the case or just for this session (let's discuss the best approach: facebook.com might be for work this time but not the next). It saves the answers and shows graphs of the time spent per window, split between work and not work. Users can create and rename groups, link them to a project, and export the data.
```

The command adds the workflow rules for you: all features before any architecture, one spec file per feature area in docs/specs/, no phases yet, no code. It also makes sure the technology stack, the deployment environment (server access or FTP/SFTP only) and other infrastructure limits are settled.

Claude will not write code. It will:

- Read the existing context and look up facts first, then ask you only for decisions (tech choices, scope, edge cases, data model, deployment…), with a recommendation
- Run a "builder check": a fresh subagent re-reads the design the way the builder would (the one place brainstorming uses a subagent — expect some extra tokens)
- Present the emerging spec back to you in sections for validation
- Explore alternatives you may not have considered

### 2.2 Answer all questions honestly

Example questions (accept the recommended answer, or give another). By default they come several at a time, in numbered rounds. With `short:`, they come one by one, as here:

> **Claude:** WorkDay needs OS-level access to detect the active window, which means it essentially must be a **desktop application** of some kind. What's your target platform?
>
> - **A** — macOS only (native app or Electron, no Windows needed)
> - **B** — Cross-platform (macOS + Windows, possibly Linux)
> - **C** — macOS only right now, but I want to leave the door open for Windows later
>
> **You:** B

> **Claude:** What's your preferred technology stack, or do you have a language/ecosystem you're most comfortable with?
>
> A — Electron (Node.js / TypeScript + web frontend) — mature ecosystem, largest community, heavier on memory<br />B — Tauri (Rust backend + web frontend) — much lighter, faster, but Rust learning curve if you need to touch the backend<br />C — Python (PyQt / Tkinter / Toga) — good if you already know Python, but desktop UI tooling is less polished<br />D — No preference — propose what you think is best
>
> **You:** D

> **Claude:** Is this app for **personal use only**, or do you want to eventually **distribute it to others** (packaged installer, auto-update, etc.)?
>
> - **A** — Personal use only (just needs to run on my machine)
> - **B** — I want to distribute it — friends, team, or publicly
> - **C** — Personal for now, but designed so I could distribute it later
>
> **You:** B

Keep going until **you** are satisfied with the design, not just Claude.

Stuck on a decision? Use `/intent:philosopher` (Design with Intent) in the same chat to look at it from another angle before choosing. For example:

```markdown
/intent:philosopher I can't decide how WorkDay should treat websites that are sometimes work and sometimes not, like facebook.com. If it asks every time, people will get annoyed and stop answering. If it remembers the first answer, the graphs will be wrong.

What am I not seeing? Is asking the user even the right approach?
Do not write specs or code. When we are done, go back to the brainstorming question we stopped at.
```

Describe the options you hesitate between and what bothers you about each one. Then give Claude your decision, and the brainstorm continues.

### 2.3 Validate the spec in sections

Superpowers presents the emerging document in sections. For each one:

- ✅ "Looks good, next section"
- ✏️ "Change X to Y, then continue"

### 2.4 Save the spec

Claude creates one file per feature area in docs/specs/ and shows you the list. After your approval it commits them, then tells you which command comes next: `/vibe:ux` or `/vibe:architecture`.

> [!WARNING]
> **These are your project specifications.** Every agent session and subagent from this point reads these files. Never skip this step.

### 2.5 UX & design direction (UI projects only)

> [!WARNING]
> **Skip this step if the project has no user interface** (CLI, API, backend only) and go straight to Step 2.6.

Design with Intent turns the specs into flows, structure, wireframes, copy and screen states. Impeccable then records the product and design context. Both read docs/specs/ — nothing gets duplicated.

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Every UI phase inherits the flows and structure, and you review both before the rest is built on them.

Run:

```bash
/vibe:ux
```

It stops four times for your review:

1. **Optional skills**: it recommends or skips each one for this project, with a one-line reason, and waits for your choice.
2. **Flows and structure**: context, main user flows and navigation, shown together. Look at these closely, because everything after depends on them.
3. **Wireframes** of the key screens.
4. **Final check**: screen states, copy, accessibility and your optional skills, then a readiness and ethical review.

Everything goes in docs/ux/. Impeccable then writes the product and design context: `/impeccable init` creates `PRODUCT.md`, and `/impeccable document --seed` creates a first `DESIGN.md`, so the first UI phase has a visual direction. For this one, Impeccable opens a page in your browser with several looks for your main screen: pick one, or ask for others. The first time, it also asks whether to share anonymous usage data. Either answer works. After that phase, Step 5.6 replaces it with the full version, taken from the real screens.

Then it commits docs/ux/, `PRODUCT.md` and `DESIGN.md`.

**Where each Design with Intent skill is used**

| Skill | Always / optional | Use it when |
| --- | --- | --- |
| `/intent:intent`, `/intent:journey`, `/intent:organize`, `/intent:wireframe`, `/intent:fortify`, `/intent:articulate`, `/intent:include` | Always (UI projects), Step 2.5 | — |
| `/intent:localize` | Optional, Step 2.5 | More than one language or region |
| `/intent:transpose` | Optional, Step 2.5 | Several platforms (e.g. web + mobile) |
| `/intent:blueprint` | Optional, Step 2.5 | Several actors or systems (customer, admin, staff, external services) |
| `/intent:investigate` | Optional, Step 2.5 | You can reach real target users for interviews or tests |
| `/intent:strategize` | Optional, Step 2.0 | Products to sell or ship publicly |
| `/intent:specify` | Step 2.5 | Handoff to the build |
| `/intent:evaluate` | Step 5.6 | Each UI phase |
| `/intent:measure` | Optional, Step 8 | First public release |
| `/intent:philosopher` | Any time | You're stuck on a decision |
| `/intent:storytelling`, `/intent:present` | Standalone | Presenting the project (end of page) |

### 2.6 Architecture design

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Hard to change once phases are built on it, and mistakes show up late.

With the spec locked (and, for UI projects, the UX from Step 2.5), run:

```bash
/vibe:architecture
```

Claude proposes 2–3 system architectures (folder structure, data model, API design, core modules, data flow), says what each one trades off, and recommends one. Push back if something does not fit.

Once you have chosen, it writes `docs/ARCHITECTURE.md` and commits it after your approval. The file stays under 300 lines because it is read at every session start; deeper detail goes in docs/architecture/.

### 2.7 Update `CLAUDE.md` and create `PROJECT_STATE.md`

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/low.svg" alt="low" height="20" align="absmiddle"> effort. Pure extraction/formatting from already-locked docs, no new reasoning.

Now that the specs and the architecture exist, one command adds the project layer. You do not write these files manually.

Run:

```bash
/vibe:context
```

It does the first two, shows you the results with its tooling proposal, then waits for your approval before installing or configuring any tool. Check the locked decisions in particular, because every later session follows them:

1. **`CLAUDE.md` project layer**: stack, server access, project context pointers, locked architecture decisions — and reports the line count (target: under 200).
2. **`docs/PROJECT_STATE.md`**: created from the template, with a rule to keep it under 100 lines (older session notes move to `docs/history.md`).
3. **Tooling for your stack**: proposes a formatter and a linter (each is a dependency, so it asks first), adds your stack's folders to `.gitignore` if you use Git, and creates `.claude/settings.json` with a formatting hook and allow rules for your test and lint commands.

Example of what step 3 produces for a JavaScript project that uses [Prettier](https://prettier.io) as its formatter:

```json
{
  "hooks": {
    "PostToolUse": [
      { "matcher": "Write|Edit",
        "hooks": [{ "type": "command",
          "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write \"$f\"" }] }
    ]
  },
  "permissions": { "allow": ["Bash(npm test:*)", "Bash(npm run lint:*)"] }
}
```

Keep hooks fast: format or lint on each edit, never the full test suite.

This hook only runs when Claude uses its Write and Edit tools. It doesn't see files written by a shell command, so `/vibe:context` also adds a line to `CLAUDE.md` that asks Claude to use those tools.

> [!WARNING]
> CLAUDE.md now has its full two layers. Every future session reads CLAUDE.md → PROJECT\_STATE.md → knows exactly what was built, decided, and what comes next.

---

## Step 3 — Implementation plan

### 3.1 Generate the plan

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Scoping tasks wrong = rework later. If project small/simple, Sonnet high effort fine.

Run:

```bash
/vibe:plan
```

Claude first proposes the **list of phases**, cut from the feature specs and the architecture, for your approval. Then it writes the first plan file in docs/plans/ and waits for your review, because that plan sets the level of detail for the others. After that it writes the remaining plans in one go, checks that every spec requirement belongs to a phase, and gives you a short summary of each. Each plan starts with `Specs:` (the spec files it implements) and `UI: yes/no`. The rituals use these two lines, so there is no spec lookup to do by hand. No phase is built in this chat, not even as a trial: the code is first written in Step 4.

Every task in a plan is:

- **Scoped** — small, bite-sized tasks
- **Explicit** — exact file paths and the decisions to implement (plans contain the tests, but not the code that makes them pass)
- **Verifiable** — a clear done condition

### 3.2 Review, save, and link docs/plans/ files

**Do not skip the review.** Read every task. Fix scope, reorder, add anything Claude missed. The plan is a contract you are signing off on before a single line of code is written. If Superpowers still offers two execution modes at the end, **Subagent-driven** or **Native**, don't start either one here: execution begins in a new chat (Step 4.1).

When all plans are approved, `/vibe:plan` updates the plan pointer in `CLAUDE.md`, sets the first phase as next in `PROJECT_STATE.md`, lists there anything you agreed to defer, and commits.

---

# Section 2 — Development

The iterative build loop. Run Steps 4, 5 and 6 once per development phase.

---

## Step 4 — Development (phase by phase)

### 4.0 Session start ritual

**Every new chat session starts with this ritual — no exceptions.** Each phase runs in its own chat. Claude has no memory of the previous session; the ritual re-orients it.

**It is built into `/vibe:execute` and `/vibe:validate`.** Claude reads `PROJECT_STATE.md`, the plan file, the spec files listed at the top of that plan, the architecture, and the UX and design files if the plan says `UI: yes`. Then `/vibe:validate` summarises in 3 bullets and waits for your OK, while `/vibe:execute` tells you in a sentence or two what it starts and goes on (add `pause` for a full summary, see [4.1](#41-start-a-phase)).

In any other chat (final polish, a question about the project), run it on its own:

```bash
/vibe:ritual
```

If the summary is wrong or vague: **stop**. Do not proceed. Open a fresh session and run the command again. A wrong summary means Claude is working from bad context.

### 4.1 Start a phase

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort default, for all of Step 4. `/vibe:execute` asks for this model itself. For a phase that touches core architecture decisions or tricky algorithms, use <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle"> instead, with the `pause` option explained below.

Open a new chat, from an up-to-date `main` if you use git, and run (with the phase number):

```bash
/vibe:execute 1
```

Claude loads the context, creates the branch `feat/[phase-name]` if you are on main, tells you in a sentence or two which phase it starts, on which branch, and what to watch out for, then starts. It also handles the known issues that earlier phases left for this one, even if the plan has no task for them. Read that note while it begins and stop it if something is wrong. For the full summary, use `pause`.

**With `pause` — optional.** Claude shows a five-line summary (project, phase, what to watch out for, branch, progress), then waits for your answer before it writes any code. Use it to check the summary first, or to run the phase on another model than Sonnet.

To check the summary:

1. Run `/vibe:execute 1 pause`.
2. Read the summary, then answer.

To use another model, for example Opus:

1. Run `/model` and choose Opus.
2. Run `/vibe:execute 1 pause`. Sonnet writes the summary.
3. Read the summary, then answer. From here, the work runs on Opus.

Without `pause`, the whole phase would start on Sonnet, even if you chose Opus first.

There is no menu at the pause. Answer in your own words:

| If | Answer |
|---|---|
| The summary is right | `OK` |
| Something is missing or wrong | Say what to change, for example: `OK, but leave the export for later` |
| Claude asks a question | Answer it, then say `OK` |
| The summary is mostly wrong | Don't answer. Close the chat and start again in a new one |

This uses **Native (sequential) execution — the default**: Claude works through the tasks itself and gets one review at the end, by a separate Opus reviewer.

**Subagent-driven execution — optional, more thorough but significantly more expensive:**

```bash
/vibe:execute [N] subagents
```

> [!WARNING]
> **Subagents vs sequential.** Subagent mode dispatches a fresh subagent for every task, each with its own context window, plus a review after every task. That costs far more tokens than sequential execution for equivalent output. Use sequential by default. Only consider subagents if the phase is genuinely long (multiple hours of work estimated) AND speed matters more than token cost. For phases under \~30 minutes, subagents are never worth the cost.

**What happens automatically during execution:**

- `test-driven-development` enforces RED → GREEN → REFACTOR. If Claude writes implementation code before a failing test exists, the skill deletes it and forces a restart.
- A code review runs once at the end of the plan (Native), or after every task plus once on the whole branch (subagent mode). Critical issues block progress.
- Impeccable's design guidance applies to UI work. Its automatic design hook is off by default in this workflow — design checks run in Step 5.6.
- Progress is kept in `.superpowers/sdd/[plan name]/progress.md`, which Git ignores. If the chat is interrupted, close it, then run `/vibe:execute [N]` again in a new one: its first note says where the phase stopped, and the work continues after the last completed task. Never run the same phase in two chats at once: both would change the same files. The checkboxes in the plan file stay empty.
- That folder stays when the phase ends, because `/vibe:close-phase` compares its notes with it. You can delete the phase's folder once the phase is merged.
- Each task is committed on the phase branch as it is finished. Claude stops after the final review: nothing is merged or pushed before validation (Step 5).

### 4.2 Your job during execution

- Watch progress: Claude's messages, and one commit per completed task. If Claude groups several tasks in one commit, ask it to go back to one commit per task
- Answer any question that requires a human decision
- Review critical-severity issues before unblocking the agent
- Do not interrupt mid-task unless something is clearly wrong

> [!WARNING]
> If something breaks during execution, pause and go to the [**Debugging**](#debugging) section before continuing.

### 4.3 End of phase — update state, then go to Step 5

**Do not merge yet.** The task commits stay on the phase branch until validation is complete (Step 5), then Step 6 merges them.

When the phase stops, run `/context` to see how full the chat is. Above about 80%, run the command below straight away and move anything else, such as extra tests or fixes, to a new chat. If the chat fills up, Claude Code replaces it with a summary, and details can be lost.

As the last act before closing the execution chat, in that same chat, run:

```bash
/vibe:close-phase
```

It records in `PROJECT_STATE.md` what was built, the decisions Claude made on its own, the minor issues it set aside, what failed or was not tested, and its assumptions. Don't skip it: the validation chat can't see this one, so anything left out is lost. The file may go over 100 lines here; `/vibe:finish` shortens it after validation.

Then close this chat and open a **new chat** for **Step 5 — Validation**.

---

## Step 5 — Validation and review (runs before every merge)

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort (or <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle"> <img src="assets/high.svg" alt="high" height="20" align="absmiddle"> effort), kept up to and including Step 6, even if you open a second chat. Review quality matters — catching critical bugs before the merge justifies a stronger model.

Step 5 is not a one-time step — it runs at the end of **every** development phase, before the merge. The branch is only merged after this is clean.

**5.0–5.5 — Ritual, review, spec validation, fixes, record (new chat):**

Start the new chat directly with the Step 5 model, then run:

```bash
/vibe:validate [N]
# add "review" for the extra code review: /vibe:validate [N] review
```

It walks you through these stops, waiting for your OK at each one. The fixes stay uncommitted until `/vibe:finish` (5.7):

- **5.0 Ritual** — reads the state, the plan, the spec files it lists, the architecture (and the UX files for UI phases), then summarises in 3 bullets. A wrong summary means stop and restart.
- **5.1 Extra code review** (only with `review`) — Superpowers already reviewed at the end of execution; use this for large or risky phases. Severity: 🔴 critical (fix before merging), 🟡 major (fix before shipping), 🟢 minor (optional).
- **5.2 Fix** — `receiving-code-review` evaluates the issues, then minimal fixes.
- **5.3 Validation** — runs the full test suite, starts the app and goes through what the phase was supposed to deliver, including error cases. If Claude has no browser or simulator tool, it gives you a short checklist to click through. Then it compares the result with the specs and the architecture, and reviews the decisions recorded by `/vibe:close-phase`. Report only.
- **5.4 Fix** — the issues you approve, with minimal changes, then the tests and the affected checks run again.
- **5.5 Record** — writes in `PROJECT_STATE.md` what was found, fixed, left and not tested, so that the next step can run in a new chat.

**Optional, for important screens: test with difficult data.** Open a new chat with the Step 5 model, and name one screen:

```text
/break-ui the list of work sessions. When I have chosen what to fix, record the results in docs/PROJECT_STATE.md.
```

It tries very long names, missing fields, empty lists and 1,000 rows, then reports what broke. Choose what to fix, for example `fix 1, 3`. It adds test data and a switch to show it: both are for development only and must not appear in the published app. Then open a new chat for the design review.

**5.6 — Design review (UI phases only):**

Validating screens can fill most of a chat, and this review needs plenty of room. Run `/context` first. If the chat is less than about half full, stay in it. Otherwise open a new chat with the same model: the review reads what it needs from the project files. Then run:

```bash
/vibe:design-review [N]
```

It runs `/intent:evaluate` (Design with Intent) against docs/ux/ and `/impeccable critique` on the new screens, reports both in one list by severity, fixes what you approve, then records the result in `PROJECT_STATE.md`. After the first UI phase, it runs `/impeccable document` to replace the first `DESIGN.md` with the full visual system, taken from the real screens. Impeccable asks before overwriting the file: say yes. In later phases, it keeps `DESIGN.md` and only brings `.impeccable/design.json` up to date if needed.

> [!NOTE]
> The report may start with **"DEGRADED: single-context"**. Nothing failed: Impeccable normally gives its critique to two subagents, and this workflow does both parts in one chat to save tokens.

**5.7 — Update `PROJECT_STATE.md` and commit:**

In the chat you are in, without changing model:

```bash
/vibe:finish
```

If the chat was compacted (by you or automatically), carry on in it. The results of the earlier steps are already in `PROJECT_STATE.md`.

It updates `PROJECT_STATE.md` and keeps it under 100 lines (the notes of validated phases move to `docs/history.md`, oldest first), checks that `ARCHITECTURE.md` stays under 300 lines, runs the formatter on the changed files, the linter and the full test suite, checks that no secrets file is included, then commits `feat: complete phase [N] — …`.

This commit is the handoff point. The next chat session reads PROJECT\_STATE.md and resumes from here.

**Without Git**, nothing is committed. Claude gives you the command to zip the project folder as `projectname_phaseN_done.zip` instead: run it before you start the next phase, because this zip is your restore point.

---

## Step 6 — Finishing a branch

> [!TIP]
> Same chat and same model as Step 5. The work is mechanical, but switching to a cheaper model here would cost more than it saves, because the whole conversation would be read again without the cache.

> [!WARNING]
> **If you are not using git branches** (FTP-mounted projects, or committing directly to main): Step 6 does not apply. Your workflow ends at the Step 5 commit, or at the zip if you don't use git, and you move directly to the next phase.

### When and why to use a feature branch

A feature branch is a git branch created to isolate one phase of work from main until it is validated and clean. In this workflow: **one branch per docs/plans/ phase**.

`/vibe:execute` creates the branch at the start of Step 4 if you are on main.

Run Step 4 and Step 5 entirely on that branch. All the commits land on `feat/[phase-name]`, not on main. When Step 5 is clean and the commit is done, come to Step 6 to merge.

**Why branch per phase and not per feature?** Because your phase boundaries are already your natural review points. PROJECT\_STATE.md tracks progress within them, the Step 5 commit marks the clean endpoint, and you have a rollback point on main that is never in a broken state. A feature that spans three phases simply produces three sequential merges into main — each one validated, each one atomic.

When a feature branch is complete and Step 5 has passed:

```bash
/superpowers:finishing-a-development-branch
```

This skill:

- Verifies all tests pass
- Presents options: merge to main, push and open a PR, or keep the branch as it is
- Does the merge for you, or pushes the branch and opens the PR. On GitHub, opening it needs the [GitHub CLI](https://cli.github.com) (`gh`), which is optional: without it, Claude pushes the branch, then gives you a link and the text to paste

```bash
# Only if you merge manually instead of letting the skill do it:
git checkout main && git merge feat/[phase-name]
git branch -d feat/[phase-name]
```

The skill normally runs `git pull` before it merges. The first time, main isn't online yet, so Claude skips that command or it fails: this is expected, and the merge can go ahead.

If you merged locally and set up a remote in Step 1.1, push main yourself, because the skill doesn't do it. If your site is published from main, this also publishes it:

```bash
git push -u origin main
```

If you chose the pull request, merge it online first. On GitHub, choose **Create a merge commit**, which keeps the commit of each task. If your site is published from main, merging also publishes it. Then bring your local main up to date. Otherwise the next phase would start on the old branch:

```bash
git switch main && git pull
```

If Git answers "Already up to date", the pull request is probably not merged yet: creating it and merging it are two separate steps. Check its page, then run the command again.

The merged branch is no longer needed. You can delete it with **Delete branch** on the pull request page, and on your computer with `git branch -d feat/[phase-name]`.

When it’s done, if you want to start another phase, open a new chat, run `/vibe:execute` with the next phase number, and go through Steps 4 to 6 again.

---

# Section 3 — Finalisation

The project is built and validated. This section wraps it up with a final audit of the whole project, a final design pass (UI projects), user-facing documentation, and an optional release step.

---

## Final audit

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. It judges the whole project, and a missed problem reaches your users.

Each phase was validated separately. This step checks the finished project as a whole: bugs, security holes, risky code without tests, slow parts and code to delete. Once the last phase is merged, start a new chat from an up-to-date main and run:

```text
/ponytail-audit Read docs/PROJECT_STATE.md and docs/ARCHITECTURE.md first, so that you don't report decisions we already made. Run the full test suite too.
```

The report changes nothing. Its findings are numbered and sorted into "Must fix", "Should fix" and "Nice to have". Fix everything under "Must fix", and choose among the rest. In the same chat, answer with your own numbers:

```text
Fix 1, 2 and 5. If we use Git, work on a new branch called fix/final-audit, with one commit per fix. For each bug, write a failing test first. Then run the full test suite and try the affected features in the app. Record the audit, the fixes and what we leave for later in docs/PROJECT_STATE.md, and commit that too.
```

If a fix changes the architecture or needs several sessions, leave it out and plan it as a new phase from [Step 3](#step-3--implementation-plan).

**Then merge the branch**, in the same chat. You don't need `/vibe:validate` here, because each fix has just been tested:

```bash
/superpowers:finishing-a-development-branch
```

Without Git, zip the project folder before the fixes and again after them.

> [!NOTE]
> The audit mostly reads the code, so it can't prove that everything works. Its last lines say what it did not check: try those parts yourself.

---

## Final design polish (UI projects only)

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Refining inside an existing design system, no new decisions.

Take a few screenshots of the main screens first, so that you can compare them afterwards. Start a new chat from an up-to-date main, run `/vibe:ritual`, then:

```bash
/vibe:polish
```

It creates the branch `feat/design-polish` and works in three passes:

1. **Audit** — `/impeccable audit` checks accessibility, performance, theming, responsive behaviour and implementation. You choose which issues to fix and which visual refinements you want.
2. **Fix and polish** — it fixes the issues you chose, then runs `/impeccable polish`. The prompt asks for clearly better visuals, because Claude keeps them simple unless you ask. Features and user flows stay as they are.
3. **Check** — it runs the full audit again to compare the scores and catch anything the changes broke, then the full test suite. It also brings `DESIGN.md`, its `design.json` file and the UX files up to date with the changes.

**Look at the result yourself.** Start the app, compare the screens with your screenshots, and try the main actions. If something looks wrong, say so in the same chat before you close it.

**Then validate and merge.** This works like [Step 5](#step-5--validation-and-review-runs-before-every-merge) and [Step 6](#step-6--finishing-a-branch), except that you write `polish` instead of a phase number, there is no plan file, and you skip the design review (5.6).

1. Open a new chat with <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort, and run:

   ```bash
   /vibe:validate polish
   ```

   It sums up in 3 bullets what was approved and changed: check them, then answer `yes`. Next, it runs the tests and the app, checks that every change you approved is there and that everything else still works as before, and gives you a report. Tell it which issues to fix. It then records the result in `PROJECT_STATE.md`.

2. In the same chat, run this to commit `style: complete design polish`:

   ```bash
   /vibe:finish
   ```

3. Still in the same chat, merge the branch. [Step 6](#step-6--finishing-a-branch) explains the options:

   ```bash
   /superpowers:finishing-a-development-branch
   ```

---

## Step 7 — Documentation

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Long output but low reasoning depth.

Once the project is built and validated, start a new chat and run `/vibe:docs` followed by **who will read the documentation**:

```bash
/vibe:docs [audience]
```

The audience decides which documents Claude proposes and how it writes them. Use your own words, and name several if you need to:

| Who will read it | Command | Typical documents, if your project needs them |
|---|---|---|
| People who use the app | `/vibe:docs end users` | Getting started, user guide, troubleshooting, in plain words |
| People who work on the code | `/vibe:docs developers` | Installation, commands, configuration, API reference |
| People who install or manage it | `/vibe:docs admins` | Setup, configuration, troubleshooting |
| Several of them | `/vibe:docs end users and developers` | Documents for each audience |

Not sure? Run `/vibe:docs` alone: Claude asks who the documentation is for before it writes the new documents.

What it does:

1. **Update the project docs** — it compares docs/specs/ and `ARCHITECTURE.md` with what was really built, lists what is outdated, and waits for your OK. It then creates the branch `docs/project-documentation` and updates the files.
2. **Choose the documentation** — it proposes only what this project needs (README, getting started, user guide, API or command reference, configuration, troubleshooting) and asks about audience, format and language.
3. **Write and check** — it writes the files, runs the install steps, commands and examples it can, and tells you what it could not check. It also notes the work in `PROJECT_STATE.md` and removes the known issues it solved.

`README.md` goes at the project root and the rest in docs/guide/. Review everything; it commits after your approval.

**Then merge the branch**, in the same chat. You don't need `/vibe:validate` here, because Claude has already checked the documentation and you have reviewed it. [Step 6](#step-6--finishing-a-branch) explains the options:

```bash
/superpowers:finishing-a-development-branch
```

Merge before [Step 8](#step-8--release-optional): a release starts from `main`.

---

## Step 8 — Release (optional)

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Checklist-driven; it stops at the first failed check.

For apps you distribute (installers, store builds, public web releases). Skip it for personal tools.

```bash
/vibe:release 1.0.0
```

It checks that everything is complete and tested, audits dependencies, sets the version, writes `CHANGELOG.md`, builds the artifacts, lists the signing and notarization commands for you to run (Claude never handles certificates or passwords), gives you a clean-machine smoke-test checklist, then commits and tags the release after your approval. Nothing is pushed unless you confirm. Without Git, it writes the changelog from the project's docs and gives you a zip command instead of the commit and the tag.

On the **first public release**, it also offers `/intent:measure` (Design with Intent): define what success looks like (goals → signals → metrics) in `docs/ux/metrics.md`, so you can tell later whether the product works. Adding analytics code is asked separately — it's a dependency and a privacy decision. Claude then shows the release summary and asks for your approval.

**When you are ready to publish**, push `main` and the tag together, because a plain `git push` does not send the tag:

```bash
git push origin main v1.0.0
```

If your project publishes from `main` (GitHub Pages, for example), this command also puts the new version online.

---

# Standalone sections

These sections sit outside the phase sequence. They can be referenced at any point in the workflow.

---

## Quick changes (fast lane)

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. Small, bounded changes. If the triage flags risk, start again in a new chat with <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">.

For small changes, run `/vibe:quick` followed by a description of the change. Claude first **triages**: it reads `PROJECT_STATE.md` and `ARCHITECTURE.md`, then recommends one lane with 2–3 reasons, the files likely touched and the main risk. Nothing changes until you decide.

- **Fast lane** — only if all are true: fits in one session; touches no locked architecture decision; no new dependency; no new screen or user flow; no data model or migration change; no auth, payments or secrets code. Everything happens in one chat: a few questions → checklist plan in the chat → TDD → full test suite → try it in the running app → spec check (spec updated if behaviour changed) → 2-line state note, and the problem removed from the known issues if it was listed there → commit → `/superpowers:finishing-a-development-branch`. There is no separate `/vibe:validate`: the tests, the try in the app and the spec check replace it.
- **Full loop** — otherwise, entering where it recommends: Step 2 (new feature), Step 2.6 (structural change) or Step 3 (known scope).

```bash
/vibe:quick add a CSV export button to the reports screen
```

---

## Taking over an existing project

If you are joining a project that was not built with this workflow, you need to reconstruct the missing documents before you can use any of the Steps. The goal is to arrive at the same state as if Steps 1–3 had been run from the start: a working CLAUDE.md, docs/specs/ files, ARCHITECTURE.md, docs/plans/ files and PROJECT\_STATE.md that accurately describe what already exists.

**Do not skip this.** Starting Step 4 on an undocumented codebase without these files is exactly the situation the workflow is designed to prevent — Claude will drift, hallucinate structure that does not exist, and contradict decisions it does not know about.

> [!WARNING]
> Make sure [Step 0](#step-0--one-time-global-install) is done!

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort, for the whole takeover. A mistake in reading the existing code ends up in every document written after it.

Open Claude Code in the project root and run this, followed by what you plan to do with the project (optional):

```bash
/vibe:takeover add online payments
```

It changes no code. It works in this order and stops for your review along the way:

- **T1 Audit** — reads the project and summarises what it does, its technologies, structure, deployment, and what is unfinished or broken. It also asks whether to use Git. Correct anything wrong before moving on: everything else is built on this.
- **T2 Specs** — one file per module or feature area in docs/specs/, describing what exists today. This is your baseline, not a wishlist. If you use Git and are on main, Claude first creates the branch `docs/takeover` for all the new documents.
- **T3 Architecture** — the current architecture, the decisions that can't easily change, and the technical debt.
- **T4 `CLAUDE.md`** — the same sections as a new project. If the old file contains a roadmap or task list, it is first saved word for word in `docs/PLAN_DRAFT.md`. You see the old and new versions before anything is replaced.
- **T5 `PROJECT_STATE.md`** — what works today and all known issues.
- **T6 Existing design** (projects with a user interface) — `PRODUCT.md`, `DESIGN.md` and a UX evaluation of the main flows. Impeccable asks you a few questions first. The evaluation lists problems but doesn't fix them. You review all three before the commit.
- **T7 Tooling** (optional) — offers what [Step 2.7](#27-update-claudemd-and-create-project_statemd) sets up in a new project and yours doesn't have yet: a formatter and linter, the formatting hook, permission rules for your test and lint commands, and `.gitignore` lines. It keeps the tools you already have, adds nothing without your OK, and doesn't reformat existing files. You can say no.
- **T8 Commit** — saves the new documents, if you use Git. Tooling gets its own commit.
- **T9 Entry point** — recommends where to enter the workflow, using the table below.

**Then merge the branch**, if you use Git, in the same chat. You don't need `/vibe:validate` here, because you have reviewed each document. Merge before you go on: the next steps need these documents on main. [Step 6](#step-6--finishing-a-branch) explains the options:

```bash
/superpowers:finishing-a-development-branch
```

### Where to enter the workflow

Start the next step in a new chat. The right entry point depends on what you are about to do:

| What you need to do | Enter at |
| --- | --- |
| Fix bugs only | [**Debugging**](#debugging) section — no Steps needed |
| Make a small change | `/vibe:quick` — it tells you if the change needs the full loop |
| Add a self-contained feature | [**Step 2.6**](#26-architecture-design) — architecture for the new feature (do Step 2.5 first if it has UI), then [**Step 3**](#step-3--implementation-plan) for a mini-plan |
| Add a significant new module | [**Step 2**](#step-2--brainstorming-spec-and-architecture) — full brainstorm for the new module, then [**Step 3**](#step-3--implementation-plan) |
| Major refactor or rewrite | [**Step 2**](#step-2--brainstorming-spec-and-architecture) — treat it as a new project with constraints from the existing codebase |
| Ongoing maintenance across multiple areas | [**Step 3**](#step-3--implementation-plan) — write docs/plans/ files covering all work, then run [**Step 4**](#step-4--development-phase-by-phase) per area |

When you reach Step 3, plan only the work you are about to do, not everything that already exists:

```bash
/vibe:plan add online payments
```

If the takeover saved an old roadmap in `docs/PLAN_DRAFT.md`, `/vibe:plan` starts from it, drops what is already done and tells you what it dropped. Check that list: Claude may be wrong about what is finished.

Once the plans exist, continue with [Step 4](#step-4--development-phase-by-phase).

---

## Debugging

Debugging is not a Step — it can happen at any point: mid-Step execution, after validation, after shipping. When something breaks, come here.

> [!TIP]
> <img src="assets/opus.svg" alt="Opus" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort, in a new chat. Finding a root cause is where a weaker model loses time on wrong leads. For an obvious bug in the middle of a phase, stay in the current chat and keep its model.

Run `/vibe:bug` with the exact error or behaviour and the steps that trigger it. "It crashes" is not enough. You can add your own hypotheses and what you already tried, but both are optional.

```bash
/vibe:bug "Cannot read property 'id' of null" in TaskController line 47. Open a task in two tabs, delete it in tab A, click "Complete" in tab B: the error appears immediately. Already tried: logging the task object, it is null at that point.
```

Claude then:

1. **Completes the description** — looks in the code and logs first, then asks you only for what is missing. If the cause is already clear, it goes on, and asks you before the commit whether it is what you saw.
2. **Creates a branch** `fix/…` if you are on main. On a feature branch, it stays there.
3. **Reproduces** the bug with a failing test before touching any code.
4. **Finds the root cause** and makes the smallest fix, with no other refactoring.
5. **Verifies** with the full test suite and the original steps, in the running app if the bug shows there.
6. **Records and commits** — adds a 3-line note to `PROJECT_STATE.md`, removes the bug from its known issues if it was listed there, shows you the cause and the fix, and commits after your OK.

Two hypotheses failed? It stops, tells you what is ruled out, and lets you choose: `/intent:philosopher` (Design with Intent) to look at the problem differently, or the next check it has in mind.

**If the workflow itself misbehaves** (a Superpowers skill skips steps, loops, or ignores your instructions), describe what happened and run `/superpowers:diagnosing-superpowers` to find out why. It changes no code, and saves its report outside your project, in `~/.superpowers/diagnosing-superpowers/`.

Then resume the Step you were in.

---

## Presenting the project

> [!TIP]
> <img src="assets/sonnet.svg" alt="Sonnet" height="20" align="absmiddle">, <img src="assets/medium.svg" alt="medium" height="20" align="absmiddle"> effort. The content already exists in your docs; this is about shaping it.

Not a step — use it whenever you need to show the project to someone. Run `/vibe:present` followed by the audience and goal, e.g.:

```bash
/vibe:present client demo for the first version
```

**What it can be used for**

- **Client or partner demo** — show what was built, the key flows, and what comes next.
- **Pitch** — a product you want to sell or fund: problem, audience, solution, why now (uses `docs/ux/strategy.md` if it exists).
- **Portfolio case study** — the problem, your design and technical decisions, the result. Useful for freelance work or job applications.
- **Handover** — explain the project to someone taking it over or joining it (pairs well with the takeover section).
- **Design review** — walk someone through flows and wireframes before you build them.

**How it works:** Claude asks who the deck is for and what they should decide or remember. It uses `/intent:storytelling` to propose two story structures, then `/intent:present` builds the deck — Google Slides (via .pptx), PowerPoint, Figma Slides or [reveal.js](https://revealjs.com) — with speaker notes and likely questions. It only uses your docs, `CHANGELOG.md` and screenshots (yours, or taken from the running app with made-up data if you agree), and never invents numbers or results. Decks are saved in `docs/presentations/`. If you use Git, Claude then asks whether to commit the deck or keep it out of Git: a deck often contains names, and in a public repository everyone can read it.

---

## Turning the Impeccable hook off

This workflow doesn't need the hook. Follow these steps only if it got turned on, by `/impeccable hooks on` or by an install without `--no-hooks`.

With a global install, the hook is stored in two places, and both need changing:

| Where | What it controls |
|---|---|
| `.impeccable/config.json`, in each project | Whether the hook is on for that project |
| `~/.claude/settings.json` | Three entries that run the hook in **all** your projects |

> [!WARNING]
> **Follow the order below.** If you delete the entries while the hook is still on in a project, Impeccable puts them back the next time you use it there. `/impeccable hooks off` and `/impeccable hooks reset` don't remove them from `~/.claude/settings.json`.

**1. Turn it off in each project where it was turned on.** Open Claude Code in the project and run:

```bash
/impeccable hooks off
```

This changes `.impeccable/config.json`. If the project uses Git, ask Claude to commit it, so that the project remembers the choice: "Commit only `.impeccable/config.json`, as `chore: disable the Impeccable design hook`."

**2. Remove the entries from your global settings.** In a terminal, run this command. It saves a copy as `settings.json.bak`, removes only Impeccable's entries and keeps your other hooks:

```bash
cd ~/.claude && cp -p settings.json settings.json.bak && jq '
  .hooks |= (with_entries(.value |= (map(.hooks |= map(select((.command // "") | contains("skills/impeccable/") | not)))
    | map(select(.hooks | length > 0)))) | with_entries(select(.value | length > 0)))
  | if (.description // "" | startswith("Impeccable")) then del(.description) else . end
' settings.json.bak > settings.json.new && cat settings.json.new > settings.json && rm settings.json.new
```

Or do it by hand: open `~/.claude/settings.json` and, under `hooks`, look in `SessionStart`, `PostToolUse` and `Stop`. Delete each block whose `command` contains `skills/impeccable`, like this one. Keep every other block, and check that no comma is left before a closing bracket:

```json
{
  "matcher": "Edit|Write",
  "hooks": [
    {
      "type": "command",
      "command": "[ ! -f '…/skills/impeccable/scripts/impeccable' ] || '…/skills/impeccable/scripts/impeccable' hook",
      "timeout": 5,
      "statusMessage": "Checking UI changes"
    }
  ]
}
```

If `SessionStart`, `PostToolUse` or `Stop` is then empty, delete it too.

**3. Check.** Open a new chat and run:

```bash
/impeccable hooks status
```

You should see `wiring .claude: not wired`. In a project where you never turned the hook on, the first line can still say `state: enabled`: only the wiring line counts. Once your other hooks work as before, you can delete `~/.claude/settings.json.bak`.

The `/impeccable` commands keep working without the hook.

---

## File structure after full workflow

```markdown
workday/
├── CLAUDE.md                    ← Base rules + project context (under 200 lines)
├── PRODUCT.md                   ← Product context for Impeccable (UI projects)
├── DESIGN.md                    ← Visual system from /impeccable document (UI projects)
├── .impeccable/                 ← design.json (visual system data), and critique/ if Impeccable saved a review (UI projects)
├── .gitignore
├── .claude/settings.json        ← Formatter hook + allowed commands (Step 2.7)
├── README.md                    ← From Step 7
├── CHANGELOG.md                 ← From Step 8
├── docs/
│   ├── specs/                   ← One spec per feature area
│   ├── ux/                      ← Strategy, flows, IA, wireframes, copy, states, accessibility, metrics (UI projects)
│   ├── ARCHITECTURE.md          ← Chosen architecture with justification (under 300 lines)
│   ├── plans/                   ← One plan per phase (Specs: + UI: header)
│   ├── PROJECT_STATE.md         ← Live state — updated at end of every phase (under 100 lines)
│   ├── history.md               ← Older session notes moved out of PROJECT_STATE.md
│   ├── presentations/           ← Decks from /vibe:present
│   └── guide/                   ← User documentation from Step 7
├── src/ or app/                 ← Application code
├── tests/                       ← Test suite
└── ...
```
