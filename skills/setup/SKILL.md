---
name: setup
description: >
  Set up the Scrum-with-AI-agents workflow in this project: copies
  docs/workflow.md, writes docs/workflow-config.md (solo or team mode), starts
  docs/backlog.md, docs/planning.md and docs/design.md, and links the workflow
  from CLAUDE.md. Run once per project, or again to take in a newer
  docs/workflow.md.
argument-hint: "[solo|team]"
disable-model-invocation: true
---

# Set up the workflow

The templates are in `${CLAUDE_SKILL_DIR}/templates/`. Work in the project
root (the git root, if there is one).

1. **Mode.** Use `$ARGUMENTS` if it is `solo` or `team`. Otherwise ask the
   human in plain chat text (not a question dialog): "Solo (one human, local
   merge, no merge request) or team (merge requests, team reviewers)? Default:
   solo." If no answer can be had, use `solo`.

2. **Look before writing.** Check which of these exist: `docs/workflow.md`,
   `docs/workflow-config.md`, `docs/backlog.md`, `docs/planning.md`,
   `docs/design.md`, `CLAUDE.md`. Never overwrite an existing file, except:
   - `docs/workflow.md` that differs from the template: show the human a short
     list of the differences and replace it only on the human's ok. This is how
     a project takes in a newer workflow.

3. **Detect the project's facts** from its files only (no installs, no
   network):
   - Check commands: from `package.json` scripts, `Makefile`,
     `pyproject.toml`, `Cargo.toml`, `go.mod`, `composer.json`, CI files
     (`.gitlab-ci.yml`, `.github/workflows/`) or the README. Write the exact
     command the project runs (e.g. `npm run lint`). A check that another
     command already runs (e.g. a build that runs `tsc -b`) gets that
     command. Write `none` only when
     the project's tooling clearly has no such check; when unsure, or the
     project has no code yet, write `TODO`.
   - The dev server, the same way, as `` `<command>` (port <port>) ``, or
     `TODO` or `none`.
   - Main branch: `git symbolic-ref --short refs/remotes/origin/HEAD` without
     the `origin/` prefix, else `git branch --show-current`, else `main`.
   - Design tool: `Figma` if the repo links to Figma, else `TODO` (the human
     picks a tool or `none`). Screen widths: `TODO` unless the project
     documents them.

4. **Write `docs/workflow-config.md`** from `workflow-config.md` (skip if it
   exists):
   - `{{MODE}}`: the mode. Keep only that mode's `<!-- solo -->` or
     `<!-- team -->` blocks and delete the marker lines.
   - Checks, dev server, design, main branch: the values from step 3.
   - `{{COMMIT_RULE}}`, solo: "Message: one line, Conventional Commits style,
     clear on its own; no body, no trailer such as `Co-Authored-By`." Team:
     "Message: TODO (the team's format; default: one line, Conventional
     Commits style, clear on its own)."
   - Team only: `{{MR_SCOPE}}` → `TODO (every change, or which ones?)`;
     `{{APPROVALS}}` → `2`.
   - `{{LOCAL_NOTES}}`: one line per quirk that both the project and this
     machine show. Example: the project uses npm and the machine runs Windows:
     "On Windows, PowerShell may block `npm.ps1`: use the Bash tool or
     `npm.cmd`." Nothing like that: delete the placeholder line.
   - No `{{...}}` may remain.

5. **Copy the other templates** into `docs/` (created if missing), each
   skipped if the file exists:
   `workflow.md` → `docs/workflow.md`, `backlog.md` → `docs/backlog.md`,
   `planning.md` → `docs/planning.md` with `{{DATE}}` as today's date,
   `design.md` → `docs/design.md`.

6. **`CLAUDE.md`**: if it has no `@docs/workflow.md` line, append the contents
   of `claude-md-section.md`, creating `CLAUDE.md` if needed. Leave the rest of
   the file as it is.

7. **Report, do not commit.** In under 15 lines: files created, which of the
   step 2 files were left as they were, every `TODO` in the config, and the
   next step: the human fills
   the TODOs and approves `docs/workflow.md` and the config (the step 0 gate),
   then brings the first request to the business analyst.

Refer to people by role ("the human", "the product owner"), with they/them.
Put no names or emails in any file.
