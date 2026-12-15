---
name: easyeda-cli
description: >-
  Drive EasyEDA Pro (overseas edition; mainland: JLCEDA Pro / 嘉立创EDA专业版)
  through its built-in CLI: detect the client (Windows/macOS/Linux),
  read/write schematic data through the fast, async Source APIs (PCB source is
  alpha), awaiting the right barrier before reading derived results, create or
  modify .eprj3 projects, export netlist/BOM/Gerber/STEP/screenshot, or query
  the editor API and design-file format via the `doc` command family.
  Trigger on: "easyeda-pro", "lceda-pro", "EasyEDA CLI", "EDA CLI",
  "命令行操作嘉立创EDA", "命令行驱动EDA", "CLI", "Source API".
  Query docs progressively (`--search` → `--class-name` → `--method-name`);
  never dump a full `doc` namespace into context.
  This skill may lag; confirm usage with the installed client's `--help` and
  `doc` output.
  Scope: driving the editor via the CLI executable.
  In-editor JS / extension development / WebSocket bridge → easyeda-api skill;
  offline .eprj3 construction without the client → easyeda-eprj3 skill;
  generating EasyEDA format data → easyeda-format skill.
---

# EasyEDA Pro CLI

## Detect the client

At the start of every session, run the read-only detector from this skill.
`<skill-dir>` is the directory containing `SKILL.md`.

```bash
# macOS, Linux, Git Bash, WSL or MSYS2
bash "<skill-dir>/scripts/detect-easyeda-cli.sh"
```

```powershell
# Native Windows PowerShell
powershell -NoProfile -ExecutionPolicy Bypass -File "<skill-dir>\scripts\detect-easyeda-cli.ps1"
```

Heed the JSON `warnings`. `ok:false` means no installation was found. Stop and
ask the user to install the Pro desktop client (easyeda.com or lceda.cn).
The browser and legacy standard editions have no CLI. Never download or
install the client yourself.

Use `selected` unless `ambiguous:true`. In that case, ask which edition to
use (`easyeda-pro` for international or `lceda-pro` for mainland China) and
pick its entry from `installations`. Never mix editions.

Use the chosen entry's quoted absolute `executable` for **every command**,
replacing `easyeda-pro` in the examples. `ok:true` only means a candidate was
found. Check `cliCapable` and run `--help`. If the probe fails, stop and
report the error. Below v4.1.70, ask the user to upgrade before proceeding.
Report the edition, `installDir`, `executable` and version in one sentence.

- Windows usually resolves the command by name in a new terminal, but `PATH`
  can be stale. On macOS a shell alias may not work in non-interactive shells.
- For a Windows client detected from WSL, prefer Windows or Git Bash. In
  PowerShell capture stdout with `& "<executable>" --help | Out-String`.
- Quote paths with spaces and use forward slashes in CLI arguments and JavaScript.

## Discover commands and APIs

The installed client's `--help` and `doc` output take precedence over this
skill, memory and online docs. Find commands by English keyword, for example
`easyeda-pro --search session`. Check `--help` at each command and subcommand
before using its options. For MCP transports, see `easyeda-pro --mcp --help`.

Check the top-level `ok` on every JSON response. On failure, resolve or report
`error.code` and `error.message` before continuing.

`doc api`, `doc format` and `format validate` work without a running editor.
**Never send a full `doc` namespace to the conversation.** Search, then narrow
to the class or type, then to just the method you need:

```bash
easyeda-pro doc api --search waitForPersistReady
easyeda-pro doc api --class-name SCH_SourceDocument
easyeda-pro doc api --class-name SCH_SourceDocument --method-name waitForPersistReady

easyeda-pro doc format --search TMSchComponent
easyeda-pro doc format --class-name TMSchComponent
```

- Do not combine `--search` with the narrowing flags. If `total` exceeds the
  returned matches, narrow the keyword. Reuse results until the client changes
  or a signature conflicts.
