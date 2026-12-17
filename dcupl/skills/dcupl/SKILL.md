---
name: dcupl
description: Use for any dcupl ecosystem work — authoring data models, app loader configs (`dcupl.lc.json`), or workflow templates; running a workflow locally (`dcupl workflow dev`); querying tabular data via the `dcupl app` daemon or a deployed application's MCP tools (facets, aggregations, filtered queries); writing dcupl scripts (custom operators, sort or `endpoint` scripts) and scripted endpoints in `api/*.api.json`; scaffolding (`dcupl init` / `generate`); credentials via `dcupl config set`; or syncing files with the dcupl cloud (`dcupl files`). Trigger on phrases like "write a model", "build a workflow", "run a workflow locally", "local runner", "configure a loader", "what fields does a ModelDefinition have", "how many X are there", "breakdown by Y", "push files to dcupl", "pull from dcupl", "what changed", "configure my dcupl credentials", "set up apiKey", "write a script", "custom operator", "add an endpoint", or when the user works with `*.dcupl.json`, `dcupl.lc.json`, `api/*.api.json`, or workflow templates.
---

# dcupl

The dcupl ecosystem in one skill. Identify the task, then read the matching reference file.

## Orient first: are you in a dcupl workspace?

Before anything else, determine whether the current directory is a dcupl workspace — look for `dcupl.config.json`, `dcupl.lc.json`, or an installed `@dcupl/*` package. This changes how you work:

- **In a workspace** — new apps and data are wired through the **Loader**. Whenever you add a data file, model, or link, you must also register it in `dcupl.lc.json`, or the loader won't see it.
- **Not in a workspace** — don't start authoring loosely. Ask the user whether there's a related workspace or dcupl console project elsewhere, and guide them through a proper setup (`dcupl init`, or bootstrap from an existing console project) before adding data.
- **Version it in git.** A dcupl workspace is source — models, loader config, workflows, and data all benefit from history. If the workspace isn't a git repo (`git rev-parse --is-inside-work-tree` fails), suggest `git init` before you start changing things, so the user can review and roll back. See "Wrapping up every turn" for committing as you go.

## Then: confirm the CLI version is 2.0.0 or newer

This skill is written against the stable **`@dcupl/cli` 2.0.0** (`@dcupl/*` 2.1.0). Every recipe here needs CLI 2.0.0 or newer — `files push --concurrency`, the text-only allowlist, and the large-file upload session in `references/cloud-sync.md` among them, and the type inference in `references/querying.md` and `references/model-authoring.md` is the one of the `@dcupl/*` 2.1.0 that CLI 2.0.0 bundles (older CLIs bundle an SDK that can read `"06112"` as `6112`). A workspace often pins an older `@dcupl/cli` in `node_modules` that lags the user's global `dcupl`, and older CLIs lack newer subcommands/flags (and some pre-1.3.4 versions silently exit 0 on an unknown subcommand rather than erroring — success-looking no-ops). So check what you're actually running before relying on any recipe here:

```bash
dcupl --version               # what's on PATH (typically the global install)
npx --no -- dcupl --version   # what the project's node_modules resolves; never downloads
```

Keep `--no --` on every `npx` of the CLI: without it, npx downloads whatever npm package is named `dcupl` when the project has no local CLI, and in a session without a terminal it does so without asking. The CLI's package is `@dcupl/cli`, not `dcupl`. An error here means the project has no local CLI.

- **Both current** → either works. Prefer bare `dcupl` to keep commands short.
- **Only the global is current** → use bare `dcupl`, not the `npx` form. The repo's `package.json` scripts (e.g. `npm run serve`) still hit the older local CLI — fine for `dcupl serve`, not for `dcupl app`.
- **Both old** → tell the user; recommend `npm i -g @dcupl/cli@latest` (or upgrading the workspace dependency) and confirm `dcupl --version` prints 2.0.0 or newer afterwards. Don't try to work around it.

**CLI 3.0 and later need Node.js 24.22.1 or newer on Node 24, or 26.12.1 or newer** (`engines`: `^24.22.1 || >=26.12.1`), for every command. Node 20, 22 and 25 are no longer supported. So check `node -v` before you recommend `@latest`: on an older Node, such as Node 22 or a 24.x before 24.22.1, npm still installs the CLI with a warning (`npm warn EBADENGINE`), and then every `dcupl` command stops at startup with `dcupl needs Node.js ^24.22.1 || >=26.12.1, but this is Node.js <version>.` Upgrade Node.js first, on the machine and in CI images, then install.

**Local workflow runs need CLI 3.0.0 or newer.** `dcupl workflow dev`, `workflow run --local` and `workflow local` (see `references/workflows.md` → "Run locally") came with CLI 3.0.0. The runner runs on the CLI's own Node by default; `--docker` is for platforms without a prebuilt script sandbox (an Intel Mac, Windows on Arm), and `--node` points it at another Node binary.

Unknown flags and subcommands on a current CLI fail loudly — `dcupl app query execute --queries …` returns `{"code":"UNKNOWN_OPTION", …}`, usually with a "Did you mean --query?" hint — so a mistyped flag errors rather than silently returning unfiltered data. If a command instead does nothing and exits 0, suspect an old CLI and re-check the version.

## How to start a daemon — pick your source

`dcupl app create --load` loads a project; the source defaults to **local** inside a workspace. Use `--source` to choose explicitly.

