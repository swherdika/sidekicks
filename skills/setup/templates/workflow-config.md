# Workflow config

This project's settings for `docs/workflow.md`. The orchestrator and every
role agent read this file; where it and `docs/workflow.md` differ, this file
wins. Edit it freely. Changes during a sprint wait for the retro, unless a rule
blocks work right now.

## Mode

{{MODE}}

`solo`: one human is product owner and the only reviewer; no pull or merge
requests. `team`: the product owner decides at the gates, and the team's
reviewers approve merge requests.

## Sprint length

1 week

## Checks

Commands the developer and the reviewer run; all must pass before review and
before merge. Write `none` for a check the project does not have.

- Lint: {{LINT}}
- Typecheck: {{TYPECHECK}}
- Unit tests: {{UNIT}}
- End-to-end or browser tests: {{E2E}}
- Build: {{BUILD}}

The human's own dev server: {{DEV_SERVER}}. Agents never stop or reuse it;
a test run starts its own server on another port.

## Design

- Tool: {{DESIGN_TOOL}} (M/L stories only; `none` = the designer writes the
  flow, wireframes and states as text in the PRD)
- Screen widths: {{WIDTHS}}

## Git

- Main branch: `{{MAIN_BRANCH}}`
- Branch per story: `feat/<story-id>-<name>` or `fix/<story-id>-<name>`.
- Commits: small, each reviewable on its own.
- {{COMMIT_RULE}}
- Evidence (test output, measurements) goes in the developer's report, never
  in a commit message.
- Agents never push or merge; the orchestrator does, only after the human's ok.
<!-- solo -->
- Merge: the orchestrator merges the branch into the main branch locally after
  the human's ok. No pull or merge request.
- Push: the orchestrator pushes the main branch after a merge, when the human
  says so.
<!-- /solo -->
<!-- team -->
- Merge request required for: {{MR_SCOPE}}
- After the product owner's ok, the orchestrator pushes the branch and opens
  the merge request (with `glab mr create` if it is installed, otherwise the
  human opens it from the pushed branch), with the step 5 report as its
  description.
- Merge: by the team's rules, only after the approvals under Reviewers.
<!-- /team -->

## Reviewers

<!-- solo -->
- The product owner, at step 5.
<!-- /solo -->
<!-- team -->
- The product owner's ok at step 5, then {{APPROVALS}} human approvals on the
  merge request.
<!-- /team -->

## People

Refer to people in reports and docs by role: "the human", "the product owner"
or "the reviewer", with they/them. No names or emails in docs.

## Local notes

Machine and tool quirks every agent must know, one line each.
<!-- Examples:
- On Windows, PowerShell may block `npm.ps1`: use the Bash tool or `npm.cmd`.
- If a command wrapper garbles output or exit codes, rerun the command without it.
-->

{{LOCAL_NOTES}}
