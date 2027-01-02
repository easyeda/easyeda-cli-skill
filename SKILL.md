---
name: easyeda-cli
description: >-
  Drive EasyEDA Pro (overseas; mainland: JLCEDA Pro / 嘉立创EDA专业版) through
  its built-in CLI. Use to detect the client, read/write schematic data via
  the fast async Source APIs (PCB source is alpha), manage .eprj3 projects,
  export netlist/BOM/Gerber/STEP/screenshot, or query the editor API and
  design-file format via the `doc` commands. Trigger on: "easyeda-pro",
  "lceda-pro", "EasyEDA CLI", "EDA CLI", "命令行操作嘉立创EDA", "命令行驱动EDA",
  "CLI", "Source API". Query docs progressively (`--search` → `--class-name` →
  `--method-name`); never dump a full `doc` namespace. This skill may lag;
  trust the installed client's `--help` and `doc` output. Scope: driving the
  editor via the CLI executable. In-editor JS / extensions / WebSocket bridge
  → easyeda-api skill; offline .eprj3 without the client → easyeda-eprj3
  skill; generating EasyEDA format data → easyeda-format skill.
---

# EasyEDA Pro CLI

The installed client's `--help` and `doc` output always win over this file.
Examples use `easyeda-pro`; substitute the detected executable.

## Detect the client

