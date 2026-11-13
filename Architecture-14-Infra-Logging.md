# 14. Infra: Logging & Observability

The `src/infra/logging/` module is Aurelia's logging and observability layer. It
covers four distinct concerns that happen to share a directory:

1. **Process-wide tracing** for the CLI binary (`cli.rs`): `stderr`-bound,
   verbosity-tunable `tracing` setup, plus the daemon's per-request **output relay**
   (`relay.rs`).
2. **Per-launch session directories** (`session.rs`): a unique on-disk folder
   per game launch holding all artifacts (events, summary, effective env,
   command, stdout/stderr logs).
3. **Structured event logging** (`event_log.rs`): append-only JSONL event
   stream scoped to a session.
4. **Log post-processing** (`wine_capture.rs`, `debug_utils.rs`): scanning the
   captured Wine/Proton log text for startup milestones, graphics-stack
   evidence, and Steam failures, plus CLI pretty-printers for stored artifacts.

A cross-cutting **secret-redaction** helper lives in the module root and is
shared by every writer so no secret can reach disk through any path.

---

## Module layout

| File | Role |
| --- | --- |
| `src/infra/mod.rs` | Declares `infra::runners` and `infra::logging`. |
| `src/infra/logging/mod.rs` | Re-exports all submodules (`pub use ...::*`). Defines `SENSITIVE_KEY_FRAGMENTS` and `redact_sensitive`. |
| `src/infra/logging/cli.rs` | Global `tracing_subscriber` init for the `aurelia` binary (`init_cli_logging`) and the daemon (`init_daemon_logging`), plus the `-v` → `EnvFilter` mapping. |
| `src/infra/logging/relay.rs` | Per-request output relay for daemon-forwarded commands: task-local `Relay`, child stdio piping (`child_stdio`, `attach`), and the `[daemon]` watch. |
| `src/infra/logging/session.rs` | `LaunchSession`, `LaunchSessionId`, artifact path helpers and writers, the `Launch*` data models, env-sanity checks. |
| `src/infra/logging/event_log.rs` | `EventLogger`, `LogEvent`, `LogLevel`: JSONL event stream. |
| `src/infra/logging/wine_capture.rs` | `StartupMilestone`, `detect_startup_milestone`, `classify_graphics_evidence`: analyzes captured runner log text. |
| `src/infra/logging/debug_utils.rs` | Loaders + pretty-printers for stored summary/effective-env artifacts. |
| `src/infra/logging/tests.rs` | Unit tests for IDs, paths, append, redaction, classification, sanity checks. |

Note the slight misnomer: re-export flattening (`mod.rs:7-11`) means
`classify_graphics_evidence` and friends are reachable as
`crate::infra::logging::classify_graphics_evidence`, even though the function is
declared in `wine_capture.rs`.

---

## 1. CLI tracing setup: `cli.rs`

`init_cli_logging(verbosity: u8)` (`cli.rs:26`) configures the global
`tracing_subscriber::fmt` subscriber once at startup:

- **Writes to `stderr`** (`cli.rs:30`) so `stdout` stays clean for `--json`
  output.
  The library crate sets `#![warn(clippy::print_stdout)]` (`src/lib.rs`), so library
  code such as the Proton runner reports progress through `tracing` instead of
  `println!` and never writes into `--json` stdout.
- ANSI colour only when `stderr` is an interactive terminal (`cli.rs:33`).
- Target names shown only at `-vv` or higher (`cli.rs:34`).

Verbosity resolution (`resolve_filter`, `cli.rs:40`) checks env vars first,
then falls back to a `-v`-derived directive set:

| Source | Precedence | Effect |
| --- | --- | --- |
| `AURELIA_LOG` | highest | Full manual `EnvFilter` (`cli.rs:43`) |
| `RUST_LOG` | next | Conventional fallback (`cli.rs:44`) |
| `-v` count | lowest | `default_directives(verbosity)` (`cli.rs:188`) |

`default_directives` keeps the default quiet (warnings and errors only, so
progress chatter like session restore and cloud sync stays behind `-v`) and
progressively unmutes the chatty Steam networking crates. The original motivation
is that a flat `info` setup hid `steam-vent` `debug` logs, making a stalled Steam
RPC look like a silent hang:

