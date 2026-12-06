# 13. The Background Session Daemon

The `daemon` subsystem (`src/app/daemon/`, part of the binary-only `src/app/` tree) is a **shared-session server**: one long-lived
`aurelia daemon` process holds a single authenticated Steam connection, and every other
`aurelia <cmd>` invocation transparently forwards itself to that daemon and runs against
the shared session. This document covers why it exists, the client/server architecture,
the wire protocol, the lifecycle, and how it interacts with launching games.

| File | Role |
| --- | --- |
| `src/app/daemon/mod.rs` | Process-global `DaemonState`, shared-session restore/liveness, roster cache, status/reconnect helpers |
| `src/app/daemon/server.rs` | The server: accepts forwarded commands, routes stdio, runs them against the shared session |
| `src/app/daemon/client.rs` | The thin client: forwards this invocation to a running daemon (auto-spawning one), relays stdio + exit code |
| `src/app/daemon/proto.rs` | The framed wire protocol multiplexing stdin/stdout/stderr/exit over one socket |
| `src/app/daemon/transport.rs` | Cross-platform local IPC endpoint (Unix domain socket / Windows named pipe) |

The unit tests sit next to these files in `src/app/daemon/tests/` (session restore),
`src/app/daemon/client/tests/` (version check) and `src/app/daemon/transport/tests/`
(endpoint naming and lockdown); the idle-timeout tests are inline in `server.rs`
(`mod idle_tests`).

---

## 1. Purpose & Role

The per-invocation CLI re-authenticates with Steam on **every** command. Steam throttles
repeated logons (the `invalid credentials` / `RateLimitExceeded` churn), so a naive
"log on per command" model quickly gets the whole machine rate-limited
(`src/app/daemon/mod.rs:3-7`).

The daemon solves this by holding **one** authenticated `SteamClient` for its whole
lifetime. Every other `aurelia` command forwards itself to the daemon and executes on its
behalf, so the machine logs on **once per daemon lifetime** rather than once per command.

Concretely, the daemon provides:

- **Session reuse**: a single live Steam connection shared by all commands
  (`shared_restored_client`, `src/app/daemon/mod.rs:485`).
- **Background friends roster**: one watcher task fills a shared roster cache from Steam
  broadcasts (`spawn_watcher`, `src/app/daemon/mod.rs:340`, served by `shared_roster`,
  `src/app/daemon/mod.rs:503`).
- **Long-running work that survives the client**: installs and game launches run *inside*
  the daemon process, so a quick CLI invocation can kick them off and a later, separate
  invocation can list/pause/stop them. `install list`, `install pause` and `install stop`
  (`src/app/commands/install/control.rs`) read a process-global `active_installs()` registry. Because
  installs run in the daemon, that registry lives in the daemon and is visible to every
  forwarded call. Unfinished installs are also kept on disk in the install backlog
  (`aurelia::library::backlog`, `install_backlog.json`), which outlives the daemon.

`AURELIA_NO_DAEMON` (env var) opts an invocation out of all of this and forces local
execution (`src/app/run.rs:177`).

---

## 2. Architecture

### 2.1 Client / server model

```
 aurelia play 730                         aurelia daemon  (long-lived server)
 ┌───────────────────────┐                ┌──────────────────────────────────┐
 │ async_main             │   socket/pipe │ run_server (accept loop)          │
 │  must_run_locally? no  │ ────────────► │  handle(stream):                  │
 │  client::try_forward   │   framed proto│   read_header → run_argv(argv)    │
 │   send HEADER(argv)    │ ◄──────────── │   stdout/stderr → C_STDOUT/STDERR │
 │   relay STDOUT/STDERR  │               │   shared SteamClient (1 logon)    │
 │   read C_EXIT → exit() │               │   send C_EXIT(code)               │
 └───────────────────────┘                └──────────────────────────────────┘
```

A normal invocation is a **thin client**. It connects to (or spawns) the daemon, sends its
own `argv`, streams stdin in, relays the daemon's stdout/stderr back to the user's
terminal, and exits with the code the daemon reports. The daemon parses that `argv` with
`Cli::try_parse_from` and runs the *same* command code path it would run locally. The only
difference is that `restored_client()` hands it the shared connection instead of a fresh
logon.

