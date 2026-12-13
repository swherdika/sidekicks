# sidekicks

AI sidekicks for Scrum, as a Claude Code plugin. You stay the product owner
and decide at every gate; five role agents do the work and hand it to each
other through Markdown files in the project's `docs/`.

- `agents/`: the five role agents, used as `sidekicks:business-analyst`,
  `sidekicks:tech-lead`, `sidekicks:designer`, `sidekicks:developer` and
  `sidekicks:reviewer`.
- `skills/setup/`: the `/sidekicks:setup` command and its templates (workflow,
  project config, backlog, planning, design, the `CLAUDE.md` section).

The full workflow (roles, gates, Definitions of Ready and Done, story and
sprint templates) is in
[`skills/setup/templates/workflow.md`](skills/setup/templates/workflow.md).
Small technical or nice-to-have work skips the ceremony through its fast lane:
the business analyst writes the criteria, a developer builds it, and you give
one ok before the merge.

## Install

This repo is both the marketplace and the plugin, each named `sidekicks`.
Use the `claude` CLI, or the same commands as `/plugin …` inside a session.

From GitHub:

```sh
claude plugin marketplace add <github-user>/sidekicks
claude plugin install sidekicks@sidekicks
```

From GitLab, e.g. a copy of this repo on the office GitLab:

```sh
claude plugin marketplace add https://gitlab.example.com/group/sidekicks.git
# or over SSH
claude plugin marketplace add git@gitlab.example.com:group/sidekicks.git
claude plugin install sidekicks@sidekicks
```

Claude Code clones with the machine's own git credentials (a credential helper
for HTTPS, an ssh-agent key for SSH). Nothing goes in a file, and git must not
need to prompt. Add `#v0.1.0` (or any branch or tag) to the URL to pin a
version.

From a local folder, for testing: `claude plugin marketplace add ./sidekicks`,
or load it for one session with `claude --plugin-dir ./sidekicks`.

Install scope: `user` (the default) makes the plugin available in all your
projects. `--scope project` records it in the project's `.claude/settings.json`;
commit that file and every teammate sees the marketplace and the plugin, then
installs it once with the same `claude plugin install … --scope project`.

## Set up a project

In the project, run:

```
/sidekicks:setup solo
```

or `/sidekicks:setup team`. It writes, never overwriting a file that exists:

| File | What |
|---|---|
| `docs/workflow.md` | The workflow, the project's own copy |
| `docs/workflow-config.md` | Mode, check commands, design tool, git and merge rules, reviewers, local notes |
| `docs/backlog.md`, `docs/planning.md`, `docs/design.md` | Empty starting docs |
| `CLAUDE.md` | A section that imports the two workflow files and the start-of-session rule |

Then fill in every `TODO` in `docs/workflow-config.md`, approve the workflow
and the config (step 0), and bring the first request to the main session: it
sends it to the business analyst.

## Solo and team mode

| | solo | team |
|---|---|---|
| Who decides at the gates | the product owner | the product owner |
| Reaching the main branch | local merge after the product owner's ok | push + merge request where the team requires one, step 5 report as its description |
| Human reviewers | the product owner | the product owner, then 2 approvals on the merge request (configurable) |
| Commit messages | one line, Conventional Commits, no body, no trailer | one line unless the team uses another format |

Both modes keep the same gates, roles, Definitions of Ready and Done, and the
one-screen gate reports and the fast lane. Switch later by editing `docs/workflow-config.md`.

## Change things per project

- Settings: `docs/workflow-config.md`. Every agent reads it, and it wins over
  `docs/workflow.md`.
- The workflow: `docs/workflow.md` is the project's copy; change it after a
  retro.
- One agent: copy `agents/<role>.md` from this repo to the project's
  `.claude/agents/<role>.md` and edit it. The workflow then uses `<role>`
  instead of `sidekicks:<role>`.
- Rules for you across all projects (tone, language): your own
  `~/.claude/CLAUDE.md`, not this plugin.

## Update

```sh
claude plugin marketplace update sidekicks
claude plugin update sidekicks@sidekicks
```

Restart Claude Code afterwards. A release bumps `version` in
`.claude-plugin/plugin.json`; users stay on their version until it changes.
Projects keep their own `docs/workflow.md`: run `/sidekicks:setup` again to see
the differences and take in the new one.