| `-v` count | Directive |
| --- | --- |
| `0` | `warn` |
| `1` | `debug,steam_vent=info,steam_vent_proto=info` |
| `2` | `debug,steam_vent=debug,steam_vent_proto=debug` |
| `3+` | `trace,steam_vent=debug` |

`steam_vent` stays capped at `debug` even at `-vvv`, because its `trace` output can
dump tokens.

This subscriber is the *process-wide* logger. It is unrelated to per-launch
files, which are written directly to disk by the session/event writers below.

### Daemon logging and the output relay: `relay.rs`

A command forwarded to the [session daemon](Architecture-13-Daemon) runs inside the
daemon process, whose own stdio goes nowhere useful. Without a relay, the requester
would see neither the command's tracing events (logged at the *daemon's*
verbosity) nor a launched game's output (inherited from the daemon). Issue #34.

- **`init_daemon_logging(verbosity)`** replaces `init_cli_logging` for a bare
  `aurelia daemon`. It installs the daemon's own `stderr` layer plus two sets of
  layers, one per verbosity level `0..=3` (`MAX_VERBOSITY`):
  - **relay layers** (`RelayScope::Request`): pass an event only when it fires
    inside a request whose requester's `-v` count (capped at 3) equals the
    layer's level, and that level's `default_directives` enable it. Output is
    plain text (no ANSI) written via `RelayWriter` to the request's stderr.
  - **daemon-watch layers** (`RelayScope::Daemon`): pass events raised *outside*
    any request (reconnects, liveness, heartbeats) when some watcher wants that
    level. `DaemonWatchWriter` sends them to watchers, prefixed `[daemon] `.
  `RelayFilter::max_level_hint` returns `None` so the per-task decision is never
  cached away by callsite interest.
- **Per request** (`server.rs`): the daemon parses the requester's argv for its
  `-v` count, builds a `Relay` whose sink feeds the request's captured-output
  channel (holding only a *weak* sender, so a game outliving the request can't
  keep the connection open), and runs the command inside `relay::scoped`. The
  relay is a `tokio::task_local!`, so events from tasks the command spawns with
  `tokio::spawn` (e.g. hyper/h2 connection tasks) are not relayed.
- **`watch_daemon`**: a verbose `play` (`-v` or more) also subscribes to the
  daemon's own output for the request's lifetime (`DaemonWatch` guard). Direct
  `stdout`/`stderr` writes the daemon makes outside a request are broadcast to
  watchers too (`broadcast_daemon_output`, called from `core/output.rs`).
- **Child processes**: launchers set a game's stdio with `child_stdio()` and
  wrap the spawned child with `attach()`. Below `-v` the output is discarded
  (`Stdio::null`). With `-v` it is piped and pumped by plain threads into the
  relay (inside a daemon request) or inherited (local run, `LOCAL_VERBOSITY`).
  The pump threads drain to EOF even after the request ends, so a game is never
  blocked or SIGPIPE'd on a full pipe. Where a launcher writes the output to a
  file instead (native session `stdout.log`/`stderr.log`, Proton's
  `WINE_LOG_OUTPUT`), the file wins and nothing is relayed.

---

## 2. Per-launch sessions: `session.rs`

A `LaunchSession` is the on-disk home for everything produced by a single game
launch. It is the hub that `event_log.rs`, the launch pipeline, and the runner
all write into.

### Identity & directory

- `LaunchSessionId` (`session.rs:7`): a newtype wrapping
  `"{unix_millis}-{rand:08x}"` (`session.rs:11-18`). Tested for uniqueness
  across 100 generations (`tests.rs:8-15`).
- `LaunchSession::new(base_log_dir)` (`session.rs:157`) creates the id and sets
  `log_dir = base_log_dir/<id>` (`session.rs:160`). The directory is created
  lazily on first write, not in `new`.

### Artifact path helpers

All under `session.log_dir`:

| Method | File | Written by |
| --- | --- | --- |
| `event_log_path()` `:169` | `events.jsonl` | `EventLogger` |
| `summary_path()` `:173` | `summary.json` | `write_summary` |
| `effective_env_path()` `:177` | `effective_env.json` | `write_effective_env` |
| `effective_env_txt_path()` `:181` | `effective_env.txt` | `write_effective_env_txt` |
| `command_path()` `:185` | `command.txt` | `write_command_artifact` |
| `preflight_report_path()` `:189` | `preflight_report.json` | `write_preflight_report` |
| `stdout_path()` `:193` | `stdout.log` | (intended runner stdout sink) |
| `stderr_path()` `:197` | `stderr.log` | runner stderr sink / log scanner default |
| (none) `:250` | `dll_resolution.json` | `write_dll_resolution_artifact` |
| (none) `:254` | `effective_launch_config.json` | `write_effective_launch_config` |

### Writers

`write_json_artifact<T>` (`session.rs:203`) is the shared helper: it
`create_dir_all(log_dir)`, pretty-serializes, and writes. Every JSON writer
delegates to it.

Two writers redact before writing:

- `write_effective_env` (`session.rs:214`) clones, then runs
  `redact_environment` over `env_vars` before serializing.
- `write_effective_env_txt` (`session.rs:220`) redacts, sorts, and emits
  `KEY=VALUE` lines.

`write_command_artifact` (`session.rs:234`) takes a
`crate::infra::runners::CommandSpec` and writes a human-readable
`Program/Args/CWD` dump.

### Launch data models (consumed across modules)

`session.rs` also defines the serializable structs that flow between the launch
pipeline and the stored artifacts:

- `LaunchSummary` (`session.rs:27`): result, failing stage, per-stage
  durations, warnings, `GraphicsStackInfo`, and embedded `LaunchVerification`.
  References `crate::launch::pipeline::{CompatibilityWarning, GraphicsStackInfo}`.
- `LaunchVerification` (`session.rs:46`): a large evidence record populated by
  the pipeline's post-spawn scan: `status`, `exit_code`, `log_growth_observed`,
  `last_successful_startup_milestone`, `log_head`, `log_tail`, Steam runtime
  fields, prefix fields, etc.
- `LaunchResult` enum (`session.rs:83`): `Success | Failure | Degraded | Uncertain`.
- `EffectiveEnv` (`session.rs:91`), `EffectiveLaunchConfig` (`session.rs:100`)
  and its sub-structs: snapshots of the resolved launch configuration.

### Environment sanity checks

`check_environment_sanity` (`session.rs:276`) is a heuristic pre-launch linter
that compares the resolved env vars against the user's graphics policy and emits
`CompatibilityWarning`s (built via the `sanity_warning` helper, `session.rs:264`).
It catches: unexpected D3D native overrides in baseline mode
(`SANITY_UNEXPECTED_OVERRIDE`), DXVK/VKD3D enabled without overrides or
diagnostics, and Proton runners missing `STEAM_COMPAT_DATA_PATH`
(`SANITY_MISSING_PROTON_DATA_PATH`). Covered by `tests.rs:117-155`.

---

## 3. Structured events: `event_log.rs`

`EventLogger` (`event_log.rs:29`) is created from a `LaunchSession`
(`EventLogger::new`, `event_log.rs:34`) and writes append-only JSON Lines to
`session.event_log_path()` (`events.jsonl`).

- `LogEvent` (`event_log.rs:18`): `timestamp` (unix secs), `level`,
  `event_type`, `message`, optional `stage`, and a `metadata: HashMap`.
- `LogLevel` (`event_log.rs:10`): `Debug | Info | Warn | Error`.
- `log(...)` (`event_log.rs:40`) builds the event, **redacts metadata via
  `super::redact_sensitive`** (`event_log.rs:47`), opens the file
  `create+append`, and writes one serialized line. Convenience wrappers
  `info` (`:60`) and `error` (`:64`).

Append + redaction behaviour is tested in `tests.rs:29-70`.

---

## 4a. Log post-processing: `wine_capture.rs` (IMPORTANT)

Despite the filename, `wine_capture.rs` does **not** itself spawn processes or
pipe file descriptors. It is the **analysis half** of capture: pure functions
that classify already-captured Wine/Proton log *text*. The actual byte capture
happens in the runner (see Launch-relevant notes below). The pipeline reads the
captured file and feeds each line through these functions.