| Goal | Where | Command |
|---|---|---|
| Ad-hoc data (no loader) | anywhere | `dcupl app create --json` → then `dcupl app data upsert …` |
| Local workspace files | in a workspace | `dcupl app create --load --auto-serve --json` |
| Local files | outside a workspace | `dcupl app create --load --lc-json <path> --auto-serve --json` |
| Remote console data | in a workspace | `dcupl app create --load --source remote --json` |
| Remote console data | outside a workspace | `dcupl app create --load --source remote --project-id <id> --api-key <key> --json` |
| Custom URL | anywhere | `dcupl app create --load --source url --base-url <url> --json` |

`--source remote` fills `projectId` from `dcupl.config.json` and `apiKey` from `dcupl.secrets.json` (version defaults to `draft`; override with `--version`).

**Which CDN host `--source remote` talks to** (dcupl/dcupl-cli#139): `--cdn-base-url <url>` > `DCUPL_CDN_BASE_URL` env > `cdnBaseUrl` in `dcupl.config.json` > mapping from `consoleApiUrl` (`api.dcupl.com` → `cdn.dcupl.com`, `api.dev.dcupl.com` → `cdn.dev.dcupl.com`; the old `dev.api` → `dev-cdn` pair still works) > SDK default (prod). Develop hosts follow `<service>.dev.dcupl.com` since 2026-09-22; `cdn.dev.dcupl.com` counts as a dcupl CDN only with `@dcupl/loader` from dcupl/dcupl#264 onwards — older SDKs need `dev-cdn.dcupl.com`. A dev project needs one of these set or the load 404s. `LOADER_CONFIG_FETCH_FAILED` now names the attempted URL (`--json`: `details.url` / `details.source`, api key redacted) — read it before guessing at credentials. The same resolution applies to `app loaders add` and `validate`.

## Or no daemon: a deployed application's MCP tools

A deployed dcupl application can serve its data as read-only MCP tools (`models`, `guide`, `query`, `aggregate`, `facet`, `pivot`, `metadata`, `suggest`, plus `endpoint_*` per scripted endpoint). If they are in your tool list and the question is about that application's data, use them instead of a daemon: the instance is already running, there are no files to load, and the workspace and CLI-version checks above don't apply. Start a daemon when the data is in local files, when you need to change models or data, or when no dcupl MCP server is connected. Arguments, the tool ↔ CLI mapping and the paging cap (`count` ≤ 1000): `references/querying.md` → "Querying via MCP".

## Routing

| Task | Read |
|---|---|
| Querying / analyzing tabular data with the `dcupl app` daemon (facets, aggregations, group-bys, filters, counts) | `references/querying.md` |
| Querying a deployed dcupl application through its MCP tools (`models`, `guide`, `query`, `facet`, `pivot`, …) | `references/querying.md` → "Querying via MCP" (that section and the operator table are enough; skip the daemon sections) |
| Cloud sync — `dcupl files` status/push/pull, per-file ops, version management | `references/cloud-sync.md` |
| Generating a model from a data file (`dcupl generate model --from`) | `references/model-authoring.md` |
| Adding quality rules / validators to a model (ask the user how restrictive first) | `references/model-authoring.md` → "Quality rules & validators" |
| Building, testing, running, or deploying a workflow (`dcupl workflow validate/test/run/deploy/undeploy/runners`) | `references/workflows.md` |
| Running a workflow locally, with no runner to deploy to or no dcupl account ("run workflow locally", "local runner": `dcupl workflow dev`, `run --local`, `workflow local start/status/logs/stop`) | `references/workflows.md` → "Run locally" |
| Reviewing / auditing a workflow file (`*.workflow-v3.json`) — esp. before flagging anything as a leaked secret | `references/workflows.md` — a `dcupl-files` node's `auth.apiKey` is normally a **reference** — `{{variables.x}}` or the api-key *document id* (20 alphanumeric chars), committed deliberately, not a secret. Don't flag those. A v4 **UUID** there is the key's secret *value*; mention it, since it works end to end. |
| Writing or registering a dcupl script (`script` / `async_script` / `sort` / `operator` / `endpoint` modes, `type: script` resources), or declaring scripted endpoints on a REST API template (`api/*.api.json` → `endpoints[]`, the `instance/<key>/endpoints/<path>` route) | `references/scripts.md` |
| Authoring a model, loader config, or workflow template | Stay here — see "Authoring playbook" below. |
| Validating that a workspace's loader, models, and data load cleanly | Stay here — see "Validate a workspace" below. |
| Project scaffolding (`init`, `generate`, `serve`) | Stay here — see "Project setup" below. |

Read a reference file with the Read tool only when the task calls for it — don't load all of them up front.

## Discovery rule — `dcupl schemas get` is your escape hatch

If you don't know what schemas exist, your first move is:

```bash
dcupl schemas list
```

It prints every authorable dcupl schema grouped by topic. To inspect one:

```bash
dcupl schemas get <Name>             # source, with JSDoc
dcupl schemas get <Name> --example   # source plus a curated example (only some schemas)
dcupl schemas get <Name> --json      # structured for piping
```

> ⚠️ `--example` only appends a curated example for a subset of schemas — `ModelDefinition`, `AppLoaderConfiguration`, `TemplateV3`, `WorkflowConfigV3`, and some workflow-node configs (e.g. `ScriptStepConfig`). For others (`DcuplCliConfig`, `Property`, `Reference`, `WorkflowVariable`) `--example` is a silent no-op that just prints the type/source. Don't rely on it for those.
>
> ⚠️ **Treat curated examples as shape guidance, not gospel — when an example and the schema disagree, the schema wins.** Examples have historically drifted from the live API; if one shows a field or sandbox global that the schema (or a reference file here) doesn't, trust the schema.

Schemas come from the project's installed `@dcupl/*` packages, so the output reflects the version actually in use. Confirm the live version with `dcupl version` if you suspect a mismatch.

**Reach for `dcupl schemas get <Type>` whenever you're stuck.** It's the highest-leverage diagnostic in the skill — in fresh-user testing it was the single most valuable escape hatch, used to discover undocumented config fields and resolve ambiguous shapes when docs were silent or wrong:

- `dcupl schemas get DcuplCliConfig` — what fields belong in `dcupl.config.json` (`consoleApiUrl`, `projectId`, paths, …)
- `dcupl schemas get AppLoaderConfiguration --example` — `dcupl.lc.json` shape, including the **Resource union** — data-resource `keyProperty` / `autoGenerateKey` / `csvParserOptions` live HERE, not in a standalone schema — plus `applications[].resourceTags`, `variables`, etc.
- `dcupl schemas get Reference` — `singleValued` / `multiValued` / `derive` / grouped references
- `dcupl schemas get ModelDefinition --example` — full property/reference/quality shape
- `dcupl schemas get AttributeQualityConfig --example` / `ModelQualityConfig` — quality flags & validators; per-attribute vs model-level split

> Note: there is **no** `DataResource` schema in the registry (`dcupl schemas get DataResource` errors). The data-resource shape is part of `AppLoaderConfiguration`'s Resource union.

If a question can be answered by "what fields does <schema> support?", run `dcupl schemas get` before guessing or grepping source.

## Ecosystem map

- **Model** — A data shape the user authors as `*.dcupl.json`. Defines properties, references between models, optional sample data, and quality rules. Schema: `ModelDefinition`.
- **App Loader Configuration** — `dcupl.lc.json`. Tells the loader what models, data files, transformers, scripts, and operators belong to an app, plus environment-specific variables. Schema: `AppLoaderConfiguration`.
- **Workflow** — Node-graph workflow definition (template format version 3) with triggers, steps (request, script, data-mapper, dcupl-instance, …), responses, and edges connecting them. Schemas: `WorkflowConfigV3` (the graph) and `TemplateV3` (template wrapping the graph with metadata).
- **Script** — One `.js` function body the SDK runs inside a `Dcupl` instance, registered in `dcupl.lc.json` as `type: script` + `scriptKey` and dispatched on `script_type` (`script`, `async_script`, `sort`, `operator`, `endpoint`). `endpoint` scripts answer HTTP routes on a deployed REST API instance against a read-only `dcupl` facade. No standalone schema — the resource shape is in `AppLoaderConfiguration`; the contract is in `references/scripts.md`.
- **REST API template** — `api/<key>.api.json` (`RestApi.Template` in `@dcupl/common-internal`; `dcupl schemas get rest-api-template --example`, dcupl/dcupl-cli#256). Describes one deployable API: `dcuplConfig` (project, key, `applicationKey`), `auth`, `vGuardEnabled`, and `endpoints[]` (`path`, `method`, `scriptKey`) served by the app runner at `instance/<key>/endpoints/<path>`. Scaffold with `dcupl generate api --name <key>`; deployed from the console's REST APIs page. See `references/scripts.md`.
- **`dcupl app` daemon** — A local in-memory engine for ad-hoc data analysis on CSV/JSON/NDJSON. See `references/querying.md`.
- **Cloud sync** — `dcupl files <subcommand>` (status/push/pull) does incremental, changed-only sync between the local workspace and a dcupl console version. See `references/cloud-sync.md`.

## Authoring playbook

For any artifact, the rule is the same:

1. `dcupl schemas list` — confirm which schema applies.
2. `dcupl schemas get <Name> --example` — read the canonical shape and a worked example.
3. Write the file. Match the field names exactly; the schema is the source of truth.

**References cheatsheet** (full guide: `references/model-authoring.md` → "Authoring references"):

- Simple FK: `{ "key": "<localColumn>", "type": "singleValued"|"multiValued", "model": "<RemoteModel>" }` — `key` is the local column, not the remote model name.
- Key values are coerced at join time: a numeric-string FK (e.g. orders.json `customerId: "65"`) **resolves correctly** against an `int`-keyed model. A **basic** reference only "misses" when the key genuinely doesn't exist in the remote model, and that miss is **reported** as `RemoteReferenceKeyNotFound` (with `meta.remoteModel` / `meta.remoteKey` on the `$DcuplErrorTrackingErrors` record), not swallowed silently. So most `RemoteReferenceKeyNotFound` errors are real dangling references, not type mismatches. (Resolved refs show `_dcupl_ref_: "hit"`; dangling ones `"miss"`.) **QueryReference misses are NOT reported** — see the composite-key section below.
- `derive: { localReference, remoteReference }` pulls a value across an existing Reference — it does NOT declare the relationship itself.
- There is **no declarative composite FK**. To reference INTO a composite-keyed model, use a **QueryReference** (a `query` with `${localColumn}` templates, evaluated per row) — full pattern + traps in `references/model-authoring.md` → "Composite keys — referencing INTO a composite-keyed model".
- Validate after changes: see "Validate a workspace" below; check `$DcuplErrorTrackingErrors` for `RemoteReferenceKeyNotFound` / `MissingReference`.

A CSV (or JSON/NDJSON) data file can be wired straight into `dcupl.lc.json` as a `type: data` resource bound to a model — there is no need to convert it to JSON first. The loader parses the file and types its columns from the model definition.

To **write a script or add an endpoint** — a custom query operator, a sort script, or an `endpoint` script plus its `endpoints[]` entry on a REST API template — read `references/scripts.md` first. It has the per-mode parameter contract (positional: `script_type` first, then `dcupl`/`options` or `query`/`item` or `request`, …), the `type: script` resource, the read-only `dcupl` facade and `request` shape an endpoint script gets, the sandbox limits (no `process`/`require`/`fetch`, 5 s budget), the template's path rules, the served route and how to try a script (console Run panel, tester, `curl`). Scaffold with `dcupl generate script --file-name <x>.js --mode endpoint|script|operator|sort` (default mode `operator`, `scriptKey` derived from the file name) and `dcupl generate api --name <key> --endpoint "GET <path>=<scriptKey>"` (writes `dcupl/api/<key>.api.json` and an `endpoint`-mode starter for every script the loader config does not know).

### Workflows v3 — important version warning

`@dcupl/common-internal` exports both a legacy v2 workflow type (`Workflow.Template` namespace, with `trigger[]` and `steps[]` arrays) and the v3 schemas (`WorkflowConfigV3`, `TemplateV3`, with unified `nodes[]` and `edges[]`). **Always author against v3.** Do not produce v2 templates. If the user's existing files look like v2, flag it and ask before extending them.

To **author, build, validate, test, run locally, or deploy** a workflow, read `references/workflows.md`. Beyond the CLI loop it documents the parts schemas don't cover and that are easy to get wrong: how data flows between nodes, custom input/output ports and the per-run `$state` side channel (and what neither can do), the `script` node sandbox (its `_csv`/`_json`/… helpers — note bare `csvToJson` does NOT exist), `dcupl-files` read/write output shapes and the project-workflow `apiKey`, that `deploy`/`test` ship the local file without a `push` (`dcupl files push` only keeps the console copy in sync), and how to debug a failing run with `dcupl workflow test` / `run`, which print the execution id, the per-node trace and the response body (`--json`: a `response` field; warnings on stderr). Per-node config schemas live in `dcupl schemas` under the group "Workflow Nodes": `dcupl schemas list`, then `dcupl schemas get <NodeTypeConfig> [--example]` before authoring a node's `config`. **Fastest start: copy a workflow already deployed in the project** via `dcupl files read --path workflows/<x>.workflow-v3.json`.

## Validate a workspace

After authoring or changing a model, loader config, or data file, confirm the workspace actually loads. **`dcupl serve` does not validate** — it only serves the workspace files over HTTP; it never parses models or loads data, so a green `serve` says nothing about correctness.

**Validate before AND after you change anything.** Run `dcupl validate` (with `--app-key <key>` when the workspace has multiple app slices — see "Multi-app slices") *before* touching models/loader/data to capture a baseline, and again *after*. Comparing the two reports is what tells you whether your change fixed something, broke something, or merely shifted the error counts — a single after-the-fact run can't distinguish "this error was already here" from "I just introduced it." Once validate is clean (or no worse than baseline), **start the app locally and probe your actual change** with `dcupl app` queries / `fn` commands (see `references/querying.md`) — validate confirms the project *loads*, but only a real query confirms your model/data behaves the way you intended.

`dcupl validate` is the one-shot check: it loads the whole project through its loader in an ephemeral daemon, classifies what the loader + parser found, and tears everything (daemon + any auto-spawned serve) back down. Run from the workspace root:

```bash
dcupl validate --json
# remote console project instead of a local workspace:
dcupl validate --source remote --project-id <id> --api-key <key> --json
```

For the raw error records instead of the report, run the daemon sequence yourself: `dcupl app create --load --auto-serve` → `dcupl app build` → `dcupl app query execute --model '$DcuplErrorTrackingErrors'` → `dcupl app destroy` (quote `'$DcuplErrorTrackingErrors'` so the shell doesn't eat it).

**By default it's a report, not a gate.** Without `--fail-on`, `dcupl validate` exits `0` whenever it produced a report, *critical findings included*, so exit `0` does NOT mean your project is clean: parse the JSON to decide pass/fail. A non-zero exit comes with a `{success:false,…}` envelope and no report: validate couldn't run (e.g. the daemon wouldn't spawn) or the project couldn't load at all (an unparseable lc.json gives `LOADER_CONFIG_FETCH_FAILED`, an unknown `--app-key` gives `LOADER_PROCESS_FAILED`).

**For CI, gate on the exit code with `--fail-on critical`** (dcupl/dcupl-cli#388): it exits `1` when the project failed to load, its findings could not be read back from the daemon (fails closed, reason `could not read the findings: …`), or it has any critical finding, and still prints the report; `--fail-on warning` fails on warnings too. The JSON then carries `gate: { failOn, failed, reason?, loadOnly? }` and the reason goes to stderr. Exit `1` with a `{success:false,…}` envelope instead of a report means, as without the flag, that validate couldn't run or the project couldn't load at all. **Don't gate CI with `--quality false`.** With it no error tracking runs, so the gate covers the load only (`gate.loadOnly: true`, Gate line `quality checks off: load only`). A missing or broken data file is a `ResourceError` finding, not a failed load, so with `--quality false` it passes the gate (so does a missing or broken model file). Keep quality checks on in CI if missing data files must fail the build. For a before/after comparison while authoring, keep using the JSON counts below.

The JSON shape: `{ ok, source, load:{ok,error?}, models:{total,empty[],autoGenerated[]}, errors:{ total, bySeverity:{critical,warning}, byGroup, byType, truncatedGroups[], records[] }, summary:{critical,warnings}, gate? }`.
- **`load.ok:false`** (`Load FAILED — <reason>`) → the workspace didn't load at all. Fix this first; the other signals are empty/unreliable until it loads. It is rare in a report: a load that fails outright (unparseable lc.json, unknown `--app-key`) exits `1` with the `{success:false}` envelope instead, and a missing or broken data or model file is not a failed load: the workspace loads (`load.ok:true`) and the file shows up as a `ResourceError` critical.
- **`summary.critical`** = structural problems: `ModelDefinitionError` (a model is broken) + `ResourceError` (a resource didn't load). These are the ones that actually need fixing.
- **`summary.warnings`** = data-level findings: `ReferenceDataError` (dangling cross-model refs), `PropertyDataError` / `DataContainerError` (value/type nits). Frequently intentional — the running app resolves refs once more data loads — so a healthy project commonly still shows some. **Severity is the CLI's own classification (`ModelDefinitionError`/`ResourceError` = critical, the rest = warning, unknown groups = critical); the SDK emits no severity.**
- **`models.empty`** = defined models that loaded zero records (usually a wrong path or a resource that didn't load). **`models.autoGenerated`** = models whose schema was inferred rather than declared — intentional, or a symptom of a declared model file that didn't load.
- **`errors.records`** = capped at `--limit` (default 10); each names `model`, `attribute`, `errorGroup`, `errorType`, `title`. It is a *sample*, not the full list — `--json` does not lift the cap, raise `--limit` instead (and even then a group stores at most 1000 records, see below). For the full taxonomy see "Model & data errors" below.
- **`errors.total` / `bySeverity` / `byGroup` / `byType`** = **exact** counts (dcupl/dcupl-cli#209): they are summed from `$DcuplErrorTrackingSummary`, so a group with 44k errors reads 44k, not 1000. **`errors.truncatedGroups`** lists every `(model, attribute, errorType)` group whose stored records are only a sample — `{ model, attribute, errorType, totalCount, storedCount }` — and the text output repeats them under "Truncated groups"; `[]` means nothing was capped (see the record cap under "Model & data errors").

A `summary` of all zeros with `load.ok:true` and empty `models.empty`/`autoGenerated` is a clean workspace.

Notes:
- **Layout / `--auto-serve`.** For a local workspace, validate auto-spawns a throwaway `dcupl serve` (on by default; `--no-auto-serve` to opt out) and cleans it up afterward. `dcupl serve` roots its static files at `./dcupl/`, so this assumes `dcupl.lc.json` lives under `dcupl/`. For a **flat** layout (lc.json at the project root), `--auto-serve` spawns a serve rooted at `./dcupl/` and every loader fetch 404s (failing with a misleading `serve did not become reachable` / `applicationKey default does not exist`). Either move files under `dcupl/` (conventional), or start serve yourself first (`dcupl serve .`) and run `dcupl validate --no-auto-serve --lc-json dcupl.lc.json`. Inside a workspace, `--lc-json` otherwise auto-resolves from `dcupl.config.json`'s `loaderPath`.
- **Multi-app slices.** Pass `--app-key <key>` (and `--env` / `--tag` / `--var`) to validate one application slice's resource set — same flags as the daemon's process step. See "Multi-app slices" below.
- **Large datasets can OOM the internal daemon — raise the heap or skip error tracking with `dcupl validate --max-memory <MB>` / `--quality false`** (both are passed through to the daemon). Error tracking materializes one record per problem cell — a wide/sparse dataset is millions of records and the build is heavy; if it crashes (`FATAL ERROR: Reached heap limit`), re-run with `dcupl validate --max-memory <MB>` to raise the heap. `--quality false` gives a structural-only load (parses + counts every row, skips error tracking): a clean run then shows only that the loader ran. A missing or broken data file is no longer reported (its model only lands in `models.empty`), so check that list, and don't gate CI on a `--quality false` run. (For ad-hoc digging you can still drop to the manual daemon `dcupl app create --load --auto-serve --max-memory <MB> [--quality false] …` and query `$DcuplErrorTrackingErrors`; see `dcupl app create --help` / `references/querying.md`.)
- **Self-cleaning.** Every run tears down its own daemon and auto-serve; confirm nothing leaked with `dcupl app list` (`[]`). No `npm install` needed — the daemon ships its own `@dcupl/*`; error tracking is on by default.
- **The loader's CSV parser coerces values, and the resulting error type varies — sometimes there is no error at all.** A non-numeric cell on a **key** column surfaces as `WrongDataType` (with `expected` / `rawValue` / `typeof` in `meta`); a cell that `parseInt` can only *partially* read (e.g. `"12.5 kg"` → `12`, `"29.5 inches"` → `29`, or `"1.2"` → `1` for an `int`) is **kept as the coerced value but reported** as `WrongDataType` with `meta.lossy: true` plus `meta.rawValue` / `meta.coercedValue`. A dropped leading zero on an `int` or `float` property (`"06112"` → `6112`, `"007"` → `7`) is reported the same way (`meta.lossy: true`; the loaded value is the number, so declare postal codes and article numbers as `string`). Other representation-only differences (`"4.0"` → `4`, whitespace, `"0"`) are not flagged. An empty cell is reported as `UndefinedValue` in an `int`, `float` or `string` column alike. Non-numeric cells in an `int` or `float` column (`"foo"`) load no value and are reported once per column, not once per row: a single `WrongDataType` whose `meta.rowCount` counts the failing cells and whose `meta.rawValue` shows one example, so one error record can stand for every row of an entirely non-numeric column. **Don't assume a specific error *type*** — read the `errors` breakdown to see what's actually present, and for numeric columns sanity-check the loaded values against the source (a clean error list does NOT prove numeric values weren't silently mangled or dropped — start a daemon and probe with `isTruthy:false`, comparing aggregate counts).
- **For richer queries against the loaded app** — `fn aggregate` (requires a `--types` argument), `fn groupBy`, filters, sorting, pagination — `dcupl validate` is a one-shot report and leaves no daemon behind; start one with `dcupl app create --load` and use the `dcupl app` verbs documented in `references/querying.md`. Read that file for the full `fn` verb signatures rather than guessing.

## Multi-app slices — `applications[].resourceTags` + `--app-key`

A single workspace can expose **multiple apps**, each loading only a tagged subset of the resources. Use this when one project holds several conceptually distinct datasets (catalog vs sales, prod vs staging variants, …) and you want a daemon that holds only one slice at a time.

In `dcupl.lc.json`, declare each app under `applications[]` with the tags it should load, then tag each resource:

```json
{
  "applications": [
    { "key": "default", "name": "Default", "description": "All models" },
    { "key": "catalog", "name": "Catalog only", "resourceTags": ["catalog"] },
    { "key": "sales",   "name": "Sales only",   "resourceTags": ["sales"] }
  ],
  "resources": [
    { "type": "model", "url": "${baseUrl}/models/articles.dcupl.json",  "tags": ["catalog"] },
    { "type": "data",  "model": "articles",  "url": "${baseUrl}/data/articles.csv",  "tags": ["catalog"] },
    { "type": "model", "url": "${baseUrl}/models/customers.dcupl.json", "tags": ["sales"] },
    { "type": "data",  "model": "customers", "url": "${baseUrl}/data/customers.csv", "tags": ["sales"] }
  ]
}
```

`default` here has no `resourceTags` — it loads everything. Sliced apps load only resources whose `tags[]` intersects their `resourceTags[]`.

`dcupl generate script` (every `--mode`), `generate operator`, `generate transformer` and `generate api` tag the resource they register with the application's `resourceTags`, so a tagged application loads it (an untagged endpoint script in a tagged app reports `EndpointScriptMissing`). For script, operator and transformer, pick the application with `--app <key>`; without it the only application in `dcupl.lc.json` is used. With several applications and no `--app` the resource keeps `tags: []` and a warning is printed; an unknown `--app` fails with `GENERATE_UNKNOWN_APP`.

To spin up one slice, pass `--app-key`:

```bash
# Catalog only — loads articles + vendors
dcupl app create --app catalog --load --app-key catalog --auto-serve --max-memory 4096 --json

# Sales only — loads customers + orders
dcupl app create --app sales --load --app-key sales --auto-serve --max-memory 4096 --json
```

Each slice gets its own daemon (and its own `--app <id>` for downstream commands). Apps reuse the same `--auto-serve` host across daemons (ref-counted), so a second slice is cheap to spin up. The full `ApplicationConfiguration` shape (`key`, `name`, `description`, `resourceTags`, `variables`, …) is in `dcupl schemas get AppLoaderConfiguration`.

## Project setup

- `dcupl init` (alias `dcupl new`) scaffolds a project from a starter template (`--starter`):
  - **`minimal`** — sample model + data files and an example `dcupl.lc.json`.
  - **`empty`** — empty `data`/`models`/`workflows`/`api` folders and a bare `dcupl.lc.json` (no sample resources).
  - **`existing`** (`existing console project`) — bootstraps from an existing dcupl console project (prompts for project, pulls files via the sync engine, writes config). Passing `--project-id <id>` skips the starter prompt and assumes this flow. For a fully non-interactive bootstrap pass `--name <folder>`, `--project-id <id>` **and** `--api-key <key>` (the key is written to the gitignored `dcupl.secrets.json`); without a terminal, `init` names a missing flag instead of prompting. `init --json` never prompts either, but its JSON result does not list the pulled files — run `dcupl files status` / `dcupl files list` afterwards to see what arrived.
  - By default `dcupl init` creates a new subfolder (`--name <folder>`, or a bare positional: `dcupl init <folder>`).
  - To scaffold **into the current directory** instead, use `dcupl init --here` or `dcupl init .` — useful when a folder already holds data files you want to turn into a workspace. In this mode pre-existing files are never overwritten (an existing `.gitignore` is kept as-is), and it refuses if the directory already contains a `dcupl.config.json`. **Prefer `--starter empty` with `--here`** — `minimal` would drop sample files the user then has to delete.
- `dcupl generate <type>` scaffolds one of (exact choices): `model`, `script`, `transformer`, `operator`, `typescript`, `json-schema`, `test-setup`, `test`, `test-config`, `workflow`, `api`. (Note: it's `typescript`/`json-schema`, NOT `type`/`schema`. `generate workflow --name <key>` writes `dcupl/workflows/<key>.workflow-v3.json` — `<baseFolder>/workflows/`, inside the folder `dcupl files push` syncs (dcupl/dcupl-cli#288) — from a preset chosen with `--template`: `read-transform-write` (the default; reads and writes dcupl files, needs a project API key) or `request-response` (reads no project data, no API key: a `POST`/`GET /<key>` request trigger, a script that greets the `name` from the JSON body or query string, and a response, so a deployed copy runs straight away with `dcupl workflow run <key> --runner <uid> --body '{"name":"Ada"}'`) — and prompts for the key if `--name` is omitted, so always pass it in agent contexts. `generate model --from <data file>` infers a model from CSV/JSON — see `references/model-authoring.md`. `generate script --file-name <x>.js --mode endpoint|script|operator|sort` writes `dcupl/scripts/<x>.js` with that mode's starter and registers it under a `scriptKey` derived from the file name (default mode `operator`). `generate api --name <key> [--endpoint "<GET|POST> <path>=<scriptKey>"]...` writes `dcupl/api/<key>.api.json` and scaffolds + registers an `endpoint` script for every unknown `scriptKey` — it is `--name`, not a positional. Both skip a file that already exists and report it as `skipped: [{ type, file, reason: "exists" }]` in `--json` (`generated: []`; `file` is the absolute path, so you can tell which artifact was kept — `generate api` can also skip endpoint scripts). `--force` overwrites: for `generate script` it replaces the file with the starter; for `generate api` it rewrites the template with a **new auth key** (clients of a deployed API stop authenticating) and only the `--endpoint`s given (hand-added endpoints are dropped), and it never overwrites endpoint scripts. The CLI warns about this only outside `--json`, so don't rerun with `--force` after a `skipped` without checking the existing template first. With `--json` and no `dcupl.lc.json` they print exactly one JSON document (`GENERATE_NO_LOADER`) and exit 1 (dcupl/dcupl-cli#260, dcupl/dcupl-cli#261). Both prompt when the name/file flag is missing. See `references/scripts.md`.) **Caveat:** several `generate` subcommands are interactive and crash with a raw `ExitPromptError` stack trace in non-TTY/agent contexts (e.g. `generate test` has a prompt with no backing flag). But `generate model --from … --json` works well — it emits structured JSON including a `diagnostics[]` array (`inferredType`, `observedTypes`, `conflict`, `emptyRate` per column) and the chosen `keyStrategy` (it detects duplicate-key columns and falls back to `autoGenerateKey`); when scripting, read that JSON rather than re-parsing the file. `config get --json` also works (apiKey redacted). Only `config set` still ignores `--json` and prints human output.
- `generate typescript|json-schema --json` print exactly one JSON value (dcupl/dcupl-cli#288) — a workspace without model files gets a `GENERATE_NO_MODELS` error envelope — and `generate json-schema` maps `float` properties to `number`.
- `dcupl serve` runs a local dev server (NestJS + Express, default port 8083). It is a managed resource: list every running serve (manual or `--auto-serve`-spawned) with `dcupl serve list`, and stop one with `dcupl serve stop --port <p>`. `dcupl app list` also shows which serve each daemon is talking to (SERVE column).

For exact options, prefer `dcupl <command> --help` over guessing.

## Important notes

Standalone rules that don't belong to one workflow but apply across the skill.

### Wrapping up every turn

These apply to **every** dcupl interaction — they're how you close out a turn so the user stays oriented and in control:

- **Summarize the CLI commands you ran.** If a task required `dcupl` commands, end your response with a short, copy-pasteable list of the key commands (in order, with placeholders filled in). The user should be able to read it and understand — and recreate — exactly what happened, without re-reading the whole transcript. Skip this only for pure conversation where you ran nothing.
- **End with meaningful follow-up questions.** Close by asking one or two concrete next steps phrased as questions the user can just say yes to — *"Want me to break this down by region too?"*, *"Should I wire this model into `dcupl.lc.json` and validate?"*, *"Ready to deploy this to the dev runner?"*. Make them specific to the data/task at hand, not generic ("let me know if you need anything"). Good follow-ups help the user discover what dcupl can do and surface insights they hadn't thought to ask for.
- **Suggest committing meaningful changes.** If you created or changed something worth keeping — a model, loader config, workflow, or a documented data fix — and the workspace is under git, offer to commit it with a clear message (or remind the user to). Don't commit unprompted; surface it as the natural next step. If the workspace isn't versioned yet, suggest `git init` first (see "Orient first").

### Data is not edited by hand

dcupl data should normally **not** be altered manually. Invalid, messy, or unnormalized data should flow through a **deterministic data workflow** so the transformation stays repeatable and reviewable. If you spot data that needs fixing or normalizing, suggest creating such a workflow in the dcupl console rather than editing the file. Only if the user insists may you alter data in place or create a "fixed" variant. If you do create a fixed variant, ask the user whether you should document the fixes in a separate `.md` file — so the workflow can be built from it afterwards.

### Keying data resources — `keyProperty` collisions are detected, but data is still lost

A `type: data` resource may set `options.keyProperty` to key records by a column. **dcupl detects key collisions and reports them in two places**: `dcupl app build --json` returns a top-level `collisions[]` array (`{ model, keyProperty, duplicateCount }`) summarizing duplicates per model, and `$DcuplErrorTrackingErrors` carries a `NonUniqueKey` record for each duplicated key. **The data loss is still last-wins**: among rows that share a key the last one wins as a whole (dcupl/dcupl#389), the replaced rows are not preserved, and `$DcuplErrorTrackingErrors` records one `NonUniqueKey` per replaced row. Before choosing a `keyProperty`, verify the column is genuinely unique: facet it, or compare the loaded record count to the input row count.

`keyProperty` accepts a string for a single column (`keyProperty: 'ID'`) or a non-empty array for a composite key (`keyProperty: ['ID', 'Language']`). Composite parts are joined into the internal `.key` with `keyPropertySeparator` (default `'::'`, configurable per resource/container/model). Each part is stringified via `String(value)`, so `null`/`undefined`/`''` produce distinct keys — but a row whose single `keyProperty` value is `undefined`/`null`, or whose composite parts are all missing, is dropped as `MissingKey` (dcupl/dcupl#389). A composite key with only some parts missing keeps the `'undefined'`/`'null'` part. Multi-variant data — one row per ID per language/region — is the canonical case for composite keys. If even the composite isn't unique, fall back to `autoGenerateKey: true` (random keys, all rows kept) or a transformer.

Prefer declaring `keyProperty` in **one place** — either the model or the data resource — for clarity about where the key comes from.

### Model & data errors — `$DcuplErrorTrackingErrors`

While quality checks are on (`quality.enabled`, the default; `errorTracking` alone does not switch them off), the internal Model `$DcuplErrorTrackingErrors` collects every error a Model or its Data may have. When diagnosing model/data problems, query this Model to see which errors are actually present rather than guessing. Each record carries `type`, `errorGroup`, `errorType`, `title`, and (where relevant) `model`, `itemKey`, `attribute`, `description`, `meta` — plus `groupTotal` / `truncated` (see the record cap below).

> ⚠️ **Record cap.** The model stores at most **1000 records per error group** (`maxErrorsPerGroup`, an OOM guard). The SDK exposes the **true totals without lifting the cap** (dcupl/dcupl#204): query the companion model `'$DcuplErrorTrackingSummary'` — one record per `(model, attribute, errorType)` group with `totalCount`, `storedCount` and `truncated` — and every stored `$DcuplErrorTrackingErrors` record carries `groupTotal` / `truncated` (facet or filter on `truncated` to spot capped groups). `dcupl validate` already does this for you — its totals and `errors.truncatedGroups` come from that summary (dcupl/dcupl-cli#209). For manual daemon queries, read totals from `dcupl app query execute --model '$DcuplErrorTrackingSummary'`, not from the error model: `query execute` and `fn facets` against `$DcuplErrorTrackingErrors` count only the stored records (44k identical errors facet as `count: 1000`). See **Validate a workspace** above for the exact commands to load a workspace and query these Models.

The error taxonomy lives in the SDK at `@dcupl/common` → `QualityAnalyzer` (`packages/common/src/types/quality.types.ts`):

- **Model errors** (`type: 'model'`)
  - groups: `ReferenceDataError`, `PropertyDataError`, `DataContainerError`, `ModelDefinitionError`
  - types: `UndefinedAttribute`, `InvalidValidator` (a quality validator failed — `loose` handling kept the value, `strict` dropped it), `UndefinedValue`, `NullValue`, `WrongDataType`, `NonUniqueKey`, `MissingModel`, `MissingProperty`, `MissingReference`, `UnknownExpressionVariable`, `RemoteReferenceKeyNotFound`, `InvalidModelDefinition`, `UnknownColumn` (a CSV column present in the data but not declared on the model; its values are silently dropped)
- **Loader errors** (`type: 'loader'`)
  - groups: `LoaderConfigError`, `ResourceError`
  - types: `InvalidConfig`, `InvalidResource`

This list tracks the bundled `@dcupl/common` version. Confirm the version actually resolved by the project with `dcupl version`; if it differs, re-check `quality.types.ts` in the project's `node_modules`.

### SDK runtime performance — production mode

When the user's app (browser, SSR or a Node service) loads once and only reads, suggest the production-mode options and point to https://docs.dcupl.com/sdk/advanced/performance#production-mode for the measured savings:

- `quality: { enabled: false }` — skips the quality checks in `dcupl.init()`; the more quality errors the data has, the more init time and memory this saves. Remove a deprecated `errorTracking: { enabled: true }`, or set it to `false`; it keeps the checks on. Items, facets and query results stay the same; what goes away is the quality report (`$DcuplErrorTrackingErrors`, `$DcuplErrorTrackingSummary`, `dcupl.quality.errors.summary()` lists only loader errors). Keep it on where the app or a person reads those errors; run `dcupl validate` in CI instead.
- `performance: { retainStagedData: false }` (sealed) — drops the staged raw rows after `init()`. Afterwards every data or model write throws `DcuplSealedError` and `init()`/`update()` resolve `false`; only for instances that never update.
- `performance.clone.enabled: false` — reads return the stored items instead of deep copies; only when the code never mutates returned items.
- `performance.cache.maxSize` — caps each list's cache and the query indices (default 64 MiB) in long-running processes.

Ask before switching quality off: some apps show the quality report to their users.

## When to flag back to the user

- The user asks you to author a workflow and the existing files are v2.
- `dcupl schemas list` returns nothing or errors — likely the user isn't inside a project that has `@dcupl/*` installed; ask.
- A schema referenced in the user's files isn't in `dcupl schemas list` — flag a possible version mismatch.

## Bugs and feature requests — dcupl/feedback

When dcupl itself gets something wrong (a CLI command, the SDK, a schema or a runner doesn't do what its `--help`, its schema or the docs at docs.dcupl.com say, and the cause is not the user's config or data), or the user needs something dcupl doesn't do yet, suggest filing it in the public repo **https://github.com/dcupl/feedback**: a [bug report](https://github.com/dcupl/feedback/issues/new?template=bug_report.yml) or a [feature request](https://github.com/dcupl/feedback/issues/new?template=feature_request.yml). Suggest searching its open issues first; a 👍 on an existing one counts.

- **Offer to draft it.** A bug report asks for the area, the version (`dcupl --version`, `npm ls @dcupl/core`), what you did (the exact command), what you expected and what happened; a feature request for the area, the problem, what would help and the workaround today. Fill those from the session.
- **The issues are public.** Leave out API keys, tokens, project IDs, customer data and file contents; reduce the case to a minimal sample.
- **Private matters go to support@dcupl.com**, not the repo: a contract or billing question, an incident in a production project, a security report.
- **Only for a real bug or a missing feature.** Don't add it to every turn, and not for a problem the user can fix in their own files.

## Commands to ignore

- **`dcupl test`** — removed (dcupl/dcupl-cli#288): it fails as an unknown command. Don't suggest it for anything; if the user asks, say it never ran tests and is gone.
