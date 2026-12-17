# dcupl-plugins

The dcupl skill for coding agents: Claude Code, Cursor, Codex, GitHub Copilot,
Gemini CLI and every other agent that reads [Agent Skills](https://agentskills.io).

[dcupl](https://www.dcupl.com) is a TypeScript SDK, a CLI and a Console that
give your app and your coding agent one typed model of your data. The `dcupl`
skill teaches an agent to author data models, app-loader configs
(`dcupl.lc.json`) and workflow templates, to query data through the `dcupl app`
daemon or a deployed app's MCP tools, to write dcupl scripts and scripted
endpoints, and to sync files with the dcupl cloud.

This repo is also a **Claude Code plugin marketplace**: a catalog of one or more
Claude Code plugins that install with the `/plugin` command, in Claude Code
(CLI) and the Claude desktop app.

## Installation

### Claude Code and the Claude app

In Claude Code or the Claude app, run:

```
/plugin marketplace add dcupl/dcupl-plugins
/plugin install dcupl@dcupl-plugins
```

The first command registers this marketplace; the second installs the `dcupl`
plugin from it. After installing, the plugin's skills are available
automatically (e.g. the `dcupl` skill triggers when you work in a dcupl repo).

### Cursor, Codex, GitHub Copilot, Gemini CLI and other agents

The skill is a plain [Agent Skills](https://agentskills.io) folder
(`dcupl/skills/dcupl/`: `SKILL.md` plus `references/`), so any agent that reads
skills can use it. The [`skills` CLI](https://github.com/vercel-labs/skills)
installs it from this repo; in your project's root, run:

```
npx skills add dcupl/dcupl-plugins
```

It asks which agents to install for. To skip the questions, name them:

```
npx skills add dcupl/dcupl-plugins -a cursor -a codex -a github-copilot -a gemini-cli -y
```

This puts the skill into `.agents/skills/dcupl/` in your project, the folder
Cursor, Codex, GitHub Copilot and Gemini CLI all read (`-a claude-code` adds a
link from `.claude/skills/dcupl`), and records it in `skills-lock.json`;
`npx skills update` pulls the latest version.

Add `-g` to install it for your user instead of one project. Then the skill goes
into `~/.agents/skills/dcupl` for all four agents (`-a claude-code` adds a link
from `~/.claude/skills/dcupl`); nothing is written to `~/.cursor`, `~/.copilot`
or `~/.gemini`. Cursor, Codex, GitHub Copilot and Gemini CLI all read
`~/.agents/skills/`.

| Agent | `-a` | Project folder | User folder (`-g`) |
| ----- | ---- | -------------- | ------------------ |
| Cursor | `cursor` | `.agents/skills/` | `~/.agents/skills/` |
| Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `gemini-cli` | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |

Other agents are in the `skills` CLI's
[agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

Without the CLI, copy the skill folder into your agent's skills folder:

```
git clone --depth 1 https://github.com/dcupl/dcupl-plugins /tmp/dcupl-plugins
mkdir -p .agents/skills
cp -R /tmp/dcupl-plugins/dcupl/skills/dcupl .agents/skills/
```

### The docs, for agents

The dcupl docs index themselves for agents at
[docs.dcupl.com/llms.txt](https://docs.dcupl.com/llms.txt) (all pages in one
file: [llms-full.txt](https://docs.dcupl.com/llms-full.txt)), and every docs
page is also available as markdown: append `.md` to its URL.

## Available plugins

| Plugin | Install | Description |
| ------ | ------- | ----------- |
| `dcupl` | `/plugin install dcupl@dcupl-plugins` | Skills for the dcupl ecosystem — data model authoring, app-loader configs (`dcupl.lc.json`), workflow templates, querying via the `dcupl app` daemon or a deployed application's MCP tools, project scaffolding, credential config, and cloud file sync. |

## Feedback

Bug reports and feature requests for dcupl (the SDK, the CLI, the console,
workflows, the docs and this plugin) go to
[dcupl/feedback](https://github.com/dcupl/feedback/issues/new/choose). Issues
there are public; anything private (contract, billing, a production incident,
a security report) goes to [support@dcupl.com](mailto:support@dcupl.com).

## Managing & updating

Plugins are versioned by git commit SHA (no pinned version), so **every push to
`main` is an update** for installed users. To pull the latest:

```
/plugin marketplace update dcupl-plugins
```

Other useful commands:

```
/plugin                          # interactive plugin manager
/plugin disable dcupl@dcupl-plugins
/plugin enable  dcupl@dcupl-plugins
/plugin uninstall dcupl@dcupl-plugins
/plugin marketplace remove dcupl-plugins
```

## Repository structure

```
dcupl-plugins/                          # the marketplace (this repo)
├── .claude-plugin/marketplace.json     # marketplace catalog — lists the plugins
├── dcupl/                              # the "dcupl" plugin
│   ├── .claude-plugin/plugin.json      # plugin manifest
│   └── skills/dcupl/                   # the "dcupl" skill (SKILL.md + references/)
└── scripts/                            # repo checks (see "Checks"), not part of a plugin
```

Add more plugins as sibling folders under the repo root (e.g. `dcupl-pm/`), each
with its own `.claude-plugin/plugin.json`, then add an entry to
`.claude-plugin/marketplace.json`. They install as `<plugin>@dcupl-plugins`.

## Local development

The `dcupl` skill is symlinked into `~/.claude/skills/dcupl`, so edits here are
picked up live by Claude Code (no reinstall, no restart):

```
~/.claude/skills/dcupl -> ~/Desktop/dcupl/dcupl-plugins/dcupl/skills/dcupl
```

Edit files in this repo and the running skill reflects changes immediately. To
test the packaged plugin (not the symlink) against the marketplace flow, install
from a local path:

```
/plugin marketplace add ./path/to/dcupl-plugins
/plugin install dcupl@dcupl-plugins
```

## Checks

The operator table in `dcupl/skills/dcupl/references/querying.md` (between the
`operator-semantics` markers) states each built-in query operator in the wording
of `operatorDescriptions` in `@dcupl/common-internal`
(`packages/common-internal/src/query-api/query-api.schemas.ts` in `dcupl/dcupl`),
the schema REST and the MCP tools validate with. Run the guard before pushing a
change to the skill and whenever that schema changes:

```
git -C ../dcupl fetch origin                   # the guard reads origin/main of the checkout next to this repo
node scripts/check-operator-table.mjs          # exit 1 and one line per difference when the table drifted
node scripts/check-operator-table.mjs --write  # copy the schema wording into the table, examples kept
node --test                                    # the guard's unit tests, the frontmatter limits, no prerelease references, no unscoped npx
```

The guard exits 0 when the table matches, 1 when it differs or is malformed and
2 when it could not check (unreadable schema, unreadable skill file, unknown
flag). Its output names the commit of `dcupl` it read (`… at origin/main (commit
c389f377 of 2026-11-05)`): an old commit there means the `git fetch` was skipped.

A match is one row per operator, in schema order, with the schema's wording and
three cells; the Example cell is empty or a `code` example, and a JSON example
names the row's operator. Every pair of markers in the file is checked. Between
the markers there is the table only, and a table row sits between them, not
right before or after. A `|` inside a cell is written `\|`, also inside `code`.

`--write` replaces the Semantics cell of a row that differs and leaves every
other byte of the row as written (the example with its `\|`, the padding); a row
that matches is not touched. It adds missing rows, restores the order, drops
duplicates and never deletes the row of an operator the schema does not list.

`node --test` also runs `scripts/skill-frontmatter.test.mjs`: every `SKILL.md`
in the repo keeps its `name` within 64 and its `description` within 1024
characters, the limits of the skill format (`claude plugin validate` does not
check them). The value is measured as a YAML parser reads it: plain or quoted,
on one line or wrapped onto further lines, or a block scalar (`>`, `|`). A value
the test cannot measure as a whole (a `: ` in an unquoted value, a list, a
nested map) fails it. Run it after every change to a skill's frontmatter.

`node --test` also runs `scripts/skill-no-prerelease.test.mjs`: the skills
describe the stable releases on npm `latest`, so no file under `dcupl/skills/`
names a prerelease version, the betas as a channel or an npm prerelease tag; it
lists every hit as `file:line`. A difference between two stable releases may
still be named (SDK 1.x vs 2.x).

`node --test` also runs `scripts/skill-no-unscoped-npx.test.mjs`: the CLI's
package is `@dcupl/cli`, and the unscoped names `dcupl` and `create-dcupl` are
not dcupl's. Without a local CLI, `npx dcupl …` downloads whatever package owns
that name, and an agent session confirms the download without asking. So no
file under `dcupl/skills/` fetches those names, with or without a version
(`dcupl@latest`) or quotes, through a package manager: `npx`, `npm exec`/`npm x`,
`-p`/`--package`, `pnpx`, `bunx`/`bun x`, `pnpm dlx`, `yarn dlx`,
`npm|pnpm|yarn|bun init|create dcupl`, `npm i`/`pnpm add`/`yarn add`/`bun add`, or
an `npm:dcupl` specifier. It reads shell lines, `\` continuations, and commands
written as JSON or argument arrays (an MCP server config's `"command": "npx",
"args": [...]`, a Dockerfile `CMD [...]`). The one allowed form is npx or
`npm exec` whose last yes-related flag stops the download (`--no`, `--no-yes`,
`--yes=false`, for npx also `--no-install`) with `--` right after it:
`npx --no -- dcupl --version`. Without the `--`, npm reads the command's flags as
its own. `npx @dcupl/cli …` is fine.

It needs Node 20+ and no install or network: the schema is read with `git show`
from the `dcupl` checkout (`--dcupl-repo <dir>` / `DCUPL_REPO`, `--ref` /
`DCUPL_REF`), or from a file with `--schema <query-api.schemas.ts>` /
`DCUPL_SCHEMA_FILE`. `scripts/` is outside the plugin folder and is not installed
with the plugin. There is no CI job: `dcupl/dcupl` is private, so a workflow in
this public repo cannot read the schema without a secret.
