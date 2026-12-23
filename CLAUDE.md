# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Flow is a desktop canvas app (Compose Multiplatform, Kotlin, JVM target only) for wiring byte data
through installable modules. The README is long and accurate. Read it for user-facing behaviour.

## Commands

JDK 25 is required (the toolchain and the Gradle daemon are both pinned to it). Use `./gradlew`
(Gradle 9.3.1).

```bash
./gradlew :flow:run                      # run the desktop app
./gradlew :flow:compileKotlinJvm         # compile only
./gradlew assemble && ./gradlew build    # what CI runs: assemble first, because tests read module jars off disk
./gradlew :flow:jvmTest                  # app + module tests
./gradlew :flow:jvmTest --tests 'flow.engine.EngineTest'            # one class
./gradlew :flow:jvmTest --tests 'flow.engine.EngineTest.someName'   # one test
./gradlew :flow:jvmTest -PflowTestHome=/tmp/empty   # run tests as CI sees them (no ~/.flow modules installed)
./gradlew :flow-modules:hash-module:jar  # build one module jar → flow-modules/hash-module/build/libs/
./gradlew :flow:cli --args="--list"      # headless CLI (also --install <jar>, --mcp)
./gradlew :flow:mcpLauncher              # writes flow/build/flow-mcp (stdio MCP server launcher)
./gradlew :flow:mcpbBundle               # Claude Desktop .mcpb (needs Node/npx on PATH)
./gradlew :flow:suggestRuntimeModules    # JDK modules the app code needs, for jpackage
```

Tests that pass locally can fail in CI when they depend on modules installed under `~/.flow`. Use
`-PflowTestHome` to check this before pushing.

## Architecture

Gradle subprojects (`settings.gradle.kts`):

- **`flow`**: the app. All UI, state and logic live in `commonMain`. `jvmMain` holds the entry
  point (`Main.kt`), the `actual` platform code (file I/O, `~/.flow` persistence, module process
  hosting), the AI assistant (`ai/`), the CLI (`cli/`) and the MCP tools (`mcp/`).
- **`flow-module-api`**: the contract modules are compiled against (`ModuleExtension`,
  `ViewExtension`, `ExtensionOption`). **It is an ABI.** Users already have jars built against
  it, so changes must be additive only: new members with defaults, never a new parameter on an
  existing signature (v1.5.0 broke every installed module this way). `ModuleAbiTest`
  covers only part of this: the `ExtensionOption` constructors, seven `ModuleExtension` members and
  the legacy `ProcessorExtension` name. Check any other change by hand, `ViewExtension` included.
  The package stays `flow.extension.*` for compatibility.
- **`flow-module-host`**: the worker process (plain Java: `ModuleWorker`, `Wire`). **Each module
  runs in its own JVM.** Its classpath has the contract, the Kotlin runtime, that module's jars, and
  the app's own third-party library jars (`ModuleProcess.uiJars()`), but not Flow's app code or
  other modules. View modules get Compose this way, and `ai`, `slack` and `telegram` get
  kotlinx-serialization; they declare these `compileOnly`, so removing or upgrading an app
  dependency can break modules. Port data crosses a pipe. The separate process is what makes Stop
  reliable and keeps one module's crash away from the others.
- **`flow-mcp`**: wraps the official MCP Java SDK. `flow.mcp.FlowTools` (in the app) implements
  the tools without knowing about MCP. The in-app AI panel calls the same tools directly.
- **`flow-modules/*`**: first-party modules, one subproject each, using `flow.*` ids. They depend
  on `flow-module-api` with `compileOnly` and register through
  `META-INF/services/flow.extension.ModuleExtension` (or `ViewExtension` for result views).
  `pki-common/` and `otp-common/` are shared source dirs, not subprojects: modules pull them in
  with `srcDir`. None of them ship with the app; users install them from the registry.

Key flows across files:

- **Execution engine**: `flow/src/commonMain/kotlin/flow/engine/Engine.kt` is UI-independent and
  shared by the canvas run, the CLI and MCP's `run_flow`. Independent branches run concurrently,
  so modules must be stateless. A failing node stops only its own downstream branch. A value that
  feeds more than one node is copied for each consumer. `comp:` nodes (saved flows used as
  components) expand recursively.
- **State**: `core/Workspace.kt` holds the top-level state. `core/EditorState.kt` handles history,
  wiring and simulation. `model/Model.kt` defines Node, Edge and FlowFile. `model/Registry*.kt`
  covers installed vs available modules and update detection.
- **Install layout**: `~/.flow/modules/<id>/`, one isolated folder per module. A folder with
  `component.json` is a component, not a module. Flows live in whatever folder the user opens, not
  in `~/.flow`.

## Adding or changing a module

- Add it to `settings.gradle.kts`, to the `jvmTest` dependencies in `flow/build.gradle.kts` (tests
  compile against modules directly), and to `flow-modules/registry.json`.
- `registry.json` is hand-maintained. The release build fails if its `file` entries don't match the
  jars that were built.
- When behaviour changes, bump the version in **both** the module's `override val version` and its
  `registry.json` entry. Otherwise no update is offered to users.
- Categories are `crypto`, `pki`, `ai`, `messaging` and `other` (`CATEGORIES` in
  `model/RegistryModel.kt`). A test keeps the module's category and
  the registry's category in step.

## Tests

Tests live in `flow/src/jvmTest`. Each case is named after a defect a user actually saw. Engine
fixtures are real `.flow` files in `flow/src/jvmTest/resources/flows/`, one per scenario. Files
named `*Probe.kt` / `DocShots.kt` are rendering and inspection helpers (view tests start real JVMs
and load Skiko), not ordinary assertions.

## Packaging and release

- Releases are cut by pushing: `main` builds a `nightly` prerelease, and a `v*` tag builds a real
  release. CI runs on a self-hosted macOS runner and uses JetBrains Runtime on purpose (Main.kt's
  custom title bar only works on JBR). Use the `release` / `release-local` skills in
  `.claude/skills/`.
- The jpackage runtime includes only the JDK modules listed in `nativeDistributions { modules(...) }`.
  If new code uses a JDK module that isn't listed, the `.dmg` fails at startup while `:flow:run`
  works fine.
- `restoreRuntimeLauncher` puts `bin/java` back into the packaged runtime. Module workers and the
  MCP server need it. If you change packaging, test an installed build.
- The JDK version (25) is declared in several places that must move together: `val jdk` in
  `flow/build.gradle.kts`, `jvmToolchain(25)` in every other subproject's build file (all modules
  included), `gradle/gradle-daemon-jvm.properties`, `java-version` in
  `.github/workflows/build.yml`, and `NEED` in `flow/mcpb/flow-mcp`.
- `multiplatform-markdown-renderer` must move together with the Compose version. When they drift
  apart, it compiles and then crashes at runtime.