### `StartupMilestone` (`wine_capture.rs:1`)

An ordered enum (`None=0` … `RunningState=5`) marking how far a launch
progressed: `InitialProcessBootstrap`, `SteamBootstrapInitialized`,
`GameLocalDllsLoaded`, `GraphicsRendererInitStarted`, `RunningState`.
`Ord`-derived so the pipeline can track the *maximum* milestone reached.

`detect_startup_milestone(log_line)` (`wine_capture.rs:25`) lowercases a line
and pattern-matches it to a milestone, e.g. `wine_init`/`ntdll:ldrload_dll` →
bootstrap, `steamapi_init` → Steam bootstrap, game-specific DLL families
(PhysX/GFSDK/SDL2/4A) → game DLLs loaded, `dxvk: v`, `vkd3d-proton: v`,
`wined3d: v` → renderer init, `initialization complete` → running.

### `classify_graphics_evidence(log_line)` (`wine_capture.rs:69`)

Returns a human-readable evidence string for interesting lines and `None` for
noise. It:

- **Filters Wine bootstrap noise** first (`find_builtin_dll`, `winemac.drv`,
  `winecoreaudio.drv`, `xinput`, `libegl`) (`wine_capture.rs:73-80`).
- Detects the active graphics backend: **DXVK**, **VKD3D-Proton**, **VKD3D**,
  or **WineD3D fallback** (`:82-105`).
- Detects DLL load/dependency failures, including PhysX-specific
  (`:107-120`).
- Detects Steam-client failures: missing `steam.exe`, `SteamAPI_Init`
  failures, ownership validation failures, interface-before-init violations
  (`:122-147`).
- Classifies the **Steam client artifact** source as `local`, `windows`, or
  `host` by which `steam_api*.dll` / `steamclient*.dll` / `lsteamclient`
  variant loaded (`:149-162`).

Classification of DXVK/VKD3D/WineD3D lines is tested in `tests.rs:100-115`.

---

## 4b. CLI / debug helpers: `debug_utils.rs`

Loaders and pretty-printers for stored artifacts (used by debug/inspection
commands):

- `load_launch_summary(log_dir)` (`debug_utils.rs:5`): reads
  `<log_dir>/summary.json`.
- `load_effective_env(log_dir)` (`debug_utils.rs:12`): reads
  `<log_dir>/effective_env.json`.
- `print_launch_summary(summary)` (`debug_utils.rs:19`): prints session id,
  app, result, failing stage, total + per-stage durations (sorted slowest
  first), and warnings.
- `print_effective_env(env)` (`debug_utils.rs:43`): prints runner, DLL
  overrides, and sorted env vars.

These are pure read/format helpers. They do not redact, because they read from
already-redacted on-disk artifacts.

---

## 5. Secret redaction (module root): `mod.rs`

`SENSITIVE_KEY_FRAGMENTS` (`mod.rs:19`) is the single source of truth for
secret-bearing key fragments (`TOKEN`, `PASSWORD`, `SECRET`, `STEAM_TOKEN`,
`REFRESH_TOKEN`, `SESSION_TOKEN`, …).

`redact_sensitive(map)` (`mod.rs:30`) upper-cases each key and replaces the
value with `[REDACTED]` if the key contains any fragment. It is the **shared
chokepoint** so env redaction and event-metadata redaction cannot drift:

- `session.rs:258` `redact_environment` → `super::redact_sensitive` (used by
  both effective-env writers).
- `event_log.rs:47` event metadata.

Redaction round-trips are verified in `tests.rs:52-98`.

---

## 6. Cross-module interactions

