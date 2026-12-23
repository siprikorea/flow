# Flow

<img src="https://siprikorea.github.io/flow/canvas.png" width="78%" alt="Flow canvas: Message, KEY and IV feed a Cipher module wired to an Output node">

Place the modules you need on the canvas and wire them together — [try one in the browser](https://siprikorea.github.io/flow/#try) without installing anything, or see more at [siprikorea.github.io/flow](https://siprikorea.github.io/flow/).

A desktop workbench for wiring data through modules on a canvas. Only four kinds of thing go on a
flow — **input**, **processor**, **output**, and a saved flow dropped back in as a **part** — and a
run animates packets along the wires while each node's status (idle / running / done / error)
updates live, right on the canvas. Modules are installed from a registry (**Settings ▸ Modules**)
rather than bundled with the app, extended by writing one against the module contract, and read back
through pluggable result views — an ASN.1 tree beside the bytes, an image with its metadata, or one
you wrote yourself — instead of only hex and strings. Describe a flow in the **AI** panel and it is
assembled from the modules already installed, then editable by hand on the canvas like anything
built that way. Flows persist via auto-save and JSON export/import.

<img src="https://siprikorea.github.io/flow/ai.png" width="100%" alt="The AI panel building an AES encryption flow from a one-line request, with the finished node graph on the canvas">

Built with **Compose Multiplatform** (Kotlin). All UI, state, and logic live in `commonMain`;
`jvmMain` provides the entry point, file I/O, module process hosting, and the AI/MCP integrations.
It currently runs on the desktop (JVM) target.

## Requirements
- JDK 25 (the toolchain, and the Gradle daemon, are both pinned to 25)
- No separate Gradle install needed — the wrapper (`./gradlew`, pinned to 9.3.1) handles it

## Run / Build

```bash
./gradlew :flow:run              # Run the desktop app
./gradlew :flow:compileKotlinJvm # Compile only
./gradlew :flow:packageDistributionForCurrentOs  # Native distribution package
```

## Project Structure

```
flow_editor/
├── settings.gradle.kts          # rootProject "flow": flow, flow-mcp, flow-module-api,
│                                 #   flow-module-host, and one flow-modules/* subproject per module
├── gradle.properties
├── gradlew / gradlew.bat        # Gradle wrapper
├── flow-module-api/             # the contract a module or view is written against
│                                 #   (ModuleExtension / ViewExtension)
├── flow-module-host/            # the worker process a module actually runs in
├── flow-mcp/                    # the MCP protocol wrapper (official Java SDK), shared by the
│                                 #   in-app assistant and `cli --mcp`
├── flow-modules/                # first-party modules (flow.hash, flow.cipher, flow.base64, …),
│                                 #   one Gradle subproject each — see registry.json and Modules below
└── flow/                        # the app itself
    ├── build.gradle.kts         # Kotlin Multiplatform + Compose + serialization
    └── src/
        ├── commonMain/kotlin/flow/
        │   ├── core/            # Workspace (top-level state), EditorState (history, wiring,
        │   │                    #   simulation), Geometry, Keymap
        │   ├── engine/          # Engine.kt — the UI-independent execution engine, also used by
        │   │                    #   the CLI and MCP's run_flow
        │   ├── model/           # Model (Node/Edge/FlowFile), Registry/RegistryModel (installed
        │   │                    #   and available modules), Ai, Output (views), Update
        │   ├── i18n/            # KO/EN dictionaries
        │   ├── platform/        # expect: persistence, file I/O, module process hosting
        │   └── ui/
        │       ├── shell/       # App (top-level layout), MenuBar, EditorTabs, StatusBar
        │       ├── canvas/      # CanvasView, NodeView, Minimap
        │       ├── tools/       # ProjectPanel, ModulePalette, AiPanel, RightToolWindow
        │       ├── props/       # PropsPanel — the selected node or edge
        │       ├── data/        # DataEditor
        │       ├── io/          # the built-in input/output boundary modules, EndPicker
        │       ├── common/      # Widgets, hand-drawn icons, pickers, shared chrome
        │       └── theme/       # Palette, type, dimens, fonts
        └── jvmMain/kotlin/flow/
            ├── Main.kt          # application entry point, window
            ├── platform/        # actual: ~/.flow persistence, AWT dialogs, module process I/O
            ├── ai/              # the in-app assistant: CLI- and HTTP-backed agents across
            │                    #   providers (Claude, OpenAI, Gemini, Ollama), tools, prompt
            ├── cli/             # terminal entry point (Cli.kt, FlowRunner.kt)
            └── mcp/             # the MCP server side: FlowTools, ModuleTools, FlowBuilder
```

## Layout (single editor screen, 100vh)
1. **Menu bar** — logo, File/Edit/Window dropdowns, Start / Run Selection / Stop buttons, KO/EN toggle
2. **Left activity rail** — Project / Modules / AI buttons; each opens its panel, and pressing the button of the panel already showing collapses it
3. **Project panel** — the flows folder as a tree (see below)
4. **Module palette** — installed module cards, grouped by category (drag onto the canvas)
5. **AI panel** — a chat with an assistant that reads and writes flows through the same tools MCP exposes (see below)
6. **Canvas** — dotted grid background, nodes/edges/packets, minimap in the bottom-right
7. **Properties panel** — selected node (edit name/ID/params/ports) or edge (from → to, delete)
8. **Right activity rail** — Settings / Properties buttons, same toggle behaviour as the left rail

Both rails mark the cursor position with a faint wash on hover and keep the open one lit with an accent bar on the window edge.

## Project panel (file tree)
Files and folders work as they do in a code editor. Nothing is open at startup: the panel says so and offers **Open Folder…**, and **File ▸ Open Folder…** points it at any folder on disk, which then shows as a tree — the root row carries the folder name with its full path beside it, and folders expand by their chevron (or a double-click). **File ▸ Close Folder** puts it back to nothing.

**File ▸ Open File…** opens a single `.flow` whether or not a folder is open. With one open the file is copied in and becomes part of the project; with none it is edited where it lies and saves back to its own path, so one file can be worked on without adopting its folder.
- **Select** — click; Cmd/Ctrl+click extends the selection
- **Open** — double-click a flow file (a folder toggles instead)
- **Add** — the header's `+` creates a flow and the folder icon creates a folder, both inside the selected folder
- **Right-click menu** — New ▸ (Flow / Directory), Open, Rename, Delete, and Refresh on the root row; New puts the item in the clicked folder, or in the clicked file's folder
- **Shortcuts** — the menu shows each item's binding; ⌘N / ⌘⇧N create a flow or folder, F2 renames, ⌫ deletes the tree selection and ⌘, opens Settings (rename and delete apply while the tree is the panel last clicked in, so Delete still clears a canvas selection). All four are rebindable in Settings ▸ Keymap
- **Delete** — deleting a folder removes everything under it (after a confirmation) and closes any of its open tabs
- Every file in the folder is listed; anything that isn't a `.flow` file is greyed out and opening it reports an error instead of showing an empty canvas
- Files are addressed by their path relative to the flows root (`sub/dir/a.flow`), which is what open tabs, the session, and `comp:` component references all store
9. **Status bar** — interaction hints, module/connection counts, zoom controls, last auto-save time

## Behavior
- **Add a module**: drag a sidebar card onto the canvas — the drop point is converted to world coordinates and snapped to the grid
- **Drag / resize a node**: drag the header to move, drag the bottom-right handle to resize (min 120×60); both snap to the grid in real time and push a single history entry on release
- **Create a connection**: drag from an output port → dashed preview curve → release on an input port to create an edge (no self-connections; one edge per input port — an existing one is replaced)
- **Select / delete**: click nodes or edges to select, Delete/Backspace to remove, Escape to cancel a wire or close a menu
- **Pan / zoom**: Space + drag to pan, wheel to zoom about the cursor (0.3–2.5)
- **Undo / Redo**: Ctrl+Z / Ctrl+Shift+Z / Ctrl+Y (snapshot stack, up to 60)
- **Run simulation**: starts from source nodes (no incoming edges) → run a node → activate outgoing edges (packet animation) → next node. Every node gets the same step, from the animation-time setting: what a module does with its own options is the module's business, so the host never paces a particular one. A node with input ports but no incoming connection becomes `error`. "Run Selection" starts directly from the selected node (input check skipped). The run ends automatically once no timers remain
- **Independent branches run at the same time**: a node starts as soon as the nodes feeding it are done, so a slow module holds up only what comes after it — a sleep on one branch no longer stalls an unrelated one. Modules are therefore called concurrently and must keep no state between calls, which the module contract already requires
- **Stop reaches the modules**: it cancels the engine pass as well as the animation, and a module is run where cancellation interrupts its thread — so one parked in a sleep, a wait, or interruptible IO gives up rather than finishing in the background and delivering its result afterwards. A module spinning in a loop that never checks cannot be reached by anything
- **An module cannot take the run down with it**: whatever a module throws — or returns, including nothing at all — is attributed to its node and stops that branch. A value that feeds more than one node is copied per consumer, so a module that writes through the array it was handed cannot alter what another branch reads. A component that is missing, fails inside, or nests into itself fails the node that referenced it instead of returning empty output or exhausting the process
- **A failing node stops its branch**: the node is marked red and nothing downstream of it runs, since its output was never produced. Branches that do not depend on it carry on and produce their results, and only the node that actually failed reports an error — the ones waiting on it are simply never reached
- **Auto-layout** (Edit menu): BFS depth-based column layout (x = 60 + depth·280)
- **Localization**: KO/EN toggle for the whole UI, selected language is persisted

## State & Persistence
- `Node{id, type, label, x, y, w, h, inputs[], outputs[], params, status}` / `Edge{id, from, to, active}`
- Renaming a node id syncs every referencing edge; port rename/removal behaves the same way
- Auto-save: state changes are debounced by 350ms and written to `~/.flow/flow.json`
- JSON export: `{version, nodes, edges, seq}` / import via an AWT file dialog

## Design Tokens
Colors, spacing, and typography come from [Palette.kt](flow/src/commonMain/kotlin/flow/ui/theme/Palette.kt) and [FlowDimens.kt](flow/src/commonMain/kotlin/flow/ui/theme/FlowDimens.kt) — light and dark are both full token sets, not one theme with overrides.
- Backgrounds (dark): app #14161B · panel #202329 · canvas #17191D · node #1D212B
- Accent #3574F0 · success #4E9E5F · error #DB5C5C · category dots: input #F2C94C · processor #B07BFF · output #4FA3FF · part #62C6FF
- Grid unit 20; radius is semantic, not per-component — `control` 4, `surface` 6, `dialog` 8, `window` 10
- Fonts: system sans-serif (UI) + monospace (ids and code values)

## Tests

```bash
./gradlew :flow:jvmTest      # or just ./gradlew build
```

The suite is built out of defects that actually happened, so each case names the behaviour a user
would have seen rather than an internal detail. The flow files it runs live in
[flow/src/jvmTest/resources/flows](flow/src/jvmTest/resources/flows) — real `.flow` files, one per
scenario, so the format the app reads is exercised too and a fixture that stops parsing fails on its
own rather than quietly turning other tests into ones that prove nothing.

What is covered:

- **Engine** — a module that is not installed fails rather than passing its input through; a failing
  node stops its own branch and only that branch; a module writing through its input cannot reach a
  sibling's data; a component that fails, is missing, or names itself fails the node that used it
  without taking the process with it; a cycle terminates
- **Authoring** (`build_flow`) — layout places a node against what feeds it, honours coordinates it
  is given, and keeps an auto-placed node right of a pinned source; unknown types, bad ports and
  duplicate ids are refused; wiring faults are reported
- **Versions** — the comparison that decides whether an update is offered, including `1.10 > 1.2`
  and `1.0 == 1.0.0`
- **Input files** — a cin whose file has moved falls back to the bytes on its port, which is what
  the data editor shows

## Terminal CLI

Besides the UI, a component can be executed from the terminal: pick a component (a flow with input/output boundary nodes) and feed it input; it evaluates the graph and prints the output. Backed by a UI-independent execution engine (`flow.engine`).

```bash
./gradlew :flow:cli --args="--list"            # list available components
./gradlew :flow:cli --args="triple 5"          # single input → out = 15
./gradlew :flow:cli --args="double --in in=10" # per-port input → out = 20
```

Components are read from the open folder (by name) or a file path. The engine evaluates nodes in topological order; `map`/`filter` expressions are handled by a small evaluator (arithmetic, comparisons, variable `x`/`value`), and nested `comp:` nodes are expanded recursively.

## Updating Flow itself

The app checks its own release on the way in — one request to where it is published, which says
nothing unless there is something newer than what is running — and **Settings ▸ Update** says what
it found, with a button that installs it. The status bar carries one word when an update is waiting.

Installing one downloads the `.dmg` for this platform, checks that the app inside it is signed and
is this same application, and only then puts it in place of the running bundle and restarts. Every
reason it might not work is reported before anything is replaced, and if putting the new one in
place fails the old one goes back. A build run from Gradle knows it has no version and is never
offered an update.

The check can be turned off in the same place; it is off entirely for a build that was not
packaged.

## Modules

A module is code you install; a component is a flow file built inside the Flow tool and added there. A module is identified by a **package-format id**, declares input/output ids, and may declare typed options (text / number / select) shown in the property panel. Its ports carry **bytes**. Both the ports and the options on show can depend on the current option values (`inputsFor` / `outputsFor` / `optionsFor`) — `flow.keyfactory` swaps its ports between `password`+`salt` and `key`, and hides the options its algorithm doesn't use. The `flow-module-api` module defines the contract:

- **Module** (`ModuleExtension`) — the implementation: `process(inputs: bytes, options) → outputs: bytes`. Distributed as code, registered under `META-INF/services/flow.extension.ModuleExtension`. The file is a jar and the class loader reads it by content, but it carries a `.flowmod` suffix so it is recognisable as a Flow module rather than as any other library; the older `.flowext` and a plain `.jar` still load, so anything installed earlier keeps working.

Nothing ships with the app — the palette starts empty and every module arrives by being installed
from **Settings ▸ Modules**. The published set covers the JCA facilities plus a few utilities:
`flow.hash`, `flow.mac`,
`flow.signature`, `flow.cipher` (symmetric algorithms, and RSA with PKCS#1 or OAEP padding),
`flow.keygen`, `flow.keypairgen`, `flow.keyfactory` (PBKDF2 derivation, and PKCS#8 / X.509 /
certificate keys as DER or PEM), `flow.keystore` (PKCS#12 and JKS stores → private key,
certificate, public key), `flow.securerandom`, `flow.base64` (standard or URL-safe alphabet, with
or without padding), `flow.slice` (a byte range and the remainder — how a prepended IV is taken
off a ciphertext), `flow.merge`, `flow.split`, `flow.sleep` and `flow.mcp`.

First-party modules live under `flow-modules/` using `flow.*` package ids. They are built the
same way anyone else's would be and published to the registry — the app has no privileged set. Their
registry entries (id, version, description, ports, category) are hand-kept in
`flow-modules/registry.json`; a release build fails if it drifts from the jars actually built.

An module also declares its own `category` ("crypto", "pki", "ai", "messaging", "other"), which is what
groups it in the palette — the registry's copy groups the Modules screen, and a test holds the two
to the same answer. One that declares nothing, or a category this build has not heard of, is listed
under Other rather than dropped.

### Storage & sandbox (installed, read-only)
Everything installed lives under `~/.flow/modules/<id>/`, keyed by id, each in **its own folder**
with its dependency JARs bundled alongside — either a module's jar(s), or a component's
`component.json` plus the module jars it depends on. What makes a folder a component is the presence
of `component.json`; without that distinction a component's bundled dependency would register itself
as an installed module. Each runs in a **sandbox**: an isolated classloader over just its own
folder's JARs, so one module's dependencies never clash with another's.

Each module runs in **its own process**. The app starts a worker JVM per module the first
time it is used and keeps it for later calls. It can see the module contract, the Kotlin runtime,
that module's own jars, and the third-party libraries the app itself runs on, which are lent so that
a view need not carry its own Compose. A library the app lends is found before a copy the module
bundles, so a module that needs one of those gets the app's version. A module's dependencies cannot
meet another module's, it cannot reach `flow.core` or `flow.platform`, and what it does to its own
JVM stays there — a module calling `Runtime.halt` takes down only its worker, and the next call
starts a fresh one.

It is also what makes **Stop** unconditional: a module spinning in a loop that ignores interruption
cannot be stopped inside a shared JVM by any means the platform offers, but a process can be ended.

The cost is a JVM per module: the first scan pays their startup (about a second for fifteen), and
port data crosses a pipe, so a very large payload is copied on the way in and out.

Installed items are read-only; editing one and saving writes a **separate file** into `flows/`.

`~/.flow` holds only what belongs to the app — installed modules, `settings.json` for the
preferences Settings edits, and `session.json` for the window layout. It sits under the user's home
on every platform, and is not where flows live: those are wherever the open folder is.

### Installing
**Modules** (logo menu) lists what the registry offers with **Install**, or **Update** when it
carries a newer `version` than the installed one, and **Uninstall** on anything already installed.
The same list covers what was installed from a file rather than the registry, so nothing becomes
unremovable; **Install module…** above it takes a jar. **Settings ▸ Flows** lists the open folder's flows — the same
folder the project panel and the module palette read, so a flow appears in one place rather than
needing to be registered somewhere else. **Install flow…** copies a `.flow` from
elsewhere into it, and removing a row deletes the file after a confirmation. If an id already
exists you're asked to **overwrite**.

A flow whose module is not installed now fails on that node rather than passing its input through
untouched, so a missing hash module reports the problem instead of returning the plaintext.

The registry is a JSON manifest served over HTTPS — by default the `extensions.json` asset on the
latest [siprikorea/flow release](https://github.com/siprikorea/flow/releases/latest), alongside the
jars it lists (built and checked against the manifest by [build.yml](.github/workflows/build.yml) on
every tagged release). `registryUrl` in `settings.json` points anywhere else that serves the same
shape. From the terminal:

```bash
./gradlew :flow-modules:base64-module:jar
./gradlew :flow:cli --args="--install /abs/path/base64-module.jar"   # add --force to overwrite
./gradlew :flow:cli --args="--mcp"                                     # MCP server on stdio
```

Modules: `flow-module-api` (contract), `flow` (editor + CLI + install/registry), `flow-mcp` (the MCP protocol, over the official Java SDK), `flow-modules/base64-module` (`flow.base64`, with an encode/decode option), `flow-modules/mcp-module` (`flow.mcp`, calls a tool on an external MCP server) and `flow-modules/sample-module` (`com.example.mul3`, `com.example.upper`).

## MCP

Flow speaks the Model Context Protocol in both directions. The server side is the official
[MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) (MIT), wrapped by the `flow-mcp`
module: the protocol — initialize, the capability handshake, `tools/list`, `tools/call`, `ping`,
the framing, the version negotiation — is the SDK's, and what this repository writes is the tools.
`flow.mcp.FlowTools` is those tools and knows nothing about MCP, which is why the assistant inside
the app calls the same ones without a protocol in between.

### Flow as an MCP server
`cli --mcp` lets a client such as Claude Desktop or Claude Code **author** flow files: describe what
a flow should do and it is drafted from the installed modules, wired up and laid out.

| Tool | |
|---|---|
| `list_nodes` | every building block — cin/cout, each module's ports and options, flows installed as components |
| `list_flows` | the project's flow files with their ports |
| `read_flow` | a flow as the same `{nodes, edges}` spec `build_flow` takes, plus its `problems` |
| `validate_flow` | verify a saved flow and report every fault found |
| `build_flow` | build a `.flow` from that spec and return its contents |
| `save_flow` | the same, written into the open folder |
| `run_flow` | run a saved flow headlessly with real input and return what it output |
| `open_flow`, `set_flow_input`, `start_flow`, `stop_flow` | act on the running app's own tabs (they refuse when it isn't running) |

Each installed module is a tool of its own besides — `flow_hash`, `flow_cipher` and so on — so a
single step can be run without a flow to put it in.

`build_flow` takes the graph, not the file format: nodes by type, edges as `"node.port"` (or just
`"node"` when that side has one port). Port lists, edge ids and node sizes are worked out server
side — a module's ports can depend on its options, so they are asked for rather than assumed.
Coordinates are optional: set `x`/`y` to place a node deliberately, or leave them off and the graph
is laid out left to right with each node centred on whatever feeds it.

**Nothing is written.** `build_flow` hands back the file's contents and stops there; what goes into
the project is the user's call, so they save it and bring it in through **File ▸ Open File…** or by
dropping it on the window. Editing an existing flow is therefore `read_flow` → change the spec →
`build_flow` → save over it. The folder Flow has open is only ever read by this server, and the
reading tools say so when there is none.

Both `read_flow` and `validate_flow` report the faults that can be established structurally: a
module that is not installed, an option set to a value it does not accept, ports that no longer
match a node's options, an edge to a port that isn't there, an input fed twice or not at all, a
loop in the wiring, a missing `cin`/`cout`.

A client needs a plain command, and gradle's own output would corrupt the protocol stream, so
generate a launcher that has the classpath baked in:

```bash
./gradlew :flow:mcpLauncher      # writes flow/build/flow-mcp
claude mcp add flow -- /abs/path/to/flow/build/flow-mcp
```

The equivalent entry for a `mcpServers` config block is
`{"flow": {"command": "/abs/path/to/flow/build/flow-mcp"}}`. The tool list is settled when the
server starts — a module installed afterwards needs a restart, which is what a client does
between sessions anyway — while the flows themselves are read from disk per call, so one saved
while the server runs shows up without one. Only protocol messages go to stdout; logs go to stderr
(no SLF4J binding is on the classpath, so the SDK's own logging is a no-op and cannot reach the
protocol's stream).

### Claude Desktop extension (.mcpb)
For Claude Desktop the server can ship as an extension bundle instead of a config entry:

```bash
./gradlew :flow:mcpbBundle          # writes flow/build/flow.mcpb
```

That one task runs all three steps: `mcpbStage` lays out `flow/build/mcpb` (manifest + server jars),
`mcpbBundleVerify` drives the server staged there and checks it answers,
then the zip itself is done by `npx -y @anthropic-ai/mcpb pack` — so Node has to be on `PATH`.

Install the resulting `.mcpb` from **Settings ▸ Modules ▸ Advanced settings ▸ Install Module…**.
Without Node, run `:flow:mcpbStage` alone and point **Install Unpacked Module** at
`flow/build/mcpb` — same layout, just not zipped. That directory is build output, so `./gradlew
clean` removes it.
The manifest and the launcher live in [flow/mcpb/](flow/mcpb); the bundle carries no modules of
its own, reading both flows and installed extensions out of `~/.flow` as the app does. Claude Desktop bundles a Node runtime but no JVM,
so the launcher resolves a JDK 25+ from `JAVA_HOME`, then `/usr/libexec/java_home`, then `PATH` — one
has to be installed on the machine. Only the jars the MCP path actually loads are staged (no Compose
or Skiko): the app's own, the SDK's, and what the SDK brings — Jackson, Reactor, the schema
validator — which puts the bundle near 10MB.

### Calling an MCP tool from a flow
The `flow.mcp` module ("MCP Tool") runs an MCP server as a child process and calls one of its
tools. `command` is the server command line, `tool` the tool to call, `argument` the argument the
`in` port feeds (default `input`), and `arguments` any further arguments as a JSON object; the
tool's text content lands on `out`. Leaving `tool` blank lists the server's tools instead — the
module drops its `in` port and the argument options in that mode.

## Notes
The numeric specs — grid snapping, port placement, bezier curves, simulation timings — come from the original HTML design prototype. This repository is a Compose Multiplatform reimplementation of that spec.