Run the read-only detector at the start of every session (`<skill-dir>` is
this file's directory):

```bash
bash "<skill-dir>/scripts/detect-easyeda-cli.sh"        # macOS, Linux, Git Bash, WSL, MSYS2
```

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "<skill-dir>\scripts\detect-easyeda-cli.ps1"
```

- `ok:false` → no installation; ask the user to install the Pro desktop client
  (easyeda.com / lceda.cn). Never install it yourself.
- Obey `warnings`. `ambiguous:true` → ask which edition (`easyeda-pro`
  international, `lceda-pro` mainland) and use that entry from `installations`.
  Never mix editions.
- Use the chosen entry's quoted absolute `executable` for every command. Check
  `cliCapable` and version; if the probe fails, stop and report. Below v4.1.70,
  ask the user to upgrade.
- Report edition, `installDir`, `executable` and version in one sentence.
- Windows usually resolves the command by name in a new terminal, but `PATH`
  can be stale. On macOS, shell aliases do not work in non-interactive shells
  — use the absolute path.
- In PowerShell pipe stdout: `& "<executable>" --help | Out-String`. Quote
  paths with spaces and use forward slashes.

## Discover commands and docs

- `--search <keyword>` finds commands; check `<command> --help` /
  `<subcommand> --help` before using options. MCP: `--mcp --help`.
- Every CLI response is JSON: check top-level `ok`; on failure read
  `error.code` / `error.message` and adapt.
- **Never dump a full `doc` namespace into the conversation.** Query
  progressively:

```bash
easyeda-pro doc api --search waitForPersistReady
easyeda-pro doc api --class-name SCH_SourceDocument
easyeda-pro doc api --class-name SCH_SourceDocument --method-name waitForPersistReady
easyeda-pro doc format --search TMSchComponent
easyeda-pro doc format --class-name TMSchComponent
```

`--search` is mutually exclusive with the narrowing flags; narrow the keyword
if `total` exceeds the returned matches. `doc external --session <id>
--class-name <group> [--method-name <interface>]` needs a live session and has
no `--search`. If a full listing is unavoidable, redirect it to a temp file and
extract only what you need. Before writing code, read the method's params,
remarks, returns and example; use the class `callPath` under `eda`, and
`writeAs` for enum values.

## Session workflow

- `doctor`: if `connected:false`, ask the user to start the client, or use
  `open` without a path for a bare editor if allowed; recheck. If
  `versionMatch:false`, ask to restart/upgrade.
- `mode query` reads the mode; see `mode --help` for switching (per-session or
  global depending on version). All desktop modes support the CLI; don't assume
  cloud/team services in `OFFLINE` / `HALF_OFFLINE`. Ask before changing mode
  or opening a local project while `ONLINE` — check `open --help`.
- Each editor window is one session. `session list` shows `origin`
  (`cli`/`user`), path and title. Reuse the `value.sessionId` from
  `open --path <project>`. Never close/abort `origin:user` sessions; use
  `stop`, `activate` or `session abort` only on explicit user request.
- Ask the user about missing project/path/export choices; leave GUI-only steps
  to the user.

## Run JavaScript with `invoke`

```bash
easyeda-pro invoke --session <id> --code-file operation.js --args '{"key":"value"}'
```

Code is an async function body; `__CLI__.args` is the JSON object (undefined if
omitted); `return` JSON-serializable data. Use `--code-file` for long code
(`--code` can fail with `ENAMETOOLONG`). Convert `File`/`Blob` to base64 before
returning.

- `ok:true` only means the code ran. Inspect `value`; inside the script check
  each result and throw with `error.code` / `error.message` on failure.
- Check the editor version with `eda.sys_Environment.getEditorCurrentVersion()`;
  cross-check `isClient()` / `isHalfOfflineMode()`.
- Announce long operations and pass enough `--timeout` (ms). `REQUEST_TIMEOUT`
  stops CLI waiting, not the running code; check `error.cause.executionState`
  and verify before retrying a write.
- Each `invoke` starts a new CLI process and bridge connection. For many small
  operations, put them in one `invoke` script, or keep one `--mcp stdio` server
  process alive and call its tools repeatedly; a warm connection avoids paying
  startup for every call. Do not add automatic retries or replays for writes:
  inspect the document state after a timeout or disconnect.

## Schematic data: prefer Source APIs

Prefer `SCH_Source*` over canvas APIs: they address project/schematic/page
directly, don't need the target page open, and are much faster (project must be
open). Pass `{ projectId, schematicName, pageName }` — `projectId` from
`DMT_Project.getCurrentProjectInfo().uuid`; names from
`DMT_Schematic.getAllSchematicsInfo()`. Net labels are on
`SCH_SourcePrimitiveAttribute`, not the text class. Do not pass internal keys
(`Symbol`, `Device`, `Footprint`, `Unique ID`) in component `properties`.

Source methods return `{ ok, value }` / `{ ok:false, error }`: check the inner
`ok`. Source writes are literal (no snapping/merging; endpoints must match;
crossings do not connect; wire segments horizontal/vertical) — read the method
remarks for exact rules before writing. A successful write is queued, not on
disk or canvas; verify with Source `get` / `getGeometry`, don't repeat a write
because a derived result is stale.

### Wait for the right barrier

Await the write first, then the barrier your next step depends on; never rely
on fixed sleeps. Version gates and parameters are in `doc api`.

| Before | Await |
| --- | --- |
| Reading the project tree after opening/changing docs | `eda.dmt_Project.waitForReady(projectId)` → `true` |
| Using the canvas after `eda.dmt_EditorControl.openDocument(uuid)` | `eda.dmt_EditorControl.waitForDocumentReady(tabId)` → `true` (activate lazy tabs first) |
| Reading canvas-derived results (netlist, DRC, region queries, ratlines) | `eda.sch_Document.waitForAllDocsConsistent()` → `ok:true` (schematic editor must be active; activate target page first) |
| Reading `.eprj3` on disk, closing/switching sessions, handing off | `eda.sch_SourceDocument.waitForPersistReady({ projectId })` → `ok:true` (cloud `notApplicable` is success) |

`waitForAllDocsConsistent` returning `ok:false, timeout:false` means
unavailable/failed, not timeout. On `PERSIST_TIMEOUT`, retry the wait with a
larger `timeoutMs`; `PERSIST_FAILED` is a real failure. If an older client
lacks a barrier, fall back to canvas APIs and verify explicitly.

## PCB and files

- Use `PCB_Primitive*` canvas APIs by default. PCB/DMT Source APIs and
  `SCH_SourceDrc` are alpha and may be absent from `doc api`; probe only if
  needed. Never assume `PCB_SourceDocument` exists.
- Activate the target PCB before routing. `PCB_Document.autoRouting()` has a
  900 s cap `--timeout` cannot override; for long routes use `startAutoRouting`
  + `getAutoJobStatus` and wait for `completed` (cancel discards geometry).
- Confirm write targets with the user; export under `projects/<project>/`.
  Query `eda.sys_FileSystem.getProjectsPaths()` and keep `SYS_FileSystem`
  reads/writes under those roots. Check `saveFileToFileSystem`'s boolean
  result and verify files on disk.
- `.eprj3` folder projects sync both ways. Before reading/writing `.esch2` /
  `.epcb2` / `.epan2` records, query `doc format --class-name <type>` for
  fields and `required`. Validate generated content with
  `format validate --file <path>` on the complete DOCHEAD stream before
  opening/saving; top-level `ok` may be `true` while `value.ok:false` — inspect
  `value.ok`, `value.summary`, `value.problems`.

## Finish

Close each session you created with `session close --session <id> --destroy`
(**`--destroy` is required** to close a visible CLI window). Report commands
run, bridge/endpoint state, mode, Source APIs/barriers used, artifact paths and
any failures with error messages.