```
                 init_cli_logging (cli.rs)  ──►  process-wide tracing → stderr
                                                  (steam_vent, aurelia, …)

LaunchSession::new (session.rs)
   │  log_dir = base/<id>
   ├─► EventLogger::new (event_log.rs) ──► events.jsonl   [redact_sensitive]
   ├─► write_effective_env / _txt       ──► effective_env.* [redact_environment]
   ├─► write_command_artifact           ──► command.txt
   ├─► write_summary                    ──► summary.json (LaunchSummary + LaunchVerification)
   └─► stdout_path()/stderr_path()      ──► stdout.log / stderr.log  (runner output sink)

launch pipeline (src/launch/pipeline.rs)
   scan_logs_for_graphics_evidence (pipeline.rs:753)
       reads captured log file (WINE_LOG_OUTPUT or session.stderr_path())
       ├─ detect_startup_milestone   (wine_capture.rs)  → verification.last_successful_startup_milestone
       ├─ classify_graphics_evidence (wine_capture.rs)  → graphics_stack_evidence
       └─ log_head/log_tail/log_growth_observed         → LaunchVerification
```

Key external touch-points:

- `src/launch/pipeline.rs:757` reads `WINE_LOG_OUTPUT` from the `CommandSpec`
  env, falling back to `session.stderr_path()` (`pipeline.rs:759`).
- `src/launch/pipeline.rs:851` / `:857` call the `wine_capture` analyzers.
- `src/launch/stages/spawn_process.rs:12-19` logs a `process_spawn_attempt`
  event (with env metadata) via the session's `EventLogger`.
- `src/steam_client/process.rs` also consumes `StartupMilestone` and
  `detect_startup_milestone` for background-Steam startup detection.

---

## Launch-relevant notes: where runner output is actually captured

This is the part that matters for a game launch (and for any future `umu-run`
integration).

**Where the bytes are written.** The `wine_capture.rs` filename is misleading:
the actual stdout/stderr capture is done by the **runner**, not by this module.
For the Wine-TkG runner:

- `build_environment` sets `WINE_LOG_OUTPUT` to
  `<config_dir>/logs/wine_<app_id>.log` (`src/infra/runners/wine_tkg.rs:725-729`).
- `launch` reads that env var and redirects the child's **stderr to that file**
  (`File::create` → `cmd.stderr(log_file)`), while **stdout is inherited**
  (`src/infra/runners/wine_tkg.rs:780-792`). Wine/DXVK/VKD3D diagnostics go to
  stderr, so the renderer evidence the pipeline needs lands in that file.
- Other runners differ: `luxtorpeda.rs:133-134` inherits both streams (no file
  capture).

**Where the bytes are read.** `scan_logs_for_graphics_evidence`
(`src/launch/pipeline.rs:753`) opens the `WINE_LOG_OUTPUT` path
(falling back to `session.stderr_path()` → `<session>/stderr.log`), retries a
few times while the process is still running to allow the file to grow
(`pipeline.rs:766-800`), records `log_growth_observed`, captures
`log_head`/`log_tail`, and runs every line through `detect_startup_milestone`
and `classify_graphics_evidence`.

**`session.stdout_path()` / `stderr_path()`** (`session.rs:193`, `:197`) define
the canonical per-session sink filenames and are the fallback the scanner uses,
but in the current Wine-TkG path the log lands at the `WINE_LOG_OUTPUT`
location rather than inside the session directory.

**umu / `umu-run` output.** There is **no umu runner in the current source**:
the apparent `umu` grep hits in `src/steam_client/{install,launch}.rs` and
`src/main.rs` are substrings of words like "acc**umu**late" / "c**umu**lative",
not references to the umu launcher. So today nothing captures `umu-run`'s own
output. To integrate umu correctly, its child should funnel through the **same
capture contract** the Wine-TkG runner uses:

1. In the umu runner's environment, set `WINE_LOG_OUTPUT` (or write to the
   session's `stderr_path()`), and redirect the `umu-run` child's stderr (and
   ideally stdout) into that file rather than inheriting it.
2. Because umu wraps Proton, its stderr already carries the Wine/Proton/DXVK
   diagnostics the pipeline scanner recognizes. Once it lands in the scanned
   file, `detect_startup_milestone` and `classify_graphics_evidence` work on it
   unchanged.
3. Ensure any tokens umu prints (Steam compat env, auth) pass through
   `redact_sensitive` if they are ever written to event metadata or the
   effective-env artifacts.

In short: the analysis layer (`wine_capture.rs`) is runner-agnostic. The missing
piece for umu is wiring `umu-run`'s stderr into the same `WINE_LOG_OUTPUT` or
session-log file that the pipeline already scans.
