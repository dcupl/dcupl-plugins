# dcupl — Workflow build / test / deploy

This reference covers the full loop: authoring a `TemplateV3` file, validating it locally and remotely, exercising it against a dev runner or on this machine (`workflow dev` + `run --local`, see "Run locally"), and deploying to production.

> **Schema first.** Before authoring any node, run `dcupl schemas get <NodeTypeConfig>` to read the exact field names. The schema is the source of truth for `config` field names — do not guess from memory.

> **Start from a real example, and distrust prose docs.** The fastest, least error-prone way to author a workflow is to copy one already working *in this project*: `dcupl files list`, then `dcupl files read --path workflows/<existing>.workflow-v3.json`. That gives you exact node shapes, a valid `apiKey`, and templating that is known to run on the runner — far more reliable than building from scratch. `dcupl schemas get <X> [--example]` is authoritative for `config` field *names*, but it does NOT describe runtime behavior (how data flows between nodes, the script sandbox API, what a node emits) — for that, read "Authoring node logic" below. Prose docs elsewhere may be stale and contradict the live schema; when they disagree, trust the schema and this file.

## Authoring conventions — do these every time

These make a workflow legible to the user and to whoever maintains it next. None are enforced by the schema; they're the difference between a workflow someone can pick up and one nobody dares touch.

1. **Plan out loud before you author.** Post a short summary first: list the planned nodes in execution order with one line each on what each does (trigger → fetch → transform → write → respond). It lets the user catch a wrong shape or missing step *before* you write any JSON, and it doubles as the note text in step 3.
2. **Give the workflow a descriptive note on the canvas.** Every workflow should carry a `ui.notes[]` entry briefly describing what it does — see "Canvas annotations" below for the markdown/size/placement convention. Reuse the plan from step 1 as its body.
3. **Write script-node code to be read — clean, formatted JavaScript.** Descriptive variable names (`cleanedRows`, not `r`), a header comment, named helper functions, inline comments where the logic isn't obvious, 2-space indentation with real line breaks (`\n` inside the JSON string — never a dense one-liner). See "Write the script to be read" below.
4. **English by default.** Code, comments, node `name`/`description`, port `displayName`s, and canvas notes are written in English unless the user asks for another language.
5. **Editing an existing workflow? Don't rearrange it.** Keep node ids, the order of `nodes[]` and `edges[]`, every existing `ui.positions` entry, and `ui.notes`. Append new nodes and edges to their arrays and place new nodes next to the node they connect to (use judgment; don't re-layout the canvas). This is correctness, not tidiness: positional fan-in (`$json.at(i)`) follows `edges[]` declaration order, so reordering edges silently changes what a script reads.
6. **Name what flows — use custom ports.** Where a node has more than one input or output, give the ports meaningful names (`rows`, `summary`, `write-result`) instead of piling everything onto `main`. See "Custom ports — name what flows" below.
7. **Use `$state` for small side-channel values.** Counters, ids, mode flags, debug/summary info that a later node (typically the response) needs but that isn't part of the data stream go into `$state` instead of extra edges. Row arrays and file contents stay on edges. See "`$state` — the small-value side channel" below.

---

## Template file — fields

`{ key, config: { version: "3", nodes, edges }, name?, description?, version?, variables?, ui? }`. `key` deploys as `<projectId>-<key>` (4–49 chars of `a-z A-Z 0-9 _ -`); `version` is a free label; `ui` (`positions`, `notes`) is editor-only.