The split between "client" and "server" is just whether `DAEMON` (a process-global
`OnceLock<DaemonState>`) is initialized: `in_daemon()` returns `true` only in the daemon
process (`src/app/daemon/mod.rs:142`, `src/app/daemon/mod.rs:245`).

### 2.2 Transport (`transport.rs`)

The transport is a **local IPC endpoint**, platform-specific but presented through a uniform
`Listener` / `connect()` API. Both stream types implement `AsyncRead + AsyncWrite`, so
server and client code stay generic over the concrete type.

| Platform | Endpoint type | Default path | Code |
| --- | --- | --- | --- |
| Unix | Unix domain socket | `$XDG_RUNTIME_DIR/aurelia-<uid>.sock` (an absolute `XDG_RUNTIME_DIR` only; else `<temp dir>/aurelia-<uid>/aurelia-<uid>.sock`) | `src/app/daemon/transport.rs:78-207` |
| Windows | Named pipe | `\\.\pipe\aurelia-<USERNAME>` | `src/app/daemon/transport.rs:210-288` |

- The endpoint can be overridden with `AURELIA_DAEMON_SOCKET` (set by the `--socket` flag,
  see `src/app/run.rs:156-164`), letting a driver isolate its own daemon
  (`src/app/daemon/transport.rs:96-101`, `src/app/daemon/transport.rs:217-226`).
- Daemons are kept separate per config directory. When `AURELIA_CONFIG_DIR` points
  somewhere other than the default `~/.config/Aurelia` (compared after canonicalizing),
  `config_dir_tag` adds a short hash of that path to the default name:
  `aurelia-<uid>-<tag>.sock` on Unix (`unix_endpoint_for`), `\\.\pipe\aurelia-<USERNAME>-<tag>`
  on Windows. The tag is `stable_logon_id` of the canonical path as 8 hex digits
  (`config_tag_for`, `src/app/daemon/transport.rs:28`). An explicit `AURELIA_DAEMON_SOCKET`
  is used as-is (`src/app/daemon/transport.rs:13-58`).
- On Unix the endpoint is locked down to the current user:
  - Unless `AURELIA_DAEMON_SOCKET` is set, `bind()` first runs `ensure_private_dir` on the
    socket's directory: it creates it `0700`, refuses one that is not a directory owned by
    this uid, and resets one with group/other write bits to `0700`
    (`src/app/daemon/transport.rs:115-137`).
  - `bind()` removes a stale socket file from a crashed previous run, but only if it is a
    socket owned by this user. Anything else at that path is an error
    (`src/app/daemon/transport.rs:169-178`). The new socket is `chmod`ed to `0600`.
  - The listener checks each connection's peer credentials (`peer_cred`) and drops one
    from another uid with a warning (`src/app/daemon/transport.rs:184-195`).
  - `connect()` first checks `location_trusted()`: the socket's directory must be private
    (owned by this uid, not group/other-writable; skipped for a custom
    `AURELIA_DAEMON_SOCKET`) and an existing socket file must be owned by this uid.
    Otherwise it fails with `PermissionDenied`, so a client never talks to (or sends its
    stdin to) a socket planted by another user (`src/app/daemon/transport.rs:140-148`,
    `:198-206`).
  - `remove_endpoint()` deletes the socket file on shutdown, again only if it is our own
    socket. The daemon's version marker (`version_marker_path`, `<socket>.info`) sits next
    to the socket.
- On Windows, the listener uses `first_pipe_instance(true)` and, on each accept, swaps in a
  fresh pipe instance for the next client (`src/app/daemon/transport.rs:258-272`). `connect()`
  retries on `ERROR_PIPE_BUSY` (231) (`src/app/daemon/transport.rs:275-286`).

### 2.3 Wire protocol (`proto.rs`)

A tiny framed protocol multiplexes stdin/stdout/stderr/exit over the single socket. Each
frame is `[u8 channel][u32 BE length][payload]` (`src/app/daemon/proto.rs:1-6`). `read_frame`
returns `Ok(None)` on clean EOF and rejects any length above `MAX_FRAME_LEN` (64 MiB) to
stop a malformed prefix from triggering a huge allocation
(`src/app/daemon/proto.rs:13`, `src/app/daemon/proto.rs:46`).