- Before writing code, read the method's parameters, remarks, return type and
  example if present. Use the class's `callPath` under `eda` (for example,
  `eda.sch_SourceDocument`). Look up option types and enums with `--class-name`;
  use `writeAs` for enum values.
- Extension APIs require a live session. Use
  `doc external --session <id> --class-name <group>`, then add
  `--method-name <interface>`. This namespace has no `--search`.
- If a full listing is unavoidable, redirect it to a temporary file and extract
  only the relevant entries. A single line can contain the whole namespace.

## Choose the editor session

Ask the user about missing project, path or export choices instead of guessing.
Leave GUI-only steps to the user.

1. Run `doctor`. If `value.connected` is false, ask the user to start the
   client or use `open` without a path for a bare editor if a new window is
   allowed. Recheck the bridge. If `value.versionMatch` is false, ask the user
   to restart the editor and upgrade if the mismatch persists.
2. Check `mode query`. All three desktop modes support the CLI. Don't assume
   cloud or team services in `OFFLINE` or `HALF_OFFLINE`. `mode switch` only
   switches between those two, affects every window immediately and persists
   across restarts.
3. Each window is a session. Find a live one by project path and `origin` in
   `session list`; closed sessions can still be listed.
4. **Ask before opening a local project in `ONLINE` mode.** Even a headless
   window can change the running client to `HALF_OFFLINE`. Closing it may not
   restore `ONLINE`, and `mode switch` cannot switch back to it.
5. For a new window, keep the `value.sessionId` from `open --path <project>`
   and recheck `mode query`. Track which sessions you created.

Never close or abort `origin:user` sessions. Use `stop`, `activate` or
`session abort` only on explicit user request. `stop` shuts down the service;
`abort` is a last resort for a stuck session and discards unsaved edits.

## Run JavaScript with `invoke`

```bash
easyeda-pro invoke --session <id> --code-file operation.js --args '{"key":"value"}'
```

Write an async function body. Read the optional JSON object as `__CLI__.args`
(undefined if omitted), `await` asynchronous calls and `return` JSON-serializable
results. Convert `File` or `Blob` to base64 first. Use `--code` only for short
snippets: large inline arguments can fail before the CLI starts (`ENAMETOOLONG`).

- Check the editor version with `eda.sys_Environment.getEditorCurrentVersion()`
  and cross-check `isClient()` and `isHalfOfflineMode()` in the session.
- `ok:true` only means the code ran. Inspect `value`. Inside the script, check
  each operation's result and throw on failure. Source methods have their own
  `ok`; include `error.code` and `error.message` when throwing.
- Announce long operations and allow enough `--timeout` (ms) for the work and
  any waits. `REQUEST_TIMEOUT` stops the CLI waiting, **not the running code**.
  Check `error.cause.executionState` and verify the outcome before retrying a write.

## Read and write schematic data

Prefer `SCH_Source*` over canvas APIs for schematic data (create/update from
v4.1.83). The project must be open, but the target page need not be. For
page operations pass `{ projectId, schematicName, pageName }`:

- `projectId` is the `uuid` from `DMT_Project.getCurrentProjectInfo()`.
- Match the intended schematic and page in `DMT_Schematic.getAllSchematicsInfo()`.
  Use the schematic's `name` and the page's `name` within its `page` array,
  not the active tab or the first page by default.

Net labels belong to `SCH_SourcePrimitiveAttribute`, not the text class.
Don't pass internal keys such as `Symbol`, `Device`, `Footprint` or `Unique ID`
back in component `properties`; the entire write can fail with `PARAM_INVALID`.

Source wires do not snap or merge. Use `SCH_SourcePin.getGeometry` (v4.1.91+)
for pin directions and bounds after rotation and mirroring. Draw horizontal or
vertical segments with exactly matching endpoints. Passing over a pin or
crossing another wire does not connect it. Split the existing segment at a
T-junction so all three endpoints coincide.

### Wait for the result you need

**Await the write and check its result first.** A successful Source write is
queued, not necessarily on disk or reflected on the canvas. For immediate
verification, read back through Source `get` or `getGeometry`. Do not repeat a
write just because a derived result is stale.