- **Node:** `id`, `name?`, `description?`, `nodeClass` (`trigger` | `step` | `response`), `type`, `inputs`, `outputs`, `config`. `inputs`/`outputs` are **required arrays** (`validate` fails with `expected array, received undefined`); triggers have `inputs: []`, responses `outputs: []`. Steps also take `merge` (combines several input ports; needs ≥ 2, `merge-by-key` needs `key`) and `skip: true` (runs nothing, sends nothing on).
- **Edge:** `id`, `source: { nodeId, port }`, `target: { nodeId, port }`.
- **`variables`:** `[{ name, value, description }]` or a flat `{ "name": "value" }` map (string values only; the map is what console-api deploys and the runner reads — the SDK accepts both, dcupl/dcupl#327), resolved **at deploy** — deploy overrides > project variables (Global Workflow Variables) > the template's own — so redeploy after changing one. Read with `{{variables.name}}` in config, `$context.variables.name` in scripts.
- **Accepted but ignored by the runner** (leave out): edge `condition` / `transform` (an edge holds up to 1,000,000 items regardless).
- **Removed from the V3 schema** (dcupl/dcupl#480): edge `config` (its only field was `bufferSize`), node `executionMode` / `batchSize` (every node takes its whole input at once), `merge.timeout`, and the template's `config.catch` (route errors through each node's `error` port instead). The runner never read them. A stored template that still has them parses and the fields are stripped; don't write them, and `dcupl schemas get TemplateV3` no longer lists them.

## Node-type catalog

| `type` in JSON | Config schema | Schema command | Purpose |
|---|---|---|---|
| `trigger-request` | `TriggerRequestConfig` | `dcupl schemas get TriggerRequestConfig --example` | HTTP trigger: `path` (`:name` segments → `request.params.name`), `methods[]`, optional `auth: [{ "type": "api-key", "value": "<api-key-uid>" }]` (deploy resolves the uid to the key; none/empty = open). |
| `trigger-cron` | `TriggerCronConfig` | `dcupl schemas get TriggerCronConfig` | Cron trigger: `cronTime` (5 fields, or 6 with seconds), optional `timezone` (default UTC). |
| `request` | `RequestStepConfig` | `dcupl schemas get RequestStepConfig --example` | Outbound HTTP call: url, method, body, headers, autoParse, responseType. |
| `script` | `ScriptStepConfig` | `dcupl schemas get ScriptStepConfig --example` | User code in isolated sandbox. Config field is **`script`** (a string of code). |
| `data-mapper` | `DataMapperStepConfig` | `dcupl schemas get DataMapperStepConfig --example` | Field-mapping: origin→target mappings, optional model. |
| `dcupl-instance` | `DcuplInstanceStepConfig` | `dcupl schemas get DcuplInstanceStepConfig` | Loads a dcupl instance for in-workflow querying. |
| `dcupl-files` | `DcuplFilesStepConfig` | `dcupl schemas get DcuplFilesStepConfig` | Read/write files in dcupl cloud storage. |
| `dcupl-api` | `DcuplApiStepConfig` | `dcupl schemas get DcuplApiStepConfig --example` (CLI ≥ 2.3.2) | Calls the dcupl console API with the runner's own credentials: send mail, fetch a run digest, list recent runs. |
| `s3-files` | `S3FilesStepConfig` | `dcupl schemas get S3FilesStepConfig` | Read/write objects in an S3 bucket. |
| `azure-files` | `AzureFilesStepConfig` | `dcupl schemas get AzureFilesStepConfig` | Read/write blobs in Azure storage. |
| `git-files` | `GitFilesStepConfig` | `dcupl schemas get GitFilesStepConfig` | Read/write files in a git repository. |
| `sharepoint-files` | `SharepointFilesStepConfig` | `dcupl schemas get SharepointFilesStepConfig --example` (CLI ≥ 2.3.2) | Read/write/delete/move/copy files in a SharePoint document library over Microsoft Graph, with the customer's Entra app. Reads parse JSON, CSV and Excel into rows. |
| `validate` | `ValidateStepConfig` | `dcupl schemas get ValidateStepConfig --example` (CLI ≥ 2.3.2) | Checks every item against one of the project's models: valid items on `main`, invalid ones on `invalid` with `errors[]`. |
| `diff` | `DiffStepConfig` | `dcupl schemas get DiffStepConfig --example` (CLI ≥ 2.3.2) | Compares the items with one file of a files version by key: `added` / `changed` / `removed` / `unchanged`, counts on `main`. |
| `rest-api` | `RestApiStepConfig` | `dcupl schemas get RestApiStepConfig --example` (CLI ≥ 2.3.2) | Queries a REST API instance already deployed on an app runner (query, facets, aggregate, scripted endpoint, …), one call per item. |
| `run-workflow` | `RunWorkflowStepConfig` | `dcupl schemas get RunWorkflowStepConfig --example` (CLI ≥ 2.3.1) | Calls another workflow of the project on the same runner through one of its request triggers, once per item, in-process. |
| `response-script` | `ResponseScriptConfig` | `dcupl schemas get ResponseScriptConfig --example` | Code shaping the HTTP response. Config field is **`script`** (a string of code), plus an optional `headers` map. |
| `response-status` | `ResponseStatusConfig` | `dcupl schemas get ResponseStatusConfig` | Derive HTTP status from workflow completion state. **Config is an empty object `{}`** — no fields. |

To see the discriminated-union of all node shapes in one place: `dcupl schemas get WorkflowNode`.

> **Critical field names:**
> - `script`, `response-script` and `dcupl-instance` nodes: the code field is **`script`**, NOT `code`.
> - `response-status` nodes: `config` must be `{}` — the HTTP status is derived from completion state; there are no configurable fields.
> - `trigger-cron`: `cronTime` (not `cron`, not `expression`) + optional `timezone`.
> - `trigger-request`: don't use the paths `/validate` (POST) or `/status` (GET). The runner's own routes answer them first, so the workflow never runs and nothing warns you.

The five newest nodes (`run-workflow`, `rest-api`, `validate`, `diff`, `sharepoint-files`) have their own section below: "The newer nodes".

---

## Runtime limits — design within the envelope BEFORE authoring

Runners enforce hard budgets (sourced from the console `WORKFLOWS_RUNTIME` feature). **Neither local nor remote `validate` checks the time and memory budgets** — a workflow can be `valid: true` and still be structurally unable to ever finish. In testing, this single gap caused every run failure (~12 deploy/trigger/trace cycles, 4 redesigns). Typical dev-runner defaults (your project's effective values are exposed in `deploy --json` → `runtime` — check there before designing anything non-trivial):

| Limit | Default | Meaning |
|---|---|---|
| `workflowTimeout` | 10 000 ms | The whole run. The runner grants the **full** budget and only then a 3 s grace before the hard kill (dcupl-workflow-runner#82/#85) |
| `requestTimeout` | 5 000 ms | A single `request` node's fetch — this also bounds reading/parsing the response body, so a slow-trickling body lands on the `timeout` port instead of overrunning |
| `scriptTimeout` | 500 ms | One script of a `script`, `response-script` or `dcupl-instance` node; over it the node fails with `Script execution timed out after 500ms` (`dcupl-instance`: `Script execution timeout - 500ms`). isolated-vm is far slower than native Node — a transform that takes 80ms locally can blow this, and the same script can pass one run and fail the next (shared-runner CPU variance) |
| `max_heap_size` | 128 MB | Memory of a run; over it the run fails with HTTP 507 |
| `maxNodes` / `maxEdges` | 100 / 100 | Per workflow; checked by remote `validate` (`node-count-exceeded` / `edge-count-exceeded`) |

Fixed, not per project: 1,000,000 items on one edge; deployed key `<projectId>-<key>` 4–49 chars. Nodes of one topological layer start together (V3 graph engine, `Promise.all`); the feature's `workflowWorkers` is a V1 setting the V3 engine does not read.

The effective values for your project are currently exposed in exactly one place: the `runtime` object embedded in `dcupl workflow deploy --json` output. Check it before designing anything non-trivial.

Design consequences for payloads beyond ~1MB:

- **Parse at the fetch, not in a script.** A `request` node with `autoParse: true` parses CSV/JSON natively inside the request node (outside any script budget). Piping a multi-MB CSV string through `_csv.toJSON` inside a 500ms script budget will not survive.
- **Cut volume at the source.** E.g. a published Google-Sheet CSV URL accepts a `range` parameter (`…&range=C1:E44447` — header row inclusive) to fetch only the columns/rows you need.
- **Split big jobs across runs.** Drive one deployment with a trigger-body parameter (mode / range) and trigger it N times, instead of one mega-pipeline. Multi-port routing from a script (`_output.route`) pairs well with this.
- **Timeout attribution.** A run stopped by the workflow clock is reported as a **failed** run (not `completed`) and the timed-out node's error names the budget (`Workflow timeout of Nms (runtime.workflowTimeout)`) plus, for a `dcupl-files` node, its per-file ledger — read that before blaming the node.

---

## Authoring node logic — data flow, the script sandbox, and `dcupl-files`

`dcupl schemas get` gives you the *shape* of a node's `config`, but not how data moves between nodes at runtime or what a node actually emits. That runtime model is where most authoring time is lost — none of it is in the schemas, so it's documented here.

### How data flows between nodes

Every step receives an array of **items**, each `{ json: {...} }`, and emits the same shape on an output port. Edges wire one node's output port to the next node's input port (usually `main`). You reach incoming data two ways:

- **Inside a `script` node:** `$json` is a function. `$json()` is the `json` of every input item (an array); `$json.first()` / `$json.last()` / `$json.at(i)` one item's `json`, or `null` when there is none; `$json.fromPort(name)` the `json` of the items on one input port (see fan-in below). `$json.title` is `undefined` — read `$json.first().title`. `$items` has the same shape but yields whole items `{ json, pairedItem }`. What does **not** exist: `$json.all()` and a bare `items` global (both `undefined`). Alongside them: `$input` (`ports()`, `hasPort(name)`, `count()`, `countByPort(name)`), `$context` (`executionId`, `workflowKey`, `nodeId`, `variables`, `request` — the trigger request `{ method, url, headers, query, params, body }`), `$state` (`get`/`set`/`has`/`delete`/`clear`/`keys`/`values`/`entries`) and `$ports(portMap)`. A request trigger emits one item `{ method, headers, query, params, body }`.
- **Inside config string fields** of `request`, file (`dcupl-files`, `s3-files`, `azure-files`, `git-files`) and `dcupl-api` nodes (url, headers, body, path, content, mail fields, credentials): `{{…}}` placeholders, filled in **once per input item** — a file node runs its whole `files[]` list for every input item. Values are inserted with `String()`, so an object becomes `[object Object]`. `dcupl-instance` has no placeholders (its script reads `request`).
  - `{{$json.field}}` — a field of the item's json; a dotted path reaches nested fields (`{{$json.address.city}}`)
  - `{{$json}}` — the entire item json, as a JSON string
  - `{{variables.name}}` — a project/workflow variable. Names are a **flat** dictionary key, so `{{variables.a.b}}` looks up the literal key `"a.b"` rather than descending — use flat `snake_case`. Credential fields resolve these too: `dcupl-files` (`auth.apiKey`, `version`), `s3-files` and `azure-files` (their `auth.*` plus bucket/container), and `git-files` (`auth.user`, `auth.token`, and `repository.user`/`repo`/`branch`). A variable defined-but-empty resolves to `''` and reaches the remote as a bad credential — the console blocks deploy on a missing or empty variable.

    **Unresolved placeholders** (any namespace) raise `Unresolved template placeholder {{…}}` — never left in the text, never `''` (dcupl-workflow-runner#107). What fails depends on the node: `request`, `dcupl-files`, `git-files` — the **whole node** (one error item on `error`, the other items' results dropped; no `error` edge → the run fails); `s3-files`, `azure-files` — that item yields `{ error, files: [], ok: false }` on `main`, the rest go on; `dcupl-api` — that item goes to `error`, the rest go on.

    ⚠️ `git-files` resolves its auth/repo fields **once, before the item loop, against an empty item**, because the git client is built a single time per node execution. So `{{variables.*}}` and `{{request.*}}` work there, but `{{$json.*}}` does **not** — a per-item value cannot select the repo or branch. `s3-files`/`azure-files` re-evaluate per item and have no such limit.
  - `{{request.body.field}}` — a field of the triggering HTTP request. `request` is always the **whole** request `{ method, url, headers, query, params, body }` — the same object a script reads as `$context.request` — so body fields are `{{request.body.field}}`, query params `{{request.query.x}}`, headers `{{request.headers.x}}`, path params `{{request.params.x}}`. Uniform across `request`, `dcupl-api` and the four file nodes (dcupl-workflow-runner#107). ⚠️ The `{{request.field}}` shorthand for a body field raises `Unresolved template placeholder {{request.field}} (did you mean {{request.body.field}}?)`. A missing field never resolves to an empty string and never reaches the remote. Treat trigger-body fields as required and validate them in an early script node.
  - `{{$state.key}}` — a value an upstream script stored with `$state.set` (nested paths work: `{{$state.summary.rows_total}}`; bare `{{$state}}` stringifies the whole bag; dcupl-workflow-runner#117). See "`$state`" below.

A node's output json becomes the next node's `{{$json}}`. To pass a value downstream, `return` it from a script under a known key, then reference `{{$json.thatKey}}`.

#### Each node sees only its immediate predecessor — fan in, name ports, or use `$state`

Output does **not** accumulate down the chain. A node reads only what its incoming edge(s) deliver — there is no way to reach back to an earlier node (no `$node`, no `$('name')`, no merged history). Two consequences to plan around:

- **Some step nodes replace the json wholesale.** A `dcupl-files` node emits `{ files: [...], ok }` (one entry per file op; `ok` is false as soon as any op failed — a multi-file write is **not atomic**: earlier files stay committed, later ones are still attempted, nothing is rolled back; the node state's `details.files[]` ledger and any timeout/error message spell out which file was committed / interrupted / not attempted — dcupl-workflow-runner#84) and drops every upstream key — so a `report` your cleaning script built two nodes back is *gone* by the time a later node runs. (A script returning `{csv, report}` followed by a `dcupl-files` write yields just `{files, ok}` downstream.)
- **You have three ways to carry a value past such a node.** Pick by the size of the value:
  1. **`$state`** for small values — a row count, a mode flag, a short summary, the trigger's parameters. Set it in the script that knows it, read it in the response. No extra edge. See "`$state` — the small-value side channel" below.
  2. **Fan in on named input ports** for real payloads. Wire an edge from *each* source node into the same target node, give each edge its own `target.port` (declared in the target's `inputs[]`), and read each by name with `$json.fromPort("report")`. Deterministic regardless of edge order. See "Custom ports — name what flows" below.
  3. **Positional fan-in** (`$json.at(0)`, `$json.at(1)`, … in **`edges[]` declaration order**, also `.first()` / `.last()`) is what you get when every edge targets `main`. It works, but it breaks silently when someone reorders edges — prefer named ports for anything you'll maintain.

```js
// Response node fed by the dcupl-files write node (input port "write-result")
// and by the cleaning script (input port "report").
const writeResult = $json.fromPort("write-result")[0]; // { files, ok }
const report = $json.fromPort("report")[0];            // { report, ... }

// The returned object IS the response body (see "response-script" below).
return { ok: writeResult.ok, written: writeResult.files, report: report.report };
```

### Custom ports — name what flows

Every node carries `inputs[]` and `outputs[]` (both required — there are no defaults), each entry `{ "type": "<port-name>", "displayName"?: "…", "required"?: true }` (`required` is inputs-only). `type` is the port id an edge refers to; `displayName` is the label the console shows on the handle. Edges name both ends independently — `source.port` on the producer, `target.port` on the consumer — so a script can emit on `summary` and the next node can receive it on `main`, or vice versa. The usual step declaration is inputs `[{ "type": "main" }]`, outputs `main` + `error` (+ the catalog ports below).

Rules the runner and validator enforce (verified in `@dcupl/common-internal`'s `validateEdgePort` and the runner's node executor):

- **`script` nodes may declare any output port; `script` and `response-script` nodes may declare any input port.** Every other node type is locked to its catalog (`request`: `main` / `error` / `client-error` / `server-error` / `timeout`; `dcupl-files`: `main` / `error` / `not-found` / `permission-denied` / `already-exists`; most others `main` / `error`). `dcupl workflow validate` reports an edge on a non-catalog port of a locked node as `port-mismatch`.
- **Declare the port on the node.** The runner routes purely by the edge's port names, but the console can only draw an edge onto a handle that exists in `inputs[]` / `outputs[]`. Always add the entry, with a `displayName`.
- **Every custom output port must be wired.** A non-`main` port that produces items but has no consuming edge is replaced by one generated error item on the node's `error` port — and if `error` has no edge either, the run fails. (Items on an unwired `main` just end the branch.) If a branch is sometimes empty, emit an empty array (empty ports are skipped) or don't emit the port at all.
- **Keep `main` as the primary path**, and don't reuse the runner's error vocabulary for happy-path branches: `error`, `timeout`, `client-error`, `server-error`, `not-found`, `permission-denied`, `already-exists`.
- **`required: true` on an input** makes the node *skip* (not fail) when its merged input is empty — this is how an upstream failure routed to its `error` port halts the happy path. Mark data inputs required; leave optional side inputs unmarked.

**Producer side** (script): return `$ports({...})` or `_output.route({...})` — they add the `__ports__` marker the runner routes on. A bare object `{ main: [...] }` is *data*, not routing, and so is what `_output.create()…build()`, `_output.main()`, `_output.error()` and `_output.success()` return (plain objects without the marker): one item on `main`.

```js
// Split the incoming rows into the ones to persist and a one-item summary
// for the response node.
// Expects: $json.first().rows — array of row objects
// Emits:   port "rows"    → rows to persist
//          port "summary" → { total, skipped }
const rows = $json.first().rows;
const validRows = rows.filter((row) => row.price !== "");

return $ports({
  rows: validRows,
  summary: [{ total: rows.length, skipped: rows.length - validRows.length }],
});
```

**Consumer side** (script / response-script): `$json.fromPort("summary")` / `$items.fromPort("summary")` read one named input; `$input.ports()` lists the ports that delivered items, `$input.hasPort(name)` / `$input.countByPort(name)` are the guards.

Node and edge declarations for the example (the `write` node is a plain `dcupl-files` on `main`):

```json
{ "id": "split", "type": "script", "nodeClass": "step",
  "inputs":  [ { "type": "main", "required": true } ],
  "outputs": [ { "type": "rows",    "displayName": "Rows to write" },
               { "type": "summary", "displayName": "Summary" },
               { "type": "error",   "displayName": "Error" } ], "config": { "script": "…" } },
{ "id": "respond", "type": "response-script", "nodeClass": "response",
  "inputs":  [ { "type": "write-result", "displayName": "Write result", "required": true },
               { "type": "summary",      "displayName": "Summary" } ], "config": { "script": "…" } }
```
```json
{ "id": "e-split-write",   "source": { "nodeId": "split", "port": "rows" },    "target": { "nodeId": "write",   "port": "main" } },
{ "id": "e-split-respond", "source": { "nodeId": "split", "port": "summary" }, "target": { "nodeId": "respond", "port": "summary" } },
{ "id": "e-write-respond", "source": { "nodeId": "write", "port": "main" },    "target": { "nodeId": "respond", "port": "write-result" } }
```

### `$state` — the small-value side channel

`$state` is a per-run key/value bag shared by every `script` and `response-script` node of one execution: `get(key, default)`, `set`, `has`, `delete`, `clear`, `keys`, `values`, `entries`. Use it to hand small facts to a node that is *not* the next in line — typically the response, or a summary/debug step — without drawing an edge for them.

How it actually behaves (verified in the runner's isolate executor):

- **Per execution, not persistent.** The bag is created fresh for every run and discarded afterwards. It is not a cache across runs.
- **Copied in, copied out.** Before a script runs, the bag is copied into the sandbox as a plain object; after it finishes, the whole object is copied back and *replaces* the bag. Values must be JSON-serializable, and every script node pays the copy cost — so keep it small: scalars, ids, counts, mode flags, short summaries, the trigger's parameters. **Never** row arrays, CSV strings, or file contents — those belong on edges.
- **Scripts write it; templates can read it.** `script` / `response-script` nodes get the `$state` object; `request`, `dcupl-files`, `s3-files`, `azure-files`, `git-files` and `dcupl-api` configs read it through `{{$state.key}}` (dcupl-workflow-runner#117). `dcupl-instance` scripts don't get it at all.
- **Readers must be downstream of writers.** Nodes run in topological order; a sibling in the same layer is not guaranteed to see your write.
- **Keys are flat `snake_case`** strings, like variables: `rows_total`, `rows_skipped`, `mode`, `debug_notes`.
- **Traces snapshot it** before and after every node (`dcupl workflow trace`), which makes it a cheap debugging channel; a single-node test can seed it with `--state state.json`.

```js
// transform node — record what happened for the response; the data stays on the edge
$state.set("rows_total", allRows.length);
$state.set("rows_skipped", allRows.length - cleanedRows.length);
return { csv: _csv.fromJSON(cleanedRows, { headers: outputHeaders }) };
```
```js
// response-script — fed only by the dcupl-files write; the counts come from $state
const writeResult = $json.first();

return {
  ok: writeResult.ok,
  written: writeResult.files.map((file) => file.path),
  rows: { total: $state.get("rows_total", 0), skipped: $state.get("rows_skipped", 0) },
};
```

### The `script` node sandbox

Script runs in an isolated VM — not plain Node. The available globals are a curated set:

- **I/O:** `$json()` / `$json.first()` / `.last()` / `.at(i)` / `.fromPort(name)` and the same on `$items` (whole items); `$input`, `$context`, `$state` as listed under "How data flows" and "`$state`". The code is the body of an async function: top-level `await` and `return` work.
- **What a script returns:** an array → one item per entry on `main`; an object → one item on `main` (the object is its json); a primitive `42` → one item `{ "value": 42 }`; `undefined` / `null` → the input items unchanged on `main`; `$ports({...})` / `_output.route({...})` → each key a port (an array → one item per entry, a single value → one item) — see "Custom ports"; `throw new Error(...)` → the `error` port.
- **Helpers are namespaced** (this is the part that surprises people — they are NOT bare functions):
  - `_csv` — `toJSON(csvString)`, `fromJSON(rows, { headers, delimiter })`, `headers(csv)`, `validate(...)`, plus the internal `parseCsvLine(line, delimiter)` / `escapeCsvField(field, quote)` (both arguments required — one gives wrong results). `toJSON` parses (handles quoting/escaping); `fromJSON` serializes (escapes fields; pass an explicit `headers` array to fix column order or drop columns).
  - `_json` — `distinct`, `groupBy`, `flatten`, `unflatten`, `merge`, `pick`, `omit`, `toCSV`, `parse`, `stringify`. ⚠️ `toCSV` throws in a script node — use `_csv.fromJSON`.
  - `_array` — `chunk`, `unique`, `flatten`, `groupBy`, `sortBy`, `pluck`, `sum`, `avg`, `min`, `max`, `intersect`, `difference`, `sample`, `shuffle`
  - `_string` — `slugify`, `capitalize`, `camelCase`, `snakeCase`, `kebabCase`, `truncate`, `template`, `stripHtml`, `escapeHtml`, `unescapeHtml`, `toBase64`, `fromBase64`, `pad`, `reverse`, `count`, `startsWith`, `endsWith`. ⚠️ `toBase64` / `fromBase64` throw `Buffer is not defined` in a script node.
  - `_object` — `get`, `set`, `has`, `merge`, `clone`, `pick`, `omit`, `mapKeys`, `mapValues`, `invert`, `keys`, `values`, `isEmpty`
  - `_datetime` — `now`, `toISO`, `format`, `parse`, `add`, `subtract`, `diff`, `isBefore`, `isAfter`, `isSame`, `startOf`, `endOf`
  - `_output` — `route(portMap)` (routes, like `$ports`), `create()` (builder with `send`/`sendAll`/`build`), `partition(items, predicate)` → `[matched, rest]`, `split(items, predicates)` → one group per predicate + the rest, `main(items)`, `error(items)`, `success(items)`, `isValid(result)`. Only `route` routes — `build()`/`main()`/`error()`/`success()` return plain objects, which are data.
  - `_xml` — `parse`, `toJSON`, `stringify`, `fromJSON`, `validate`
  - `_nodes` — `dcuplFiles` / `gitFiles` / `s3Files` / `azureFiles` / `request`, each `.prepare(ops, shared?)`: merges `shared` into every op object and returns them as plain data (a file node still runs its own `config.files`).
  - `_http` and `_crypto` exist but every call throws — fetch with a `request` node, keep secrets in workflow variables. (The ⚠️ helper throws are dcupl-workflow-runner#214, open.)
- **Plus:** the standard JS built-ins (`JSON`, `Math`, `Date`, `Promise`, …) and nothing from Node or the browser: no `fetch`, `require`, `process`, `Buffer`, timers, filesystem — use `request` and file nodes for I/O. **`console.log` / `.info` / `.warn` / `.error` / `.debug` always exist but are captured only on a traced run** (see "Reading a trace"); otherwise they do nothing, so a leftover `console.log` is harmless.

> ⚠️ **There is no bare `csvToJson` / `jsonToCsv`** — calling them throws `ReferenceError: csvToJson is not defined`. Use `_csv.toJSON` / `_csv.fromJSON`. (Bare names exist in an older, non-v3 execution path; the live v3 script executor injects only the `_`-namespaced helpers. Trust the namespaced ones.)

When in doubt about a helper, plain JS in the script always works (the data is yours to parse) — but `_csv`/`_json` are more robust (correct escaping) and worth preferring.

#### Write the script to be read

Script-node code lives inside a JSON string and runs out of sight on a runner, so it rots fast if it's a dense one-liner. Write it the way you'd write code you'll have to debug from a trace at 2am:

- **Open with a header comment** stating what the script does, what it **expects** on its input port (the shape of `$json.first()` / `$items()`), and what it **returns** (the keys downstream nodes will read). This is the one comment that pays for itself every time someone opens the node.
- **Extract named helper functions** for distinct steps (parse, validate, transform, serialize) instead of one long block — they read as a table of contents for the logic.
- **Comment the non-obvious** — why a field is coerced, which port a `_output.route` branch feeds, any assumption about the upstream shape.
- **Name things for the reader.** `cleanedRows`, `outputHeaders`, `writeResult` — not `r`, `a`, `tmp`. Single-letter names only as trivial loop indices.
- **Format it like a source file.** 2-space indentation, one statement per line, blank lines between steps. The script lives in a JSON string, so line breaks are `\n` — that is fine, the console editor renders them. Never collapse a script into one line to "save space".
- **English** identifiers and comments, unless the user asks for another language.

```js
// Clean articles: parse the incoming CSV, drop rows with no price,
// round prices to 2 decimals, and emit the cleaned CSV.
// Expects: $json.first().files[0].data — raw CSV string from the dcupl-files read.
// Returns: { csv } — cleaned CSV string for the next dcupl-files write.
// State:   rows_total / rows_skipped — read by the response node.
const rawCsv = $json.first().files[0].data;
const outputHeaders = ["id", "name", "price"];

function parseCsv(csvString) {
  return _csv.toJSON(csvString);
}

function cleanRows(rows) {
  return rows
    .filter((row) => row.price !== "") // skip price-less rows
    .map((row) => ({ ...row, price: Number(row.price).toFixed(2) }));
}

const allRows = parseCsv(rawCsv);
const cleanedRows = cleanRows(allRows);

$state.set("rows_total", allRows.length);
$state.set("rows_skipped", allRows.length - cleanedRows.length);

return { csv: _csv.fromJSON(cleanedRows, { headers: outputHeaders }) };
```

### The `request` node — output shape and `autoParse`

Not in any schema: a `request` node emits one item whose json is

```json
{ "body": "<parsed-or-raw>", "headers": {}, "statusCode": 200, "statusText": "OK", "contentType": "...", "ok": true, "_meta": {} }
```

so the payload is at `$json.first().body` in the next node (`_meta` is a deprecated copy). With `autoParse` (default `true`) the node parses the response by content type **natively, outside any script budget**: JSON → objects, CSV → an array of header-keyed row objects, XML → parsed; `responseType` (`json` | `text` | `blob`) overrides the detection. For large CSVs this is the only practical path past the 500ms script limit — see "Runtime limits" above.

### `response-script` — the HTTP answer

Same globals as a script node, plus four shortcuts: `data` (= `$json()`), `executionId`, `variables`, `request`. **The returned object is the response body**, nothing else:

- `status` / `body` keys mean nothing to the runner — `return { status: 404, body: {...} }` answers HTTP 200 with exactly that object. Return the body itself.
- An array is spread into `{ "0": …, "1": … }` — wrap it: `return { products: data };`.
- `return { data, headers }` sends `data` as the body and adds `headers` over the node's `config.headers`.
- The HTTP status is 200 unless the run failed: 504 (timeout), 507 (memory), 500 (anything else), body `{ "error": { message, detail, errorType, nodeId } }` — also for a workflow timeout the run answers gracefully (504, `errorType: "TimeoutError"`). Only a run the runner **kills** (out of memory → 507, or a timeout not answered within the 3 s grace → 504) answers in the no-response-node shape (see "Triggering the runner directly").

### `dcupl-files` — read/write cloud files

Config (per `dcupl schemas get DcuplFilesStepConfig`) is `{ auth: { apiKey }, version, files: [ <entry> ] }`, each entry a discriminated union on `action`: `read | write | delete | move | copy`.

- **Paths are cloud paths** with the workspace `baseFolder` (e.g. `dcupl/`) stripped: local `dcupl/data/x.csv` is `data/x.csv`. Confirm with `dcupl files list`.
- **`version`** is the cloud version, normally `"draft"`.
- **`auth.apiKey` — prefer the seeded project variable.** Write `"{{variables.dcupl_api_key}}"`. Every project created from mid-2026 on is seeded with a `dcupl_api_key` project variable pointing at an auto-provisioned scoped "Workflow Execution Key" (read `dcupl.lc.json` + `data/**` + `models/**`, write `data/**` + `models/**`), so this works with no setup and no question to the user. `version` takes the companion `"{{variables.dcupl_version}}"` (seeded to `draft`). The runner resolves both at execution time.

  The literal alternative is the api-key **document id** (`<api-key-uid>`, 20 alphanumeric chars, shown in the console's API keys page — **not** a UUID). console-api swaps it for the key value at deploy, so it is an identifier, not the secret, and safe to commit. Never paste a key *value* (a v4 UUID, e.g. your CLI `dcupl.secrets.json` apiKey): it also works, because console-api passes unknown strings through unchanged, but then the live credential sits in the committed file. Use the id when the user names a specific key; otherwise the variable reference is better, because it is edited in one place instead of per node.

  **Do not leave `auth.apiKey` empty.** The console now blocks deploy on any `{{variables.x}}` reference that is missing *or* resolves to an empty string, so an empty field produces an undeployable workflow rather than one the user can fix later on the node. If you cannot determine a value, write `{{variables.dcupl_api_key}}` and say the variable may need a value in the console's Global Workflow Variables panel. (A run that 403s on a files node almost always means a wrong or absent key.)

  Known variable slots, all flat `snake_case` — the runner reads `variables.x` as a flat dictionary key, so a dotted name is looked up literally rather than descending: `dcupl_version`, `dcupl_api_key`, `azure_connection_string`, `aws_access_key_id`, `aws_secret_access_key`, `aws_region`, `git_token`, `git_user`. Only the two `dcupl_*` slots are seeded; the rest exist as catalog entries the user defines on demand.

**Read output shape** (not in any schema): a read emits one item whose json is
```json
{ "files": [ { "action": "read", "path": "...", "ok": true, "status": 200, "data": "<file content>" } ], "ok": true }
```
So the content is at `$json.first().files[0].data` in the next script. A CSV file comes back as the raw CSV string → `_csv.toJSON(data)`. Be defensive (handle string vs already-parsed).

Each `files[]` entry also carries `errorPort`, `error` (the server's message on a failed op) and `transport` (`write` or `upload-session` for writes). **A failed op does not go to `main`:** a 404 routes the item to the `not-found` port, 401/403 to `permission-denied`, 409 to `already-exists` (item json `{ files, ok: false }`, or `{ error: { message, name, status }, files: [], ok: false }` when the failure was thrown); any other failure throws to the generic `error` port. Wire those ports if you want to handle them — otherwise the run fails there.

**Write**: a `write` entry's `content` is a string, usually templated from the prior script: `"content": "{{$json.csv}}"`. Most reliable pattern: build the exact output string in the script (`_csv.fromJSON(...)` or `JSON.stringify(...)`) and write that string — don't rely on the node to serialize an object for you. Each `write` also takes an optional `type` hint (`auto` | `json` | `csv` | `text`). Write emits the same `{ files: [...], ok }` shape, so a downstream `response-script` can report `$json.first().files`.

**Multiple files per node.** `files[]` is an array, so a single `dcupl-files` node can perform several ops at once — e.g. emit both a CSV and a JSON variant from one script's output. Have the script `return` one key per file and template each into its own entry:
```json
"files": [
  { "action": "write", "path": "data/articles.cleaned.csv",  "type": "csv",  "content": "{{$json.csv}}" },
  { "action": "write", "path": "data/articles.cleaned.json", "type": "json", "content": "{{$json.json}}" }
]
```
The node's output `files[]` then has one `{ action, path, ok, status }` entry per write. (The same applies to batching reads, deletes, moves, and copies in one node.)

### `dcupl-api` — mail, run digests, run lists

The node (dcupl/dcupl#254) calls
the console API with the **runner's own credentials**, so its config carries no
`auth` block at all. Config is a union discriminated on `operation`:

| `operation` | Fields | Emits |
|---|---|---|
| `email` | `to` (comma-separated addresses or a JSON array string), `subject`, and at least one of `text` / `html` — all templated | the send result |
| `digest` | `period` (`daily` \| `weekly`), `timezone` (IANA, e.g. `Europe/Vienna`) | the project's run digest for the closed period: `{ projectId, period, totals, workflows, topErrors, generatedAt }` |
| `executions` | optional `status[]` (`completed` \| `failed` \| `cancelled`), `sinceHours` (default 24, max 720), `limit` (default 100, max 500) | the project's recent workflow runs |

Output ports are `main`, `error`, and `permission-denied` (401/403 — the runner
key cannot act for this project). Wire `permission-denied` if you want to handle
it, same as on `dcupl-files`.

**Digests are plain workflows, not a rule setting.** A daily/weekly summary is a
`trigger-cron` → `dcupl-api`(digest) → `script`(format) → `dcupl-api`(email)
pipeline; reporting rules only fire on run events (`run-failed`,
`run-completed`, `workflow-recovered`). The console ships "Daily digest to mail"
and "Daily digest to Slack" templates — start from one of those.

**Schema:** `dcupl schemas get DcuplApiStepConfig --example` from CLI 2.3.2 on.
On an older CLI it fails ("unknown schema"): author from the table above or copy a
deployed workflow.

### The newer nodes — `run-workflow`, `rest-api`, `validate`, `diff`, `sharepoint-files`

These nodes replace work that used to need a script or a hand-built `request` node.
`dcupl schemas get <Config> --example` lists every field (CLI ≥ 2.3.2; `run-workflow`
since 2.3.1). On an older CLI, author from the tables below. Each node's ports
come first, because most authoring mistakes are unwired ports.

Credentials work the same on `validate`, `diff` and `rest-api`: `auth.apiKey` takes
`{{variables.dcupl_api_key}}` (or an api-key document id), like `dcupl-files`
(see "`auth.apiKey` — prefer the seeded project variable" above).

#### `run-workflow` — call another workflow

Calls a workflow of the **same project on the same runner** through one of its
`trigger-request` nodes, once per input item. The call runs inside the runner, with
no HTTP, no trigger auth and no SSRF guard.

| Field | Meaning |
|---|---|
| `workflow.key` | Deployed key of the called workflow: `<projectId>-<template key>`. |
| `trigger.nodeId` | The id of the called workflow's `trigger-request` node. |
| `mode` | `wait` (default): the output is the called run's response. `async`: the output is the job id. |
| `method` | Default `POST` when the trigger accepts it. |
| `body`, `query` | JSON object strings, templated per item. |
| `concurrency` | Calls at once, 1–20 (default 4). |
| `continueOnFailure` | Default `false`: after the first failed call, the remaining items go to `error` without being called. |

Ports: `main` carries `{ workflowKey, executionId, status: "completed", statusCode, data }`.
`data` is what an HTTP caller would get back. `error` carries refused calls, failed
runs and loop-guard hits (508: a call back into the chain, or more than 5 levels deep).

```json
{ "workflow": { "key": "<projectId>-validate-products" }, "trigger": { "nodeId": "trigger" },
  "mode": "wait", "method": "POST", "body": "{{$json}}", "concurrency": 2, "continueOnFailure": true }
```

- **Pass a whole item as `"body": "{{$json}}"`.** A per-field placeholder such as
  `{"products": {{$json.products}}}` turns an array or object into `[object Object]`,
  which is invalid JSON. Shape the item in a script before the node.
- Deploy the called workflow to the same runner first. The caller's remaining time
  budget caps the called run, and each call adds a few seconds of start-up.
  Keep `workflowTimeout` in mind when you chain calls.

#### `rest-api` — query a deployed REST API instance

Queries a REST API instance that is **already deployed on an app runner**: one HTTP
round trip per item. `dcupl-instance` would instead load the whole app on every run.

| Field | Meaning |
|---|---|
| `instance.key` | The instance key the app runner serves: `<projectId>-<template key>`. |
| `instance.baseUrl` | The app runner's URL. `instance.uid` / `runnerUid` are used only by the designer. |
| `auth.apiKey` | Optional. Leave out `auth` for an instance without an api key. |
| `operation` | `query`, `facets`, `facet`, `aggregate`, `pivot`, `suggest`, `metadata` or `endpoint`. |
| `payload` | The request body as a JSON object string, templated per item, e.g. `{{request.query.x}}` or `{{$json.x}}`. |
| `endpoint` | `{ path, method: "GET" \| "POST" }`, for `operation: "endpoint"` (a scripted endpoint). A GET sends the payload's fields as query parameters. |

Ports: `main` carries `{ operation, statusCode, data }`, where `data` is the instance's answer.
The failure ports are `permission-denied` (401/403), `not-found` (404),
`timeout` and `error`. **A wrong `instance.key` lands on `permission-denied`
(403), not on `not-found`.**

```json
{ "instance": { "key": "<projectId>-articles", "baseUrl": "https://<app-runner-url>" },
  "operation": "query",
  "payload": "{ \"modelKey\": \"Article\", \"queries\": [{ \"attribute\": \"category\", \"operator\": \"eq\", \"value\": \"{{request.query.category}}\" }], \"count\": 20 }" }
```

#### `validate` — check items against a project model

Reads the project's model files (`*.dcupl.json`) from a files version and checks every
item against one model. It checks the key, unknown attributes, types, required and
null values, and validators. It does not check references.

| Field | Meaning |
|---|---|
| `auth.apiKey` | Key that can read the project files. |
| `version` | Files version the models are read from. **Default `draft`.** |
| `model` | The model's `key` (inside the definition, not the file name). |
| `maxInvalidPercent` | 0–100, optional. When more than this share is invalid, **every** item goes to `error`. |

Ports: `main` carries the valid items unchanged. `invalid` carries each invalid item
plus `errors: [{ attribute, type, message }]`. `error` is used when the model can't be
loaded or the threshold is passed. **`invalid` is not a data port:** if no edge
leaves it, its items go to `error` and fail the run. Wire it.

```json
{ "auth": { "apiKey": "{{variables.dcupl_api_key}}" }, "version": "{{variables.dcupl_version}}",
  "model": "Product", "maxInvalidPercent": 25 }
```

#### `diff` — compare items with a stored file

Reads **one file** (JSON array of objects, or CSV) from a files version once per run,
and sorts the incoming items against it by key.

| Field | Meaning |
|---|---|
| `auth.apiKey` | Key that can read the file. |
| `version` | Files version. **Default `production`** (note: `validate` defaults to `draft`). |
| `path` | The file, e.g. `data/products.json`. |
| `format` | `auto` (CSV for `.csv`, JSON otherwise), `json` or `csv`. |
| `key` | One or more key attributes (an array). Several make a composite key. |
| `compare` / `ignore` | Attributes to compare (default: all) / never compare, e.g. `["updatedAt"]`. |
| `ifMissing` | `error` (default) or `empty`: a missing file counts as empty, so every item is `added`. |
| `changesField` | Attribute a changed item carries its changes in (default `changes`). |

Ports: `main` always carries one summary item: `{ added, changed, removed, unchanged,
errors, inputItems, fileItems, identical, path, version }`. `added`, `changed`
(the item plus `changes: [{ attribute, before, after }]`), `removed` (the file's item)
and `unchanged` are **data ports**, so they may stay unconnected. `error` carries items
with a missing or duplicate key.

```json
{ "auth": { "apiKey": "{{variables.dcupl_api_key}}" }, "version": "{{variables.dcupl_version}}",
  "path": "data/products.json", "key": ["key"], "ignore": ["updatedAt"] }
```

- `path`, `version` and `auth.apiKey` are resolved **once per run, without an item**.
  `{{variables.x}}`, `{{request.x}}` and `{{$state.x}}` work there. `{{$json.x}}` fails the node.
- Values compare strictly (`1` ≠ `"1"`). CSV values are text, so numeric input
  against a CSV file reports numeric attributes as changed.
- Typical pipeline: `validate` (`main`) → `diff` → check `identical` on the summary →
  publish only when something changed.

#### `sharepoint-files` — files in a SharePoint library

Uses the same `files[]` contract as `dcupl-files` (actions `read`, `write`, `delete`,
`move`, `copy`; result `{ files: [...], ok }`), against a SharePoint document library
over Microsoft Graph.

| Field | Meaning |
|---|---|
| `auth.tenantId`, `auth.clientId`, `auth.clientSecret` | The customer's Entra app (client credentials, ideally granted `Sites.Selected` on the one site). Use project variables, e.g. `{{variables.sharepoint_client_secret}}`. Don't rename these fields: console-api encrypts and redacts them by name. |
| `siteUrl` | e.g. `https://contoso.sharepoint.com/sites/data`. Not needed when every entry is a `read` by `shareUrl`. |
| `library` | Document library name. Default: the site's default library. |
| `files[]` | `read`: `path` or `shareUrl`, plus `format` (`auto`, `json`, `csv`, `text`, `xlsx`), `csv`, `xlsx` (`sheets`, `range`, `headerRow`, `values`, `dates`), `maxRows`, `batchSize`. `write`: `path`, `content`. `delete`: `path`. `move` / `copy`: `from`, `to`. |

Ports: `main`, `not-found` (404), `permission-denied` (401/403, or the token
request was refused), `already-exists` (409, on move/copy) and `error`.

```json
{ "auth": { "tenantId": "{{variables.sharepoint_tenant_id}}", "clientId": "{{variables.sharepoint_client_id}}",
            "clientSecret": "{{variables.sharepoint_client_secret}}" },
  "siteUrl": "{{variables.sharepoint_site_url}}",
  "files": [ { "action": "read", "path": "imports/partners.xlsx", "format": "auto",
               "xlsx": { "sheets": "first", "headerRow": 1, "values": "typed", "dates": "iso" }, "maxRows": 5000 } ] }
```

- **Paths are relative to the library root**, including any top folder you see in
  the browser (e.g. `dcupl/Imports/x.xlsx`, not `Imports/x.xlsx`). A wrong path answers
  `itemNotFound` on `not-found`.
- An Excel read's `data` is `{ sheets: { <name>: { headers, rows, rowCount } }, sheetNames }`,
  not a flat row array: read `files[0].data.sheets[files[0].data.sheetNames[0]].rows`.

### Worked skeleton — read a CSV, transform, write a variant

```
trigger-request → dcupl-files(read) → script(transform) → dcupl-files(write) → response-script
```
- **read:** `{ "action": "read", "path": "data/articles.csv" }`
- **script:** the "Write the script to be read" example above — parse `$json.first().files[0].data`, transform, `return { csv }` (and stash counts in `$state` for the response). Never ship it as a one-liner.
- **write:** `{ "action": "write", "path": "data/articles.cleaned.csv", "content": "{{$json.csv}}" }`
- **response:** `return { ok: $json.first().ok, written: $json.first().files };` (the object is the body)

### Canvas annotations — `ui.notes[]`

A `TemplateV3` can carry sticky notes in `ui.notes[]` (sibling of `ui.positions`, the node-position map). These are **editor-only annotations** — no runtime effect — but they're how a workflow documents itself on the canvas.

**Every workflow you create should carry a description note.** Give it the overview from your authoring plan (the node-by-node summary). Conventions:

- **Content is markdown** — use headings, bold, and lists so it reads well in the console canvas. Line breaks are `\\n` inside the JSON string.
- **Place it near the first node** (the trigger), so it's the first thing seen when the canvas opens — e.g. just above or beside the trigger's position.
- **Default size ≈ 600 × 350**, growing it only if the description genuinely needs more room.

```json
"ui": {
  "positions": { "trigger": { "x": 100, "y": 100 } },
  "notes": [
    {
      "id": "note-overview",
      "position": { "x": 100, "y": 260 },
      "size": { "width": 600, "height": 350 },
      "content": "## Clean articles CSV\\n\\nReads `data/articles.csv`, normalizes prices, writes `data/articles.cleaned.csv`.\\n\\n**Nodes:** trigger → read → clean (script) → write → respond.",
      "color": "yellow"
    }
  ]
}
```

`color` is one of `yellow | blue | green | pink | gray | purple`. Notes survive `deploy` (the runner echoes them back), so **preserve `ui.notes` when round-tripping a template** you read with `dcupl files read`. Confirm the exact shape any time with `dcupl schemas get TemplateV3`.

---

## Build → validate → test → deploy loop

> **The reliable loop in practice: edit → `dcupl workflow test` (deploy + run in one step) → read what it prints → edit again.** To vary the request body without redeploying, re-trigger the deployment with `dcupl workflow run <key> --runner <uid> --body '<json>'`. Both print the run's execution id, the per-node trace and the workflow's response body (`--json`: the trace plus a `response` field), so you don't need `curl` to see what a run answered (see "Reading a trace"). Two gotchas: (1) `deploy` and `test` wait for the runner's hot-swap by default (`--wait`, up to `--swap-timeout` 30000 ms) and `test` only triggers once the swap is confirmed — but with `--no-wait` a trigger fired right after `deploy` can still hit the *previous* deployment, so if a fix seems ignored, drop `--no-wait` or re-trigger before concluding the code is wrong; (2) `deploy`/`test` send your local file, but they do NOT sync it to the console — run `dcupl files push` separately to keep the cloud copy current. **No runner to test on, or no account?** Run the same loop on this machine: `dcupl workflow dev <file> --once` → `dcupl workflow run <key> --local` (see "Run locally" below).

### 1. Author the workflow file

Start from the canonical `TemplateV3` example:

```bash
dcupl schemas get TemplateV3 --example
```

Write the result to `dcupl/workflows/<key>.workflow-v3.json` — that is `<baseFolder>/workflows/`, inside the folder `dcupl files push` syncs, so the cloud copy lands at `workflows/<key>.workflow-v3.json`, where the console keeps v3 templates (`dcupl generate workflow` writes there, dcupl/dcupl-cli#288). Convention: one file per workflow, filename matches the template `key`. Before authoring each node's `config`, read the relevant node config schema (catalog above) and the "Authoring node logic" section for runtime behavior. Better yet, start from a working workflow in the project (`dcupl files read --path workflows/<existing>.workflow-v3.json`) and adapt it.

**`deploy`/`test` read this local file directly** — no push is required for your code to ship — but they don't sync it to the console, so run `dcupl files push` to keep the cloud copy current. Both wait for the runner's hot-swap before returning unless you pass `--no-wait` (see Common mistakes).

### 2. Validate locally

```bash
dcupl workflow validate --file dcupl/workflows/my-workflow.workflow-v3.json
```

Local validation checks: valid `TemplateV3` shape, node configs match their declared types, unique node and edge ids, at least one trigger, triggers without inputs/incoming edges and responses without outputs/outgoing edges, edges naming existing nodes and declared ports (`port-mismatch`), `merge` rules (≥ 2 input ports, `merge-by-key` needs `key`), a `request` `url` that is a valid URL or contains `{{…}}`, plus a static lint of `script`/`response-script` code — warnings for bare `csvToJson`/`jsonToCsv`/`items`/`input`/`fetch`, the blocked `_http`/`_crypto`, and unknown `$`/`_` names (typos of sandbox globals). Lint hits never make the file invalid; the output reads `✓ valid (N warning(s))` followed by one `⚠ [node] …` line each. No network required, no credentials needed.

### 3. Validate remotely (optional but recommended before test/deploy)

```bash
# Discover available runners first:
dcupl workflow runners list

# Remote validation adds: cycle detection, expression checks, the project's node/edge limits (100 each by default).
# (It does NOT check runtime budgets — see "Runtime limits" above.)
dcupl workflow validate --file dcupl/workflows/my-workflow.workflow-v3.json --runner <runnerUid>
```

`--local-only` forces local-only even when a runner is given (useful in CI steps that can't reach the runner).

### 4. Find runner UIDs

```bash
dcupl workflow runners list
```

`list` is the default subcommand, so bare `dcupl workflow runners` lists too. `dcupl workflow runners get --id <uid>` shows a single runner.

Prints a table: `uid`, `runnerKey`, `type`, `url`, `health` (a live probe of the runner's `/health`: `ok`, `unknown`, or `unreachable (<reason>)`). Pick a **dev runner** UID for the `test` command and a **production runner** UID for `deploy`. These are different runners — `test` is intentionally destructive (it overwrites the runner's current deployment), so never point it at a production runner.

### 5. Test — deploy to dev runner and exercise

> **Deploy-to-test reality:** `dcupl workflow test` deploys the workflow to the given runner before running it. `test` has no local mode, no draft state, and no sandbox mode. The run itself goes through the Console API, which calls the runner for you. **A live runner is required.** To run a workflow without one, use the local runner instead (`workflow dev` + `run --local`, see "Run locally").

#### Full-run (exercise the trigger-request path):

```bash
dcupl workflow test --file dcupl/workflows/my-workflow.workflow-v3.json --runner <devRunnerUid>
```

This validates locally, deploys to the dev runner, then triggers the workflow via the trigger-request node's configured `path` and first `method` (with `--input`, the first method that carries a body: any but `GET`). The full run goes through the Console API and prints the execution id, the per-node trace and the workflow's response body (see "Reading a trace").

> ⚠️ **`test` triggers with an EMPTY request body unless you pass `--input <file>`** — for a full run, `--input` is a JSON file that becomes the request body (there is no `--query` flag). A workflow whose templates read `{{request.body.field}}` fails under a bare `test` (`Unresolved template placeholder`); pass `--input`, or re-trigger with `dcupl workflow run <key> --runner <uid> --body '<json>'` (see "Re-triggering without redeploying"). Before deploying, `test` and `deploy` probe the runner's `/health` and refuse with `RUNNER_UNREACHABLE` if it is down; after the deploy, swap failures name their cause and say whether a retry helps (`--json` errors carry `retryable` and `runnerStatus`): `WORKFLOW_RUNNER_UNREACHABLE` — the runner (or its proxy) did not answer, e.g. 502/503/504; it is down, not rejecting the workflow, and the stored deployment goes live once it is back (retryable); `WORKFLOW_SWAP_REJECTED` with `retryable: true` — the runner kept answering 404 until `--swap-timeout` because its config reload did not pick the workflow up; retrying the deploy triggers another reload, and if that fails too, check the runner's logs; `WORKFLOW_SWAP_REJECTED` with `retryable: false` — the runner refused console-api's status request (401/403, usually a runner key mismatch); a retry will not help, check the runner record; `WORKFLOW_SWAP_ERROR` — the runner instance reports `status: 'error'` (not retryable); `WORKFLOW_SWAP_TIMEOUT` — the version never converged within `--swap-timeout` (retryable). Check `dcupl workflow runners list` health and `dcupl workflow status --id <uid>` (which prints console-api's unreachable/rejected reason) before retrying.

#### Single-node test (exercise one node in isolation):

```bash
dcupl workflow test --file dcupl/workflows/my-workflow.workflow-v3.json \
  --runner <devRunnerUid> \
  --node <nodeId> \
  --input input.json        # payload for the node under test
  # --state state.json      # optional: workflow state for context
```

`--node` routes to the console-api test-node endpoint, running just that node against the provided input without executing the full workflow. These runs are **always traced** (outputs, `console` output, errors) — the most direct way to see what a script does.

#### Authenticate against an auth-protected trigger:

You pass nothing: the full run goes through the Console API, which adds the trigger's own api-key from the deployed template (dcupl/dcupl-cli#288). `--trigger-key` is hidden, still accepted and ignored with a stderr warning, so older scripts keep working.

### 6. Deploy to production

```bash
# Interactive (prompts for confirmation):
dcupl workflow deploy --file dcupl/workflows/my-workflow.workflow-v3.json --runner <prodRunnerUid>

# Non-interactive / CI (skip confirm):
dcupl workflow deploy --file dcupl/workflows/my-workflow.workflow-v3.json --runner <prodRunnerUid> --yes
```

`deploy` runs remote validation first, then prompts once before going live. Use `--yes` in CI pipelines.

### 7. Undeploy

```bash
# Get deployed workflow UIDs:
dcupl workflow list   # deployed workflows + their UIDs (NOT `runners` — that lists runners)

# Undeploy by deployed workflow UID:
dcupl workflow undeploy --id <workflowUid>
# or skip confirm:
dcupl workflow undeploy --id <workflowUid> --yes
```

---

## Run locally — `workflow dev` and `run --local`

A v3 workflow also runs on this machine, with no runner to deploy to. `dcupl workflow dev <file>` compiles the template through console-api (the same compile a deploy does), loads it into a **local workflow runner** on `127.0.0.1`, and loads it again on every save of the file. `dcupl workflow run <key> --local` runs it there and prints what `workflow run` prints: the execution id, the per-node trace and the response body (`--json`: the trace plus `response`; see "Reading a trace"). console-api is not called for the run. Use it to build and debug a workflow before deploying it, and when the user has no dcupl account (no account → an anonymous compile, below). Deploy with steps 3–6 above once it works.

**Needs** CLI 3.0.0 or newer (an older CLI answers `workflow dev` with "Did you mean …?" and `run --local` with "Missing required argument: runner"), which itself runs only on Node `^24.22.1 || >=26.12.1`; the runner runs on that Node, or in Docker (see "Node 24 or Docker").

```bash
# Start (or reuse) the local runner, compile, load, print the trigger URLs, exit:
dcupl workflow dev dcupl/workflows/my-workflow.workflow-v3.json --once

# Full run: the first request trigger (else the only cron trigger); the body as with `workflow run`
dcupl workflow run my-workflow --local --body '{"mode":"full"}'
dcupl workflow run my-workflow --local --input body.json
dcupl workflow run my-workflow --local --trigger <triggerNodeId>          # pick a trigger (request or cron)
dcupl workflow run my-workflow --local --node <nodeId> --body '{"main":[{"json":{}}]}'   # one node

dcupl workflow local status   # the runner (mode, version, URL) and each loaded workflow with its expiry
dcupl workflow local stop     # stop the runner; its workflows load again on the next start
```

- **`dev` without `--once` keeps watching** the file until Ctrl+C: right in the user's terminal, wrong in a tool call that waits for it to return. From a tool call, run `dev … --once` after each edit (or start the watching `dev` in the background). Either way **the runner keeps running after `dev` ends**, until `dcupl workflow local stop`.
- **What `dev` prints:** `✓ loaded <key> (v <v>) into the local runner, expires <date>`, then one line per trigger: `<METHOD> http://127.0.0.1:3099/v3/workflow/<key>/<path>   (or: dcupl workflow run <key> --local --trigger <nodeId>)` (the trigger's first method), or for a cron trigger `cron <nodeId> (<cronTime>)   run now: …`. `--json` returns `{ key, v, expiresAt, runnerVersion, anonymous, reporting, triggers }`. A file that doesn't parse or a compile that fails (the validation errors are listed per node) is only a warning while `dev` watches: the last good version stays loaded. With `--once` it fails the command.
- **`--var name=value`** (repeatable) on `dev` overrides a workflow variable for this compile, as a deploy override does.
- **`dev --draft <key>`** loads the workflow the user edits on the Console canvas instead of a file: the saved draft `workflows/<key>.workflow-v3.json` from the files API, loaded again whenever the Console saves it (checked every 3 s; `--interval <d>`, at least `1s`; `--files-version <v>`, default `draft`). It needs a logged-in project with a CLI API key: with a scoped key it stops at the first check (`--once` still loads the draft once).
- **`run --local` never starts a runner.** `WORKFLOW_LOCAL_NOT_RUNNING` → run `dcupl workflow dev <file>` first. `WORKFLOW_NOT_FOUND` lists the keys the runner holds.
- **The key:** `dev` loads `<projectId>-<key>` logged in and `anonymous-<key>` anonymously. `run --local` takes that full key, or the bare template key while only one loaded workflow has it (both loads of the same template → pass the full key).

### Logged in or anonymous

`dev` compiles **logged in** when the CLI resolves a `projectId` and an `apiKey` (`dcupl config set`, `DCUPL_PROJECT_ID` / `DCUPL_API_KEY`, or a `.env` file), and **anonymously** otherwise, printing `anonymous compile: no project variables, runs not reported`.

| | Logged in | Anonymous (no account) |
|---|---|---|
| Loaded as | `<projectId>-<key>` | `anonymous-<key>` |
| Variables | `--var` > project variables (Global Workflow Variables) > the template's own | `--var` > the template's own |
| Runtime limits | the project's | the defaults |
| Runs | reported to console-api: `dcupl workflow local history [<key>]` lists them | not reported: `local history` lists the runner's own history, which is gone after a stop |

Anonymous compiles are rate-limited per IP address. A workflow that reads `{{variables.x}}` from the project needs a logged-in compile, or `--var x=…`. Nodes that read a dcupl project (`dcupl-files`, `dcupl-api`, and a `dcupl-instance` without `loaderFetchOptions.baseUrl`) still compile anonymously, with a `NODE_NEEDS_PROJECT` warning. Compiling logged in fixes that for `dcupl-files` and `dcupl-instance`, but not for `dcupl-api`, which never runs locally (see below), even though the warning text says it would.

### Node 24 or Docker

By default the runner is an npm install that runs on the CLI's own Node, which is `^24.22.1 || >=26.12.1` (on an older Node no `dcupl` command starts at all: upgrade Node). On a platform without a prebuilt script sandbox (an Intel Mac, Windows on Arm, a Node under Rosetta) npm mode tries to compile isolated-vm from source when it installs the runner, which usually fails: use Docker there. `--node <path>` runs the runner on another Node binary, which must be in the same range (else `WORKFLOW_LOCAL_NODE_TOO_OLD`):

```bash
dcupl workflow local start --docker               # the runner image in Docker (any platform)
dcupl workflow local start --node /path/to/node   # npm mode on another Node binary (^24.22.1 || >=26.12.1)
```

`dev` reuses whichever runner runs and starts the npm one when none does, so **start Docker mode first**, then run `dev`. A restart (another `--port`, `--version` or `--console-origin`) keeps the running mode; `--docker` / `--no-docker` switch it. The runner listens on `127.0.0.1:3099` (`local start --port <port>` for another port). Its version follows the hosted runners. If they differ, `dev` warns `RUNNER_VERSION_MISMATCH` with the `dcupl workflow local start --version <v>` that matches them (logged in, `--match-runner <runnerUid>` takes the version of one of the project's runners).

### What differs from a hosted runner

- **`localhost` works locally and is blocked hosted.** A node that calls `localhost`, `127.0.0.1`, `[::1]` or `host.docker.internal`, or an address in the local network, runs locally, but hosted runners block those calls (cloud metadata endpoints stay blocked locally too). For the loopback names, `dev` and `deploy` both warn: "These nodes call this machine; that works locally and is blocked on hosted runners". **Under Docker, `localhost` is the container itself:** reach a service on this machine at `http://host.docker.internal:<port>`.
- **Secured triggers run without their key.** `run --local` authenticates with the local runner's own manager key, so a trigger with `auth` runs with no setup. To check the trigger's auth the way a deployed runner does, pass `--api-key <key>`: a wrong key answers 403, and that run keeps no data trace (no node data in the trace). Calling a trigger URL yourself (`curl`) needs the key in the `api-key` header: the local runner reads keys from headers only, never from the query string.
- **A compile expires after 7 days.** A running `dev` compiles again 24 h before that. After expiry `run --local` fails with "The local compile of … expired" and the workflow's crons stop. Run `dcupl workflow dev <file>` to renew it. `local status` shows each expiry.
- **Crons tick while the runner runs**, and that includes the time after `dev` has ended. Run a cron now with `run --local --trigger <cronNodeId>` (a cron run takes no body, so `--body` is ignored, without a warning). Since CLI 3.0.0 `--trigger` works on hosted runs too: `dcupl workflow run <key> --runner <uid> --trigger <cronNodeId>` runs a deployed cron trigger now, as the console's Run now button does, and `--trigger` picks a request trigger other than the first.
- **`dcupl-api` nodes never run locally, logged in or not.** The local runner has no console-api credentials of its own (no `DCUPL_SETUP_URL`; a logged-in compile's runs are reported with a token that comes with the compile, which this node can't use), so the node sends an error item to its `error` output: "The runner has no console-api credentials — the dcupl API node only works on a runner connected to dcupl (DCUPL_SETUP_URL)". Mail, run digests and run lists need a hosted runner.
- **Open triggers are reachable by every user of this machine.** A request trigger without `auth` on `127.0.0.1` answers anyone logged in to the machine, as any localhost server does. On a shared machine, give the trigger `auth` or stop the runner when you are done.

### Console workflows: pull → dev → deploy → push

A workflow built in the console is a project file like any other. To work on it locally:

```bash
dcupl files pull                                              # the console copy → dcupl/workflows/<key>.workflow-v3.json
dcupl workflow dev dcupl/workflows/<key>.workflow-v3.json     # iterate locally (logged in: project variables, runs reported)
dcupl workflow deploy --file dcupl/workflows/<key>.workflow-v3.json --runner <runnerUid>
dcupl files push                                              # sync the file back to the console
```

`deploy` ships the local file but does not sync it, so without the final `push` the console keeps showing the old version.

### Runner housekeeping

```bash
dcupl workflow local                    # = local status
dcupl workflow local logs -n 200        # the runner's log (npm: runner.log; Docker: docker logs)
dcupl workflow local history [<key>]    # past local runs, newest first (--limit, default 50)
dcupl workflow local stop               # stop; identity and workflows stay in ~/.dcupl/workflow-runner/
```

### The Console and the local runner

**Limited preview:** running workflows from the Console in the local runner is enabled only for some projects. The CLI commands in this section work without it; don't promise the user the Console side.

`dcupl workflow local pair` prints the link that pairs the dcupl Console in the user's browser with this machine's local runner (`--open` opens it, `--print` writes only the link, `--console <url>` for another console). The link holds the runner's key: give it to the user only, never into a log or an issue. The runner accepts `https://console.dcupl.com` and `https://dev.console.dcupl.com`; for another console origin (a local console on `http://localhost:4200`, say), restart it with `dcupl workflow local start --console-origin <origin>` (repeatable). `pair` warns with that command when the running runner doesn't allow the console.

---

## Reading a trace

**When a run is traced.** The runner records a data trace (per-node inputs/outputs, evaluated configs, request/response data, script `console` output) only when the trigger call asks for `dataTrace=true` **and carries the runner key** (`manager-key` header or query) — without the key the parameter is silently ignored (`v3-executor.controller.ts` `debugOptionsFor`). Only console-api holds that key, so a run is traced when it comes from:

- the console's **Test** panel with **Enable Data Trace** (console-api `POST …/workflows-v3/:id/triggers/:nodeId/invoke?dataTrace=true` adds the key);
- `dcupl workflow test|run --node <id>` (test-node, always traced);
- `dcupl workflow test|run` full runs (dcupl/dcupl-cli#288): they call that same console-api invoke route with `dataTrace=true`, so they are traced too and print the per-node trace below (console-api ≥ 1.5.15; an older one answers `console-api ≥ 1.5.15 is required for traced full runs`). The run request times out after 10 minutes; `--runner` is still required.

`test`/`run` render the trace:

- **Node id** and type
- **Status** — `ok` / `error` / `skipped`
- **Timing** — duration in ms
- **Console logs** — `console.*` output from script nodes
- **Errors** — error message + stack if the node failed

Human output is one line per node — `• <nodeId> [ok|ERROR, <n>ms] → <n> item(s)`, with `log:` and `error:` lines indented under it — headed by `Execution <id> — workflow <key>`. A full run then prints `Response:` with the workflow's response body (the first 4000 characters; `--json` carries all of it). There is no `PASS`/`FAIL` line: a run with any node error ends with `WORKFLOW_RUN_ERROR` and a non-zero exit code.

For structured output (e.g. when driving from an agent or CI script), pass `--json`:

```bash
dcupl workflow test --file dcupl/workflows/my-workflow.workflow-v3.json --runner <devRunnerUid> --json
```

A full run's JSON result is the trace (`executionId`, `workflowKey`, `status`, `nodes`) plus a **`response`** field holding the workflow's whole response body — what a client calling the trigger would get. Read `response` for the answer and `nodes` for how it came about; easier to parse than terminal output and unambiguous on pass/fail.

**Warnings go to stderr**, so `--json` stdout stays one JSON value per payload: e.g. a run whose trace could not be read (it still succeeds and names the `dcupl workflow trace --id … --run …` command to retry with), `trace --last` announcing the run it picked, the ignored `--trigger-key`. Read stdout for the result and stderr for these notes; don't merge the two streams before parsing.

> **On failure, `test`/`run` print the failed run first**: its execution id, the per-node trace and the runner's failure body (`--json`: a first line `{ executionId, status, nodes, error: { message, nodeId, errorType, … }, response }`, then the usual `{ success: false, error, code }`), and exit non-zero. The error line names the most specific cause: the runner's error envelope as `✗ <message> @ nodeId: <id> [errorType: …]`; a 403 attributable to a `dcupl-files` node becomes a `WORKFLOW_FILES_AUTH` hint (check `auth.apiKey`). A failure before the run started (workflow lookup, trigger auth, unreachable route) has no execution id and prints just the message, plus `(HTTP <status>)` when the body has nothing structured.

---

## Debugging a failing run

**Rule zero: read the run's status, not just the response body.** A failed run answers 500 / 504 (timeout) / 507 (memory) with `status: "failed"` — or `{ error }` from a Script Response — and `history`/`trace` record `failed` (dcupl-workflow-runner#82). A multi-write `dcupl-files` node is non-atomic: on a failure or timeout earlier writes stay committed; the node's `details.files[]` ledger (dcupl-workflow-runner#84) says which. Verify outputs with `dcupl files list`/`read`, not the run report.

**The loop:** `dcupl workflow test` (after a local edit) or `dcupl workflow run` (same deployment, other input) → read the execution id, the per-node trace and the `response` it prints → find the failing node → iterate on that node alone with `test --node` / `run --node` → full run again. Each run already prints everything `history` + `trace` would give you for it; reach for those two for runs the CLI did not start (console, schedules, clients) or when a run printed a stderr warning that its trace could not be read. A failed run (the runner answered non-2xx) prints the same execution id and trace plus the runner's error, and exits 1; with `--json` its first line is the run, `{ executionId, status, nodes, error: { message, nodeId, … }, response }`, so a script reads `.error.message`, not `.message`.

### Past runs: `history` + `trace`

```bash
dcupl workflow list                                      # deployed workflows + UIDs
dcupl workflow history --id <workflowUid> --json         # run-level: executionId, status, duration, error per run
dcupl workflow trace --id <workflowUid> --run <executionId> --json   # per-node: status, duration, error
dcupl workflow trace --id <workflowUid> --last                       # same, for the most recent run (prints which run it picked)
```

`trace` gives per-node status/duration/error for **every** run (human output is a `nodeId / status / durationMs / error` table; `--json` is the full graph state). Only a traced run (see "Reading a trace" — `dcupl workflow test|run`, or the console Test panel with **Enable Data Trace**) also carries `metadata.dataTrace`: evaluated node configs, truncated payload samples, script `console` output. (`dcupl workflow get/template/status` exist too — see `dcupl workflow --help`.)

### Re-triggering without redeploying: `dcupl workflow run`

```bash
dcupl workflow run <key> --runner <runnerUid>                          # full run, empty body
dcupl workflow run <key> --runner <runnerUid> --body '{"mode":"full"}' # inline JSON request body
dcupl workflow run <key> --runner <runnerUid> --input body.json        # body from a file (mutually exclusive with --body)
dcupl workflow run <key> --runner <runnerUid> --node <nodeId> --body '{"main":[{"json":{}}]}'   # one node, payload = test-node inputData
```

`run` never touches a local file and never redeploys: it looks the workflow up by key on that runner (`workflow list`'s deployed key or the bare template key both work), reads the trigger path/method from the deployed template (with `--body`/`--input` the first method that carries a body, any but `GET`; a trigger that answers only `GET` warns and runs without the body, and with `--json` stops with `TRIGGER_TAKES_NO_BODY`), and triggers it with `dataTrace=true` through the Console API, so the run is traced: it prints the execution id, the per-node trace and the response body, with `--json` the trace plus `response` (see "Reading a trace"). Use it to iterate on inputs against a deployment you've already made. Related flags on `deploy`/`test`: `--no-wait` (return without waiting for the hot-swap — reintroduces the stale-deployment race) and `--swap-timeout <ms>` (default 30000).

### Fallback: triggering the runner directly (calling a deployed workflow)

The CLI already shows a run's response body, so you don't need this to debug. Call the runner URL yourself only for what the CLI does not show: the raw HTTP status and headers as a client sees them, `?async=true` jobs, or a client integration you are building. This is how any client calls a deployed workflow:

```bash
# 1. deploy to a reachable runner (a local one is ideal). deploy ships this local file;
#    `dcupl files push` only syncs the console copy — it's not required to deploy.
dcupl workflow deploy --file dcupl/workflows/<key>.workflow-v3.json --runner <runnerUid> --yes

# 2. call the trigger; -i shows the status and X-Dcupl-Execution-Id
curl -si -X POST \
  '<runnerUrl>/v3/workflow/<projectId>-<key>/<triggerPath>' \
  -H 'api-key: <triggerKey>' \
  -H 'Content-Type: application/json' -d '{}'

# 3. per-node detail for that run
dcupl workflow trace --id <workflowUid> --run <X-Dcupl-Execution-Id>
```

URL parts: `<runnerUrl>` (with scheme) from `dcupl workflow runners list`; `<projectId>-<key>` is the deployed key (a runner set up without the project prefix uses the bare `key`; `dcupl workflow list` shows it); `<triggerPath>` is the trigger-request node's `path` **without its leading slash**. `api-key` (header, or `api-key`/`apiKey` query param) only when the trigger has `auth`; a missing/wrong key or an unknown deployed key answers `403`, a method/path no trigger matches `404` with `availableTriggers`. Don't add `?dataTrace=true`: without the runner key it is ignored (see "Reading a trace").

| The run ends in… | Response body |
|---|---|
| a `response-script` | what the script returns; failed: `{ "error": { message, detail, errorType, nodeId } }` |
| a `response-status` | `{ status: "completed", executionId, duration }`; failed: `status: "failed"` + `error: { message, detail }` |
| no response node | `{ status, executionId, data, metadata: { duration, nodesExecuted, itemsProcessed } }` — `data` holds the items of the nodes that end a branch; failed: `data: []` + `error` |

A failed run answers 504 (timeout), 507 (memory) or 500. A graceful workflow timeout keeps the response node's failure shape (Script Response → `{ error: { …, errorType: "TimeoutError" } }`, `response-status` → `{ status: "failed", executionId, duration, error }`); only a run the runner **kills** — out of memory, or a timeout the child doesn't answer within the 3 s grace — answers in the no-response-node shape `{ status, executionId, data, error, metadata }`, whatever its response node. E.g. a script node failure behind a Script Response:

```json
{"error":{"message":"csvToJson is not defined","detail":"ReferenceError: csvToJson is not defined …","errorType":"ReferenceError","nodeId":"clean"}}
```

⚠️ The answer comes from the **first node in `nodes[]` that ends a branch with items** — with a response node plus another branch ending in a step, let that step `return []`, or its items may become the answer (dcupl-workflow-runner#214, open).

`?async=true` answers at once with `{ jobId, status: "queued", workflowKey, statusUrl, eventsUrl, createdAt }`; poll `GET …/v3/workflow/<deployed-key>/jobs/<jobId>/status` with the same `api-key` (`status` `queued` | `running` | `completed` | `failed` | `cancelled`, `result` once completed), `DELETE …/jobs/<jobId>` cancels, `GET …/jobs/<jobId>/events` streams SSE; jobs are kept for one hour. A direct call also reaches a runner the Console API cannot, such as a local `http://localhost:3003`: `test`/`run` go through the Console API, so they need a runner it can reach; for a local runner, deploy and then call it like this (the run is untraced, so read it with `dcupl workflow trace`).

---

## Dev vs production runner — the key distinction

| Runner role | Use with | Behaviour |
|---|---|---|
| Dev runner | `dcupl workflow test` | `test` overwrites the runner's current deployment on every run. Treat as ephemeral. |
| Production runner | `dcupl workflow deploy` | `deploy` is confirm-gated (`--yes` for CI). Do not point `test` here. |
| Local runner | `dcupl workflow dev` + `run --local` | Runs on this machine, `127.0.0.1` only; deploys nothing. Not in `runners list`. See "Run locally". |

Always run `dcupl workflow runners list` to confirm UIDs before running `test` or `deploy`. There is no "dry-run" or draft state on a hosted runner — every `test` is a live deploy on that runner.

This table is about *caution*, not a hard binding: `deploy` works to **any** runner, and deploying to a **dev** runner and then re-triggering it with `dcupl workflow run` (see "Debugging a failing run") is the recommended iterate loop — it lets you vary inputs without redeploying. The rule that still holds firm: never point `test` (or a throwaway `deploy`) at a runner serving production.

---

## Syncing workflow files to the cloud

Workflow JSON files (`dcupl/workflows/*.workflow-v3.json` — `workflows/` under `baseFolder`) are plain project files. Sync them to the dcupl console using the standard `dcupl files` commands:

```bash
dcupl files status    # see what's changed
dcupl files push      # push local changes to the cloud
dcupl files pull      # pull cloud changes locally
```

See `references/cloud-sync.md` for the full file-sync reference.

---

## Common mistakes

- **Using `code` instead of `script`** in a script, response-script or dcupl-instance node config. The field is always `script`.
- **Setting fields on `response-status` config.** The config must be `{}`. Status is derived from workflow completion. Extra fields don't error — the schema silently **strips** them (Zod `.strip`), so a `statusCode` you add there is dropped with no warning and has no effect. Author it as `{}` so intent is clear.
- **Pointing `test` at a production runner.** `test` deploys unconditionally. Use a dedicated dev runner.
- **Running `test` without `--runner`.** `test` always deploys to a runner and needs its UID. To run without one, use `workflow dev` + `workflow run <key> --local` (see "Run locally").
- **Calling `localhost` from a node and expecting it to work once deployed.** It works in the local runner only; hosted runners block it (`dev` and `deploy` warn). Under Docker, the machine is `host.docker.internal`, not `localhost`.
- **A fix that "doesn't take" after `deploy --no-wait`.** `deploy`/`test` send the local file's content, so your edits *do* ship, and by default both wait for the runner's hot-swap to confirm (`--swap-timeout`, 30 s). With `--no-wait` that guarantee is gone: a trigger fired immediately after may still hit the previous deployment and reproduce the old error. If a fix seems ignored, drop `--no-wait` or re-trigger before concluding the code is wrong. (Separately, `deploy` does not push to the console — run `dcupl files push` to keep the cloud copy in sync.)
- **Reaching for bare `csvToJson`/`jsonToCsv` in a script node.** They aren't in the sandbox — use the namespaced `_csv.toJSON` / `_csv.fromJSON` (see "Authoring node logic").
- **Confusing the two apiKeys.** `dcupl-files` `auth.apiKey` is a project *workflow* key, not the console UUID in `dcupl.secrets.json`. A 403 on a files node almost always means the wrong key. Prefer `{{variables.dcupl_api_key}}` and the question doesn't arise.
- **Leaving a credential field empty "for the user to fill in later".** Deploy is now gated on unsatisfied `{{variables.x}}` references — missing *or* empty both block. An empty field yields an undeployable workflow, not a fixable one.
- **Routing to a custom output port nobody consumes.** A non-`main` port with items and no outgoing edge becomes an error item on `error` — and fails the run when `error` is unwired too. Wire every port you emit (see "Custom ports").
- **Returning `{ status, body }` from a `response-script`.** The returned object *is* the body; `status` sets nothing (HTTP is 200 unless the run failed). Return the body object itself (see "`response-script`").
- **Reordering `nodes[]` / `edges[]` or moving `ui.positions` while editing an existing workflow.** Edge order drives positional fan-in (`$json.at(i)`), and the user's canvas layout is theirs. Append, don't rearrange.
- **Putting payloads in `$state`.** It is copied into and out of every script isolate; keep it to scalars and short summaries. Rows and file contents travel on edges.
- **Dense, cryptic script code.** Scripts are read from a trace at 2am. Descriptive names, comments, real line breaks, English — see "Write the script to be read".