| Constant | Value | Direction | Meaning |
| --- | --- | --- | --- |
| `C_HEADER` | `0x01` | client → daemon | First frame: JSON `{ argv, config_dir, cwd }` ([`Header`](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/mod.rs#L37-L45)) |
| `C_STDIN` | `0x02` | client → daemon | A chunk of the client's stdin |
| `C_STDIN_EOF` | `0x03` | client → daemon | Client's stdin reached EOF |
| `C_STDOUT` | `0x11` | daemon → client | A chunk of the command's stdout |
| `C_STDERR` | `0x12` | daemon → client | A chunk of the command's stderr |
| `C_EXIT` | `0x13` | daemon → client | Final frame: 4-byte BE process exit code |

The protocol carries **no request/response message types beyond stdio multiplexing**:
the "request" *is* the command's argv, and the daemon runs the real CLI command behind it.
Defined in `proto.rs`: `write_frame`/`read_frame` do the frame I/O
(`src/app/daemon/proto.rs:25`, `src/app/daemon/proto.rs:46`), with `split_shared` and
`send_frame` as helpers for a writer shared between tasks.

<a id="header"></a>
```rust
// src/app/daemon/mod.rs:37
struct Header {
    argv: Vec<String>,           // argv[0] is the program name, so the daemon can Cli::try_parse_from it
    config_dir: Option<PathBuf>, // client's canonical config dir (omitted by old clients)
    cwd: Option<PathBuf>,        // client's working directory (omitted by old clients)
}
```

`config_dir` lets the daemon refuse a client that uses a different config directory
(see §3.2). `cwd` lets relative path arguments resolve against the client's directory
rather than the daemon's (see §3.2).

### 2.4 Auto-forwarding: which commands forward vs. run locally

`async_main` decides per-invocation (`src/app/run.rs:123-194`):

1. Bare `aurelia daemon` (no sub-action) **becomes** the server, never forwarding
   (`src/app/run.rs:155-170`).
2. `must_run_locally(&cli)` (`src/app/run.rs:61-121`) returns `true` for commands that must
   run in *this* process:
   - **Interactive `login`** (default credential prompt, `--qr`, `--code`/`--pin`, *not*
     `--json`): it masks the password via `rpassword`, which needs the real tty. Forwarding
     it would run `rpassword` inside the daemon (no tty), echoing the password in clear text.
     The daemon picks up the new token from `session.json`'s mtime on the next command.
   - `kill` and `daemon stop`/`daemon list`: these manage local OS processes and must not
     forward to (or auto-spawn) the very daemon they may be about to terminate.
   - `login --web-token` (only writes the session file, and the token may come from the
     `AURELIA_WEB_TOKEN` env var, which an already-running daemon would not see).
   - `steam-wine install|repair|uninstall|login|stop`: they start the Windows Steam GUI
     under Wine and need the caller's live display environment.
   - `duplicates` (a local appmanifest scan) and `capabilities` (describes this binary).
   - `login --health` / `login --reconnect` / `login --json` are **not** interactive and
     still forward (they are daemon-oriented).
3. Otherwise (and unless `AURELIA_NO_DAEMON` is set), `daemon::client::try_forward()` runs
   and returns a `Forwarded` value: `Done(code)` → forwarded, `std::process::exit(code)`.
   `OutputClosed` → the local stdout/stderr broke mid-relay (the parent is gone), exit 0.
   `Unavailable` → no daemon could be reached or spawned, fall through to local
   execution. A forwarding error is logged and also falls through (`src/app/run.rs:174-190`).

### 2.5 Lifecycle: start / stop / list / upgrade

- **Start (explicit):** `aurelia daemon` → `run_server()` (`src/app/daemon/server.rs:134`). It
  first checks whether a daemon is already listening and exits cleanly if so (so the
  auto-spawn race is safe). It binds **before** the initial session restore, so it is
  reachable immediately. The (possibly slow/failing) logon runs in the background and only
  blocks the first command that needs auth (`src/app/daemon/server.rs:134-199`).
- **Start (implicit/auto-spawn):** the client spawns one on demand (see §4).
- **List:** `aurelia daemon list` → `cmd_daemon_list` (`src/app/commands/launch.rs:989`)
  enumerates processes via `proc_admin::find_aurelia_processes(is_daemon_argv)` filtered by
  `is_daemon` (`is_daemon_argv`, `src/app/daemon/mod.rs:234`, a clap parse of the process's
  argv, see
  [15](Architecture-15-Utils-and-Misc#proc_adminrs-aurelia-process-administration)).
- **Stop:** `aurelia daemon stop [pid]` → `cmd_daemon_stop` (`src/app/commands/launch.rs:961`)
  kills the matching daemon PID(s). `aurelia kill` (`cmd_kill`, `:941`) stops all aurelia
  processes including the daemon.
- **Self-restart on upgrade:** `watch_for_upgrade` polls the daemon's own binary `(mtime,
  len)` every 5 s; when it changes (an `aurelia` upgrade) the daemon exits **once idle**
  (`INFLIGHT == 0`) so the next forwarded command auto-spawns a daemon running the new code,
  rather than serving stale code that might reject a newly added subcommand
  (`src/app/daemon/server.rs:63-76`, `src/app/daemon/server.rs:27-42`).
- **Idle timeout (optional):** `watch_for_idle` always runs (`src/app/daemon/server.rs`).
  Every 30 s it re-reads the timeout via `idle_timeout()`: `AURELIA_DAEMON_IDLE_TIMEOUT`
  when set (unparsable disables it), else `daemon_idle_timeout_mins` from `config.json`
  (`aurelia config daemon-idle-timeout`); `0` means off, so config changes apply to a
  running daemon. With a timeout it checks `busy()`: a request in flight
  (`INFLIGHT > 0`), an entry in `active_installs()`, or a game in the running registry
  (`running::list()`). While busy it refreshes `LAST_ACTIVITY`, as does every
  `InflightGuard` on creation and drop. Once nothing is busy and `LAST_ACTIVITY` is at
  least the timeout old (`idle_expired`), the daemon drains and exits. The next command auto-spawns
  a fresh one.
- **Shutdown:** both watchers exit through `shut_down()` (`src/app/daemon/server.rs:79-83`),
  which deletes the version marker and the socket (`transport::remove_endpoint`) before
  `exit(0)`.

### 2.6 Daemonizing / detaching stdio

The client spawns the daemon **detached** so it outlives the spawning shell (or the Heroic
process that invoked `aurelia`), with all three std streams sent to null
(`spawn_daemon`, `src/app/daemon/client.rs:129-139`):

- **Unix** (`detach`, `src/app/daemon/client.rs:141-146`): `cmd.process_group(0)` puts the daemon
  in a new process group so it survives the parent's exit.
- **Windows** (`detach`, `src/app/daemon/client.rs:148-160`): creation flags
  `DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP`. Crucially, Windows spawns children with
  `bInheritHandles=TRUE`, so a detached child would inherit every inheritable handle the
  parent holds, including the stdout/stderr pipes Heroic handed `aurelia`. The long-lived
  daemon would then keep those pipes open forever and Heroic would never see EOF. To prevent
  this, `clear_std_handle_inheritance` (`src/app/daemon/client.rs:162-181`) calls **`windows-sys`**
  `GetStdHandle` + `SetHandleInformation(handle, HANDLE_FLAG_INHERIT, 0)` on stdin, stdout,
  stderr *before* spawning, clearing the inherit flag so the daemon can't capture them.

---

## 3. `server.rs`: Request Handling & Shared Session

### 3.1 Accept loop

`run_server()` (`src/app/daemon/server.rs:134-199`) binds the endpoint, writes the version
marker (`write_daemon_info`), sets the stable logon ID, spawns its background tasks, then
loops accepting connections and spawning a `handle(stream)` task per connection:

- `tokio::spawn(state.ensure_session())`: establish the shared session in the background,
  then `auto_resume_installs()`: with `config install-resume auto`, resume the backlog's
  `interrupted` entries (`backlog::auto_resumable`, at most `MAX_AUTO_ATTEMPTS` = 3 each,
  counted by `backlog::bump_auto_attempts` before each attempt) through
  `commands::resume_entries`. It runs under an `InflightGuard`, so the upgrade watcher
  doesn't restart the daemon mid-download, and in an `OutputCtx` whose output is discarded
  (no client is attached).
- `tokio::spawn(state.liveness_loop())`: keep it alive (probe + reconnect, see §3.4).
- `tokio::spawn(watch_for_upgrade(...))`: self-restart on binary change.
- `tokio::spawn(watch_for_idle())`: re-reads the idle timeout every 30 s (see §2.5).

### 3.2 Handling one forwarded command (`handle`, `src/app/daemon/server.rs:367-437`)

1. An `InflightGuard` increments `INFLIGHT` for the request's lifetime (so the upgrade
   watcher never restarts mid-request) (`src/app/daemon/server.rs:27-42`, `:372`).
2. `read_header` reads the opening `C_HEADER` frame and parses the whole `Header`
   (`src/app/daemon/server.rs:241-251`). The client's `config_dir` is canonicalized and
   compared with the daemon's own (`config_dir_mismatch`, `src/app/daemon/mod.rs:55`). If both
   are known and differ, the command is not run: `report_refusal`
   (`src/app/daemon/server.rs:254`) prints an error naming both directories (a JSON
   `invalid_input` error line under `--json`) and the request exits with code 2. A header
   without `config_dir` (an older client) is accepted.
3. Two pumps wire stdio over the socket:
   - `spawn_output_pump`: drains the command's captured stdout/stderr (`OutChunk` from an
     `mpsc` channel) into `C_STDOUT`/`C_STDERR` frames (`src/app/daemon/server.rs:270-288`).
   - `spawn_stdin_pump`: reads `C_STDIN`/`C_STDIN_EOF` frames and feeds them to the
     command's stdin (`src/app/daemon/server.rs:296-325`).
4. The command runs via
   `crate::app::output::scoped(ctx, relay::scoped(relay, crate::app::run::run_argv(argv)))`.
   `run_argv` is the **same** entry point local execution uses, and `OutputCtx` routes its
   stdio into the socket. The `OutputCtx` also carries the client's `cwd` from the header,
   so `absolutize_path_args` (`src/app/run.rs:259`) resolves relative path arguments
   (`--library`, `--script`, `cloud sync --path`, `config game --prefix`, a `--proton` path, …) against the
   client's directory via `output::user_path` instead of the daemon's. The `Relay` (built by `output_relay` from the requester's `-v`
   count) sends the command's tracing events and a launched game's piped output to the same
   socket, at the requester's verbosity. A verbose `play` additionally holds a
   `watch_daemon` guard so the daemon's own background events reach it, prefixed
   `[daemon] `. See [Logging: the output relay](Architecture-14-Infra-Logging#daemon-logging-and-the-output-relay-relayrs).
5. `super::maybe_refresh_after(&argv)` (`src/app/daemon/mod.rs:594`, skipped for a refused
   request): if the command was
   `login`/`logout` (and not a read-only `--health`/`--reconnect`), invalidate and
   re-establish the shared session immediately so the next request sees the new/cleared
   token without waiting on a file-mtime tick.
6. Drain output, send the `C_EXIT` frame with the exit code, shut down the write half
   (`src/app/daemon/server.rs:430-436`).

While the command runs, `handle` also watches the stdin pump: it ends only when the
client's connection drops (a clean `C_STDIN_EOF` just closes the command's stdin). If
that happens first, the command future is dropped, so the in-flight command is aborted
instead of running on for a client that is gone (a cancelled QR login stops polling
Steam) (`src/app/daemon/server.rs:416`).

### 3.3 The shared `SteamClient` session

The canonical session lives in `DaemonState`/`Slot` (`src/app/daemon/mod.rs:164-194`):

- `Slot.client: Option<SteamClient>`: the one authenticated client holding the live
  connection.
- `Slot.session_mtime`: the `session.json` mtime the current client/failure reflects, so a
  restore is re-attempted exactly when the token file changes (e.g. after `login`) rather
  than per request.
- `Slot.last_failure`: gates retries to one per `RESTORE_RETRY_BACKOFF` (30 s). A transient
  failure self-heals on a later command, but a persistently bad/throttled token is **not**
  retried fast enough to re-create the logon storm (`src/app/daemon/mod.rs:204-231`).
- `Slot.last_error` (v0.1.37-2): the classified `RestoreFailure` (`ErrorKind`,
  `retry_after`, reason) of the last failed restore. `last_restore_error()` exposes it, and
  `authed_client()` turns it into a typed error, so a forwarded command reports *why* the
  session is unavailable (e.g. `rate_limited`) instead of "not logged in". With no
  `session.json` at all, the slot is cleared and nothing is attempted.
- Since v0.1.38, `ensure_session` re-stats `session.json` **after** a restore, because
  `restore_session` rewrites the file. Recording the pre-restore mtime made every following
  command look like a token change and log on again.

`ensure_session` (`src/app/daemon/mod.rs:273`) restores the session from the stored token
only when needed (`Slot::is_current`), double-checked under the write lock. On success it
also starts the friends watcher. Since v0.2.0 `spawn_watcher` replaces any watcher still
running and clears the roster on every restore, because each restore opens a new connection
and the old watcher would stay tied to the old one. When the watcher returns
`WatcherEnd::LoggedOff`, the daemon calls `drop_session(session_id)`, which invalidates the
slot only if that session is still current, so the next command reconnects. At startup
(`server.rs`) the daemon calls `steam_client::connection::use_stable_logon_id` with its config folder and socket path
(see [03, Logon IDs](Architecture-03-Steam-Client-Core#logon-ids)). `shared_restored_client`
(`src/app/daemon/mod.rs:485`) is the daemon-side replacement for the CLI's `restored_client()`:
it returns a `SteamClient::from_shared(connection)` (a cheap Arc-backed clone over the one
live connection, **no logon**), or an unauthenticated client if no session exists.

### 3.4 Liveness & roster

- `liveness_loop` (`src/app/daemon/mod.rs:441`) probes the shared connection every 60 s
  (`probe_alive`), re-probes after 2 s on failure (to avoid burning a logon on a transient
  hiccup), and only then `invalidate()`s + `ensure_session()`s. steam-vent leaves a
  `Connection` API-usable after the socket dies, so this is the only way a dropped session
  heals without a command failing first.
- The **friends roster** is an `Arc<RwLock<Roster>>` populated asynchronously by the single
  watcher task (`run_friends_watcher`). `shared_roster` (`src/app/daemon/mod.rs:503`) reads and
  sorts it. `invalidate` (`src/app/daemon/mod.rs:419`) tears down the session, aborts the
  watcher, and clears the roster so a reconnect starts fresh.
- The watcher no longer announces presence itself. `shared_roster` first calls
  `announce_and_await_names` (`src/app/daemon/mod.rs:371`), which runs
  `announce_configured_presence` (a no-op while the host Steam client runs, see
  [06](Architecture-06-Steam-Social)). On the session's first announce it then polls the
  roster for up to `ANNOUNCE_NAME_WAIT` (5 s) until every friend has a persona name, so
  the first `friends` call does not print nameless entries.

### 3.5 Background install tracking

Installs run *inside* the daemon as ordinary forwarded commands (`aurelia install <id>` is
not in `must_run_locally`). The in-flight state is held in a process-global
`active_installs()` registry in the daemon (`src/app/commands/common.rs:427`).
`install list`/`install pause`/`install stop` (`cmd_install_list`, `cmd_install_pause`,
`cmd_install_stop`, `src/app/commands/install/control.rs:97`, `:13`, `:8`), themselves
forwarded into the same daemon process, read that
registry, so they observe (and can abort, via an `Arc<AtomicBool>` abort signal) installs
started by *other* CLI invocations.

---

## 4. `client.rs`: How the CLI Talks to the Daemon

`try_forward()` (`src/app/daemon/client.rs:27-33`) is the whole client entry point:

1. `connect_or_spawn()` (`src/app/daemon/client.rs:41`): try `transport::connect()`. If a
   daemon answers, compare its version marker (`read_daemon_info`: version, build id,
   pid) with this binary (`daemon_needs_restart`). A different version or build, or a
   missing marker, makes the client stop that daemon (`restart_daemon`: its pid from the
   marker, else every session daemon) and wait for the socket to go away. If no daemon is
   (still) listening, it returns `None` when `AURELIA_NO_SPAWN` is set (a driver such as
   Heroic manages the daemon itself), else `spawn_daemon()`s a detached `aurelia daemon`
   and polls `transport::connect()` up to `SPAWN_ATTEMPTS` (50) × `SPAWN_WAIT` (100 ms)
   ≈ 5 s. If still nothing, `None` → `Forwarded::Unavailable` → caller runs locally.
2. `forward(stream, argv)` (`src/app/daemon/client.rs:200-271`):
   - Send the `Header { argv, config_dir, cwd }` as a `C_HEADER` frame. `config_dir` is
     this process's canonical config directory (`own_config_dir`), `cwd` its current
     directory.
   - Spawn a task pumping local stdin → `C_STDIN`/`C_STDIN_EOF` frames. It is **aborted**
     once the command exits, so a command that never reads stdin doesn't block on a
     no-EOF interactive stdin (`src/app/daemon/client.rs:216-242`, `:269`).
   - Relay incoming `C_STDOUT`/`C_STDERR` frames to local stdout/stderr (flushing each chunk
     for correct interleaving), until the `C_EXIT` frame yields the exit code
     (`Forwarded::Done`) (`src/app/daemon/client.rs:245-268`). A broken pipe or EOF on the
     local output returns `Forwarded::OutputClosed` instead of an error.

The connection is split into read/write halves with the writer behind an
`Arc<Mutex<_>>` so the header write, the stdin pump, and the relay loop can share it.

---

## 5. Key Message Types & Functions (cross-module map)

| Item | Location | Notes |
| --- | --- | --- |
| `Header { argv, config_dir, cwd }` | `src/app/daemon/mod.rs:37` | The request: the command's full argv, the client's config dir and cwd |
| `own_config_dir()` / `config_dir_mismatch()` | `src/app/daemon/mod.rs:48,55` | Per-config-dir refusal check |
| `DAEMON: OnceLock<DaemonState>` | `src/app/daemon/mod.rs:142` | `Some` only in the daemon process |
| `in_daemon()` | `src/app/daemon/mod.rs:245` | Distinguishes daemon vs. thin client |
| `shared_restored_client()` | `src/app/daemon/mod.rs:485` | Shared-connection client (no logon) |
| `shared_roster()` / `session_status()` / `force_reconnect()` | `src/app/daemon/mod.rs:503,569,575` | Used by `friends`, `login --health`, `login --reconnect` |
| `run_server()` | `src/app/daemon/server.rs:134` (re-exported `src/app/daemon/mod.rs:32`) | Server entry |
| `handle()` | `src/app/daemon/server.rs:367` | One forwarded command |
| `report_refusal()` | `src/app/daemon/server.rs:254` |
| `is_daemon_argv()` | `src/app/daemon/mod.rs:234` | Clap parse of a process's argv: bare `daemon` only; handed to `proc_admin::find_aurelia_processes` | Config-dir mismatch error, exit code 2 |
| `client::try_forward()` | `src/app/daemon/client.rs:27` | Thin-client entry |
| `write_frame` / `read_frame` | `src/app/daemon/proto.rs:25,46` | Protocol I/O |
| `transport::{connect, Listener, endpoint}` | `src/app/daemon/transport.rs:9`, `:290` | IPC endpoint |
| `transport::{config_dir_tag, config_tag_for, unix_endpoint_for, canonical}` | `src/app/daemon/transport.rs:14-58` | Per-config-dir endpoint naming |
| `transport::{location_trusted, remove_endpoint}`, `ensure_private_dir`, `dir_is_private` | `src/app/daemon/transport.rs:73`, `:68`, `:115`, `:109` | Unix endpoint lockdown |
| `idle_timeout()` / `watch_for_idle()` / `busy()` | `src/app/daemon/server.rs:86,109,100` | Idle timeout from env or `daemon_idle_timeout_mins` |
| `client::Forwarded` | `src/app/daemon/client.rs:17` | `Done(code)` / `OutputClosed` / `Unavailable` |
| `C_HEADER…C_EXIT` channel constants | `src/app/daemon/proto.rs:16-22` | Frame channels |

**Cross-module interactions:**

- `src/app/run.rs:155-190` (`async_main`): the dispatch gate that decides whether to become server, forward, or run
  local. `must_run_locally` at `src/app/run.rs:61`.
- `src/app/run.rs:199` (`run_argv`): the daemon's entry into the normal command code path.
- `src/app/run.rs:259` (`absolutize_path_args`): resolves relative path arguments against
  the client's `cwd` from the header (via `output::user_path`).
- `src/app/commands/common.rs:62` (`restored_client`): branches on `in_daemon()` to return the
  shared client.
- `src/app/commands/auth.rs:760` / `:790`: `login --health` / `--reconnect` call
  `daemon::session_status()` / `daemon::force_reconnect()`.
- `src/app/daemon/server.rs:12` uses `crate::app::output::{OutChunk, OutputCtx, Stream}` to capture
  and route the command's stdio over the socket.
- `aurelia::compat::proc_admin::find_aurelia_processes()` (`src/app/commands/launch.rs:962`,
  `:990`, and `restart_daemon` in `src/app/daemon/client.rs:116`): `daemon stop`/`list`,
  stale-daemon restart. The library function takes the daemon check as a closure
  (`is_daemon_argv`), since the clap tree lives in the binary.
- `aurelia::compat::running::list()` and `commands::common::active_installs()`: read by
  the idle watcher's `busy()`.

---

## 6. Launch-Relevant Notes (umu integration)

**Does `play` go through the daemon? Yes.** `aurelia play <app_id>` is an ordinary command
and is **not** in `must_run_locally`, so under normal operation it is forwarded to (and runs
inside) the daemon process (`src/app/run.rs:61-121`, `src/app/run.rs:174-190`). Only
`AURELIA_NO_DAEMON` and the local-only commands of §2.4 (interactive `login`,
`kill`/`daemon stop|list`, the Steam-Wine GUI commands, …) run locally.

**Where does the umu/game process get spawned?** `cmd_play` (`src/app/commands/launch.rs:479`)
calls `client.play_game(...)`, which spawns the runner child (umu / Proton / native) via the
launch pipeline (`SpawnProcessStage`, `src/launch/stages/spawn_process.rs`) and then
**blocks on `child.wait()`** until the game exits (`src/steam_client/launch.rs:623-695`).
The wait runs on Tokio's blocking pool (`spawn_blocking`), so it doesn't stall the daemon's
shared connection or other forwarded commands, and afterwards `play_game` keeps waiting
while processes carrying the app id survive the spawned wrapper. On Windows a game that
needs elevation is started through UAC (`runas`) as a `GameProcess::Elevated` handle
(`src/launch/game_process.rs`) instead of a child, and is waited on the same way.
Because `play` runs inside the daemon, **the umu/game process is a child of the daemon
process, and the daemon task blocks on `wait()` for the duration of the play session.** The
thin client just relays "Launching … / Finished playing …" output and the exit code. The
actual game process is parented to the long-lived daemon, not the short-lived CLI process.

**Interaction with the shared session:** the pre-launch update check/download
(`check_for_updates` / `update_game`, `src/app/commands/launch.rs:725-767`) and any Steam Cloud
sync-down/up around the session (`src/steam_client/launch.rs:574`, `:705`) run on the shared
authenticated `SteamClient` (`restored_client()` → `shared_restored_client()`), so a launch
reuses the daemon's single logon rather than authenticating again. The launch is also
recorded in the `running` registry (`record_launch`, `src/steam_client/launch.rs:649-676`)
so a *separate* `aurelia stop <app_id>` invocation, itself forwarded into the same daemon,
can find and terminate the game while the daemon's `play` task is blocked on `wait()`.

**Implication:** a play session occupies one daemon request task (and one detached child
process) for its full duration. This is the same mechanism background installs use: the work
lives in the daemon, while quick client invocations start, observe, and stop it.