Disk persistence and canvas consistency are independent. Await each required
barrier and check its result instead of sleeping, including after `save()`.
If an older client lacks a required barrier, use the canvas API instead of
Source and verify the result explicitly.

| Before | Await | Success |
| --- | --- | --- |
| Reading the project tree after opening a project or changing documents | `eda.dmt_Project.waitForReady(projectId)` (v4.1.79+) | `true`; pass the target UUID when switching projects |
| Using the canvas after `eda.dmt_EditorControl.openDocument(documentUuid)` | `eda.dmt_EditorControl.waitForDocumentReady(tabId)` (v4.1.79+) | `true`; activate lazy tabs so they load |
| Reading results derived from the schematic canvas | `eda.sch_Document.waitForAllDocsConsistent()` (v4.1.118+) | `ok:true` |
| Reading `.eprj3` files, closing the project, switching sessions or handing off | `eda.sch_SourceDocument.waitForPersistReady({ projectId })` (v4.1.106+) | `ok:true`; `value.notApplicable:true` is success for cloud projects |

- For netlist export, DRC, region queries or ratlines, open and activate the
  target schematic page **before** waiting for canvas consistency. Verify the
  active page with `eda.dmt_SelectControl.getCurrentDocumentInfo()`; a successful
  wait doesn't identify it. `ok:false, timeout:false` means the wait was
  unavailable or failed.
- On `PERSIST_TIMEOUT`, retry the wait with a longer `timeoutMs` (max `120000`),
  not the write. `PERSIST_FAILED` is a write failure. `getPersistState` is a
  snapshot: nonempty `pendingDocs` **or** `pendingManifest:true` means work remains.

## PCB and experimental APIs

Use `PCB_Primitive*` canvas APIs by default. PCB and DMT Source APIs and
`SCH_SourceDrc` can be alpha and absent from `doc api`. Probe them at runtime
only if explicitly needed; don't infer `PCB_SourceDocument` from its schematic
counterpart. Keep the canvas fallback.

Open and activate the target PCB before routing. `PCB_Document.autoRouting()`
has a 900-second cap that `--timeout` cannot extend. For long routes, use
`startAutoRouting` and poll `getAutoJobStatus(jobId)`. Only `completed` commits
the routes; cancellation discards intermediate geometry.

## Write and validate files

- Confirm write targets with the user and export under `projects/<project>/`.
  Restrict writes and `SYS_FileSystem` reads to the project roots even if the
  CLI session permits more. Get the roots from `eda.sys_FileSystem.getProjectsPaths()`
  in `OFFLINE` or `HALF_OFFLINE`; the call fails in `ONLINE`. Don't write if
  you cannot verify the root.
- For `saveFileToFileSystem`, a trailing `/` means an existing directory and
  requires `fileName`; otherwise the URI is the full file path. Check the
  boolean result and verify saved files on disk.
- `.eprj3` folder projects sync both ways: editor saves reach disk and direct
  disk edits reload in the editor. Before reading or writing `.esch2`, `.epcb2`
  or `.epan2` records, query `doc format --class-name <type>` for field names,
  types and `required` flags.
- When generating or editing records directly, run
  `easyeda-pro format validate --file <path>` on the complete DOCHEAD stream,
  not the `.eprj3` manifest. Check existing files before editing to identify
  pre-existing errors. Validate the result before opening or saving it in the
  editor. Even with `ok:true`, check `value.ok`, `value.summary` and
  `value.problems`. Fix errors you introduced, revalidate and report any
  remaining errors. Reserve `--lenient` for legacy editor files.

## Finish

After any required persistence wait, close each session you created with
`session close --session <id> --destroy`. Without `--destroy` a visible CLI
window stays open and keeps its renderer alive.

Report the commands run, bridge endpoint and connection/version match, run
mode, Source APIs and waits used, absolute artifact paths, session cleanup and
any failed step with its error message, as applicable.
