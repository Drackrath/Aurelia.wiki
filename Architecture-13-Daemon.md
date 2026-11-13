# 13. The Background Session Daemon

The `daemon` subsystem (`src/daemon/`) is a **shared-session server**: one long-lived
`aurelia daemon` process holds a single authenticated Steam connection, and every other
`aurelia <cmd>` invocation transparently forwards itself to that daemon and runs against
the shared session. This document covers why it exists, the client/server architecture,
the wire protocol, the lifecycle, and how it interacts with launching games.

| File | Role |
| --- | --- |
| `src/daemon/mod.rs` | Process-global `DaemonState`, shared-session restore/liveness, roster cache, status/reconnect helpers |
| `src/daemon/server.rs` | The server: accepts forwarded commands, routes stdio, runs them against the shared session |
| `src/daemon/client.rs` | The thin client: forwards this invocation to a running daemon (auto-spawning one), relays stdio + exit code |
| `src/daemon/proto.rs` | The framed wire protocol multiplexing stdin/stdout/stderr/exit over one socket |
| `src/daemon/transport.rs` | Cross-platform local IPC endpoint (Unix domain socket / Windows named pipe) |

---

## 1. Purpose & Role

The per-invocation CLI re-authenticates with Steam on **every** command. Steam throttles
repeated logons (the `invalid credentials` / `RateLimitExceeded` churn), so a naive
"log on per command" model quickly gets the whole machine rate-limited
(`src/daemon/mod.rs:3-7`).

The daemon solves this by holding **one** authenticated `SteamClient` for its whole
lifetime. Every other `aurelia` command forwards itself to the daemon and executes on its
behalf, so the machine logs on **once per daemon lifetime** rather than once per command.

Concretely, the daemon provides:

- **Session reuse**: a single live Steam connection shared by all commands
  (`shared_restored_client`, `src/daemon/mod.rs:479`).
- **Background friends roster**: one watcher task fills a shared roster cache from Steam
  broadcasts (`spawn_watcher`, `src/daemon/mod.rs:334`, served by `shared_roster`,
  `src/daemon/mod.rs:497`).
- **Long-running work that survives the client**: installs and game launches run *inside*
  the daemon process, so a quick CLI invocation can kick them off and a later, separate
  invocation can list/pause/stop them. `install list`, `install pause` and `install stop`
  (`src/commands/install.rs`) read a process-global `active_installs()` registry. Because
  installs run in the daemon, that registry lives in the daemon and is visible to every
  forwarded call. Unfinished installs are also kept on disk in the install backlog
  (`aurelia::library::backlog`, `install_backlog.json`), which outlives the daemon.

`AURELIA_NO_DAEMON` (env var) opts an invocation out of all of this and forces local
execution (`src/main.rs:182`).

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
process (`src/daemon/mod.rs:147`, `src/daemon/mod.rs:239`).

### 2.2 Transport (`transport.rs`)

The transport is a **local IPC endpoint**, platform-specific but presented through a uniform
`Listener` / `connect()` API. Both stream types implement `AsyncRead + AsyncWrite`, so
server and client code stay generic over the concrete type.

| Platform | Endpoint type | Default path | Code |
| --- | --- | --- | --- |
| Unix | Unix domain socket | `$XDG_RUNTIME_DIR/aurelia-<uid>.sock` (an absolute `XDG_RUNTIME_DIR` only; else `<temp dir>/aurelia-<uid>/aurelia-<uid>.sock`) | `src/daemon/transport.rs:82-211` |
| Windows | Named pipe | `\\.\pipe\aurelia-<USERNAME>` | `src/daemon/transport.rs:214-292` |

- The endpoint can be overridden with `AURELIA_DAEMON_SOCKET` (set by the `--socket` flag,
  see `src/main.rs:163-169`), letting a driver isolate its own daemon
  (`src/daemon/transport.rs:100-105`, `src/daemon/transport.rs:221-230`).
- Daemons are kept separate per config directory. When `AURELIA_CONFIG_DIR` points
  somewhere other than the default `~/.config/Aurelia` (compared after canonicalizing),
  `config_dir_tag` adds a short hash of that path to the default name:
  `aurelia-<uid>-<tag>.sock` on Unix (`unix_endpoint_for`), `\\.\pipe\aurelia-<USERNAME>-<tag>`
  on Windows. The tag is `stable_logon_id` of the canonical path as 8 hex digits
  (`config_tag_for`, `src/daemon/transport.rs:28`). An explicit `AURELIA_DAEMON_SOCKET`
  is used as-is (`src/daemon/transport.rs:13-58`).
- On Unix the endpoint is locked down to the current user:
  - Unless `AURELIA_DAEMON_SOCKET` is set, `bind()` first runs `ensure_private_dir` on the
    socket's directory: it creates it `0700`, refuses one that is not a directory owned by
    this uid, and resets one with group/other write bits to `0700`
    (`src/daemon/transport.rs:119-141`).
  - `bind()` removes a stale socket file from a crashed previous run, but only if it is a
    socket owned by this user. Anything else at that path is an error
    (`src/daemon/transport.rs:173-182`). The new socket is `chmod`ed to `0600`.
  - The listener checks each connection's peer credentials (`peer_cred`) and drops one
    from another uid with a warning (`src/daemon/transport.rs:188-199`).
  - `connect()` first checks `location_trusted()`: the socket's directory must be private
    (owned by this uid, not group/other-writable; skipped for a custom
    `AURELIA_DAEMON_SOCKET`) and an existing socket file must be owned by this uid.
    Otherwise it fails with `PermissionDenied`, so a client never talks to (or sends its
    stdin to) a socket planted by another user (`src/daemon/transport.rs:144-152`,
    `:202-210`).
  - `remove_endpoint()` deletes the socket file on shutdown, again only if it is our own
    socket. The daemon's version marker (`version_marker_path`, `<socket>.info`) sits next
    to the socket.
- On Windows, the listener uses `first_pipe_instance(true)` and, on each accept, swaps in a
  fresh pipe instance for the next client (`src/daemon/transport.rs:262-276`). `connect()`
  retries on `ERROR_PIPE_BUSY` (231) (`src/daemon/transport.rs:279-290`).

### 2.3 Wire protocol (`proto.rs`)

A tiny framed protocol multiplexes stdin/stdout/stderr/exit over the single socket. Each
frame is `[u8 channel][u32 BE length][payload]` (`src/daemon/proto.rs:1-6`). `read_frame`
returns `Ok(None)` on clean EOF and rejects any length above `MAX_FRAME_LEN` (64 MiB) to
stop a malformed prefix from triggering a huge allocation
(`src/daemon/proto.rs:13`, `src/daemon/proto.rs:42-63`).

| Constant | Value | Direction | Meaning |
| --- | --- | --- | --- |
| `C_HEADER` | `0x01` | client → daemon | First frame: JSON `{ argv, config_dir, cwd }` ([`Header`](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/mod.rs#L37-L45)) |
| `C_STDIN` | `0x02` | client → daemon | A chunk of the client's stdin |
| `C_STDIN_EOF` | `0x03` | client → daemon | Client's stdin reached EOF |
| `C_STDOUT` | `0x11` | daemon → client | A chunk of the command's stdout |
| `C_STDERR` | `0x12` | daemon → client | A chunk of the command's stderr |
| `C_EXIT` | `0x13` | daemon → client | Final frame: 4-byte BE process exit code |

The protocol carries **no request/response message types beyond stdio multiplexing**:
the "request" *is* the command's argv, and the daemon runs the real CLI command behind it.
Defined in `proto.rs`, where `write_frame`/`read_frame` are the only two functions
(`src/daemon/proto.rs:25`, `src/daemon/proto.rs:43`).

<a id="header"></a>
```rust
// src/daemon/mod.rs:37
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

`async_main` decides per-invocation (`src/main.rs:133-200`):

1. Bare `aurelia daemon` (no sub-action) **becomes** the server, never forwarding
   (`src/main.rs:160-175`).
2. `must_run_locally(&cli)` (`src/main.rs:71-131`) returns `true` for commands that must
   run in *this* process:
   - **Interactive `login`** (default credential prompt, `--qr`, `--code`/`--pin`, *not*
     `--json`): it masks the password via `rpassword`, which needs the real tty. Forwarding
     it would run `rpassword` inside the daemon (no tty), echoing the password in clear text.
     The daemon picks up the new token from `session.json`'s mtime on the next command.
   - `kill` and `daemon stop`/`daemon list`: these manage local OS processes and must not
     forward to (or auto-spawn) the very daemon they may be about to terminate.
   - `login --web-token` (only writes the session file, and the token may come from the
     `AURELIA_WEB_TOKEN` env var, which an already-running daemon would not see).
   - `steam-runtime install|repair|uninstall|login|stop`: they start the Windows Steam GUI
     under Wine and need the caller's live display environment.
   - `duplicates` (a local appmanifest scan) and `capabilities` (describes this binary).
   - `login --health` / `login --reconnect` / `login --json` are **not** interactive and
     still forward (they are daemon-oriented).
3. Otherwise (and unless `AURELIA_NO_DAEMON` is set), `daemon::client::try_forward()` runs
   and returns a `Forwarded` value: `Done(code)` → forwarded, `std::process::exit(code)`.
   `OutputClosed` → the local stdout/stderr broke mid-relay (the parent is gone), exit 0.
   `Unavailable` → no daemon could be reached or spawned, fall through to local
   execution. A forwarding error is logged and also falls through (`src/main.rs:177-196`).

### 2.5 Lifecycle: start / stop / list / upgrade

- **Start (explicit):** `aurelia daemon` → `run_server()` (`src/daemon/server.rs:140`). It
  first checks whether a daemon is already listening and exits cleanly if so (so the
  auto-spawn race is safe). It binds **before** the initial session restore, so it is
  reachable immediately. The (possibly slow/failing) logon runs in the background and only
  blocks the first command that needs auth (`src/daemon/server.rs:140-205`).
- **Start (implicit/auto-spawn):** the client spawns one on demand (see §4).
- **List:** `aurelia daemon list` → `cmd_daemon_list` (`src/commands/launch.rs:619`)
  enumerates processes via `proc_admin::find_aurelia_processes()` filtered by `is_daemon`
  (a clap parse of the process's argv, see
  [15](Architecture-15-Utils-and-Misc#proc_adminrs-aurelia-process-administration)).
- **Stop:** `aurelia daemon stop [pid]` → `cmd_daemon_stop` (`src/commands/launch.rs:591`)
  kills the matching daemon PID(s). `aurelia kill` (`cmd_kill`, `:571`) stops all aurelia
  processes including the daemon.
- **Self-restart on upgrade:** `watch_for_upgrade` polls the daemon's own binary `(mtime,
  len)` every 5 s; when it changes (an `aurelia` upgrade) the daemon exits **once idle**
  (`INFLIGHT == 0`) so the next forwarded command auto-spawns a daemon running the new code,
  rather than serving stale code that might reject a newly added subcommand
  (`src/daemon/server.rs:69-82`, `src/daemon/server.rs:31-48`).
- **Idle timeout (optional):** with `AURELIA_DAEMON_IDLE_TIMEOUT=<minutes>` (a positive
  integer; unset, `0` or unparsable disables it) the daemon starts `watch_for_idle`
  (`src/daemon/server.rs:115-132`). Every 30 s it checks `busy()`: a request in flight
  (`INFLIGHT > 0`), an entry in `active_installs()`, or a game in the running registry
  (`running::list()`). While busy it refreshes `LAST_ACTIVITY`, as does every
  `InflightGuard` on creation and drop. Once nothing is busy and `LAST_ACTIVITY` is at
  least the timeout old (`idle_expired`), the daemon exits. The next command auto-spawns
  a fresh one.
- **Shutdown:** both watchers exit through `shut_down()` (`src/daemon/server.rs:85-89`),
  which deletes the version marker and the socket (`transport::remove_endpoint`) before
  `exit(0)`.

### 2.6 Daemonizing / detaching stdio

The client spawns the daemon **detached** so it outlives the spawning shell (or the Heroic
process that invoked `aurelia`), with all three std streams sent to null
(`spawn_daemon`, `src/daemon/client.rs:128-138`):

- **Unix** (`detach`, `src/daemon/client.rs:140-145`): `cmd.process_group(0)` puts the daemon
  in a new process group so it survives the parent's exit.
- **Windows** (`detach`, `src/daemon/client.rs:147-159`): creation flags
  `DETACHED_PROCESS | CREATE_NEW_PROCESS_GROUP`. Crucially, Windows spawns children with
  `bInheritHandles=TRUE`, so a detached child would inherit every inheritable handle the
  parent holds, including the stdout/stderr pipes Heroic handed `aurelia`. The long-lived
  daemon would then keep those pipes open forever and Heroic would never see EOF. To prevent
  this, `clear_std_handle_inheritance` (`src/daemon/client.rs:161-180`) calls **`windows-sys`**
  `GetStdHandle` + `SetHandleInformation(handle, HANDLE_FLAG_INHERIT, 0)` on stdin, stdout,
  stderr *before* spawning, clearing the inherit flag so the daemon can't capture them.

---

## 3. `server.rs`: Request Handling & Shared Session

### 3.1 Accept loop

`run_server()` (`src/daemon/server.rs:140-205`) binds the endpoint, writes the version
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
- `tokio::spawn(watch_for_idle(timeout))`: only when `AURELIA_DAEMON_IDLE_TIMEOUT` is set
  (see §2.5).

### 3.2 Handling one forwarded command (`handle`, `src/daemon/server.rs:372-442`)

1. An `InflightGuard` increments `INFLIGHT` for the request's lifetime (so the upgrade
   watcher never restarts mid-request) (`src/daemon/server.rs:33-47`, `:377`).
2. `read_header` reads the opening `C_HEADER` frame and parses the whole `Header`
   (`src/daemon/server.rs:247-257`). The client's `config_dir` is canonicalized and
   compared with the daemon's own (`config_dir_mismatch`, `src/daemon/mod.rs:55`). If both
   are known and differ, the command is not run: `report_refusal`
   (`src/daemon/server.rs:260`) prints an error naming both directories (a JSON
   `invalid_input` error line under `--json`) and the request exits with code 2. A header
   without `config_dir` (an older client) is accepted.
3. Two pumps wire stdio over the socket:
   - `spawn_output_pump`: drains the command's captured stdout/stderr (`OutChunk` from an
     `mpsc` channel) into `C_STDOUT`/`C_STDERR` frames (`src/daemon/server.rs:276-294`).
   - `spawn_stdin_pump`: reads `C_STDIN`/`C_STDIN_EOF` frames and feeds them to the
     command's stdin (`src/daemon/server.rs:302-331`).
4. The command runs via `crate::output::scoped(ctx, relay::scoped(relay, crate::run_argv(argv)))`.
   `run_argv` is the **same** entry point local execution uses, and `OutputCtx` routes its
   stdio into the socket. The `OutputCtx` also carries the client's `cwd` from the header,
   so `absolutize_path_args` (`src/main.rs:261`) resolves relative path arguments
   (`--library`, `--script`, `cloud sync --path`, a `--proton` path, …) against the
   client's directory via `output::user_path` instead of the daemon's. The `Relay` (built by `output_relay` from the requester's `-v`
   count) sends the command's tracing events and a launched game's piped output to the same
   socket, at the requester's verbosity. A verbose `play` additionally holds a
   `watch_daemon` guard so the daemon's own background events reach it, prefixed
   `[daemon] `. See [Logging: the output relay](Architecture-14-Infra-Logging#daemon-logging-and-the-output-relay-relayrs).
5. `super::maybe_refresh_after(&argv)` (`src/daemon/mod.rs:588`, skipped for a refused
   request): if the command was
   `login`/`logout` (and not a read-only `--health`/`--reconnect`), invalidate and
   re-establish the shared session immediately so the next request sees the new/cleared
   token without waiting on a file-mtime tick.
6. Drain output, send the `C_EXIT` frame with the exit code, shut down the write half
   (`src/daemon/server.rs:434-441`).

While the command runs, `handle` also watches the stdin pump: it ends only when the
client's connection drops (a clean `C_STDIN_EOF` just closes the command's stdin). If
that happens first, the command future is dropped, so the in-flight command is aborted
instead of running on for a client that is gone (a cancelled QR login stops polling
Steam) (`src/daemon/server.rs:421-427`).

### 3.3 The shared `SteamClient` session

The canonical session lives in `DaemonState`/`Slot` (`src/daemon/mod.rs:169-199`):

- `Slot.client: Option<SteamClient>`: the one authenticated client holding the live
  connection.
- `Slot.session_mtime`: the `session.json` mtime the current client/failure reflects, so a
  restore is re-attempted exactly when the token file changes (e.g. after `login`) rather
  than per request.
- `Slot.last_failure`: gates retries to one per `RESTORE_RETRY_BACKOFF` (30 s). A transient
  failure self-heals on a later command, but a persistently bad/throttled token is **not**
  retried fast enough to re-create the logon storm (`src/daemon/mod.rs:209-236`).
- `Slot.last_error` (v0.1.37-2): the classified `RestoreFailure` (`ErrorKind`,
  `retry_after`, reason) of the last failed restore. `last_restore_error()` exposes it, and
  `authed_client()` turns it into a typed error, so a forwarded command reports *why* the
  session is unavailable (e.g. `rate_limited`) instead of "not logged in". With no
  `session.json` at all, the slot is cleared and nothing is attempted.
- Since v0.1.38, `ensure_session` re-stats `session.json` **after** a restore, because
  `restore_session` rewrites the file. Recording the pre-restore mtime made every following
  command look like a token change and log on again.

`ensure_session` (`src/daemon/mod.rs:267-325`) restores the session from the stored token
only when needed (`Slot::is_current`), double-checked under the write lock. On success it
also starts the friends watcher. Since v0.2.0 `spawn_watcher` replaces any watcher still
running and clears the roster on every restore, because each restore opens a new connection
and the old watcher would stay tied to the old one. When the watcher returns
`WatcherEnd::LoggedOff`, the daemon calls `drop_session(session_id)`, which invalidates the
slot only if that session is still current, so the next command reconnects. At startup
(`server.rs`) the daemon calls `use_stable_logon_id` with its config folder and socket path
(see [03, Logon IDs](Architecture-03-Steam-Client-Core#logon-ids)). `shared_restored_client`
(`src/daemon/mod.rs:479`) is the daemon-side replacement for the CLI's `restored_client()`:
it returns a `SteamClient::from_shared(connection)` (a cheap Arc-backed clone over the one
live connection, **no logon**), or an unauthenticated client if no session exists.

### 3.4 Liveness & roster

- `liveness_loop` (`src/daemon/mod.rs:435-454`) probes the shared connection every 60 s
  (`probe_alive`), re-probes after 2 s on failure (to avoid burning a logon on a transient
  hiccup), and only then `invalidate()`s + `ensure_session()`s. steam-vent leaves a
  `Connection` API-usable after the socket dies, so this is the only way a dropped session
  heals without a command failing first.
- The **friends roster** is an `Arc<RwLock<Roster>>` populated asynchronously by the single
  watcher task (`run_friends_watcher`). `shared_roster` (`src/daemon/mod.rs:497`) reads and
  sorts it. `invalidate` (`src/daemon/mod.rs:413-428`) tears down the session, aborts the
  watcher, and clears the roster so a reconnect starts fresh.
- The watcher no longer announces presence itself. `shared_roster` first calls
  `announce_and_await_names` (`src/daemon/mod.rs:365`), which runs
  `announce_configured_presence` (a no-op while the host Steam client runs, see
  [06](Architecture-06-Steam-Social)). On the session's first announce it then polls the
  roster for up to `ANNOUNCE_NAME_WAIT` (5 s) until every friend has a persona name, so
  the first `friends` call does not print nameless entries.

### 3.5 Background install tracking

Installs run *inside* the daemon as ordinary forwarded commands (`aurelia install <id>` is
not in `must_run_locally`). The in-flight state is held in a process-global
`active_installs()` registry in the daemon (`src/commands/common.rs:323`).
`install list`/`install pause`/`install stop` (`cmd_install_list`, `cmd_install_pause`,
`cmd_install_stop`, `src/commands/install.rs:421`, `:337`, `:332`), themselves
forwarded into the same daemon process, read that
registry, so they observe (and can abort, via an `Arc<AtomicBool>` abort signal) installs
started by *other* CLI invocations.

---

## 4. `client.rs`: How the CLI Talks to the Daemon

`try_forward()` (`src/daemon/client.rs:27-33`) is the whole client entry point:

1. `connect_or_spawn()` (`src/daemon/client.rs:41-84`): try `transport::connect()`. If a
   daemon answers, compare its version marker (`read_daemon_info`: version, build id,
   pid) with this binary (`daemon_needs_restart`). A different version or build, or a
   missing marker, makes the client stop that daemon (`restart_daemon`: its pid from the
   marker, else every session daemon) and wait for the socket to go away. If no daemon is
   (still) listening, it returns `None` when `AURELIA_NO_SPAWN` is set (a driver such as
   Heroic manages the daemon itself), else `spawn_daemon()`s a detached `aurelia daemon`
   and polls `transport::connect()` up to `SPAWN_ATTEMPTS` (50) × `SPAWN_WAIT` (100 ms)
   ≈ 5 s. If still nothing, `None` → `Forwarded::Unavailable` → caller runs locally.
2. `forward(stream, argv)` (`src/daemon/client.rs:199-270`):
   - Send the `Header { argv, config_dir, cwd }` as a `C_HEADER` frame. `config_dir` is
     this process's canonical config directory (`own_config_dir`), `cwd` its current
     directory.
   - Spawn a task pumping local stdin → `C_STDIN`/`C_STDIN_EOF` frames. It is **aborted**
     once the command exits, so a command that never reads stdin doesn't block on a
     no-EOF interactive stdin (`src/daemon/client.rs:215-241`, `:268`).
   - Relay incoming `C_STDOUT`/`C_STDERR` frames to local stdout/stderr (flushing each chunk
     for correct interleaving), until the `C_EXIT` frame yields the exit code
     (`Forwarded::Done`) (`src/daemon/client.rs:244-267`). A broken pipe or EOF on the
     local output returns `Forwarded::OutputClosed` instead of an error.

The connection is split into read/write halves with the writer behind an
`Arc<Mutex<_>>` so the header write, the stdin pump, and the relay loop can share it.

---

## 5. Key Message Types & Functions (cross-module map)

| Item | Location | Notes |
| --- | --- | --- |
| `Header { argv, config_dir, cwd }` | `src/daemon/mod.rs:37` | The request: the command's full argv, the client's config dir and cwd |
| `own_config_dir()` / `config_dir_mismatch()` | `src/daemon/mod.rs:48,55` | Per-config-dir refusal check |
| `DAEMON: OnceLock<DaemonState>` | `src/daemon/mod.rs:147` | `Some` only in the daemon process |
| `in_daemon()` | `src/daemon/mod.rs:239` | Distinguishes daemon vs. thin client |
| `shared_restored_client()` | `src/daemon/mod.rs:479` | Shared-connection client (no logon) |
| `shared_roster()` / `session_status()` / `force_reconnect()` | `src/daemon/mod.rs:497,563,569` | Used by `friends`, `login --health`, `login --reconnect` |
| `run_server()` | `src/daemon/server.rs:140` (re-exported `src/daemon/mod.rs:32`) | Server entry |
| `handle()` | `src/daemon/server.rs:372` | One forwarded command |
| `report_refusal()` | `src/daemon/server.rs:260` | Config-dir mismatch error, exit code 2 |
| `client::try_forward()` | `src/daemon/client.rs:27` | Thin-client entry |
| `write_frame` / `read_frame` | `src/daemon/proto.rs:25,43` | Protocol I/O |
| `transport::{connect, Listener, endpoint}` | `src/daemon/transport.rs:9`, `:294` | IPC endpoint |
| `transport::{config_dir_tag, config_tag_for, unix_endpoint_for, canonical}` | `src/daemon/transport.rs:14-58` | Per-config-dir endpoint naming |
| `transport::{location_trusted, remove_endpoint}`, `ensure_private_dir`, `dir_is_private` | `src/daemon/transport.rs:73`, `:68`, `:119`, `:113` | Unix endpoint lockdown |
| `idle_timeout()` / `watch_for_idle()` / `busy()` | `src/daemon/server.rs:92,115,106` | `AURELIA_DAEMON_IDLE_TIMEOUT` handling |
| `client::Forwarded` | `src/daemon/client.rs:17` | `Done(code)` / `OutputClosed` / `Unavailable` |
| `C_HEADER…C_EXIT` channel constants | `src/daemon/proto.rs:16-22` | Frame channels |

**Cross-module interactions:**

- `src/main.rs:160-196` (`async_main`): the dispatch gate that decides whether to become server, forward, or run
  local. `must_run_locally` at `src/main.rs:71`.
- `src/main.rs:204` (`run_argv`): the daemon's entry into the normal command code path.
- `src/main.rs:261` (`absolutize_path_args`): resolves relative path arguments against
  the client's `cwd` from the header (via `output::user_path`).
- `src/commands/common.rs:62` (`restored_client`): branches on `in_daemon()` to return the
  shared client.
- `src/commands/auth.rs:737` / `:767`: `login --health` / `--reconnect` call
  `daemon::session_status()` / `daemon::force_reconnect()`.
- `src/daemon/server.rs:12` uses `crate::output::{OutChunk, OutputCtx, Stream}` to capture
  and route the command's stdio over the socket.
- `proc_admin::find_aurelia_processes()` (`src/commands/launch.rs:592`, `:620`, and
  `restart_daemon` in `src/daemon/client.rs:115`): `daemon stop`/`list`, stale-daemon
  restart.
- `aurelia::compat::running::list()` and `commands::common::active_installs()`: read by
  the idle watcher's `busy()`.

---

## 6. Launch-Relevant Notes (umu integration)

**Does `play` go through the daemon? Yes.** `aurelia play <app_id>` is an ordinary command
and is **not** in `must_run_locally`, so under normal operation it is forwarded to (and runs
inside) the daemon process (`src/main.rs:71-131`, `src/main.rs:177-196`). Only
`AURELIA_NO_DAEMON` and the local-only commands of §2.4 (interactive `login`,
`kill`/`daemon stop|list`, the Steam-runtime GUI commands, …) run locally.

**Where does the umu/game process get spawned?** `cmd_play` (`src/commands/launch.rs:231`)
calls `client.play_game(...)`, which spawns the runner child (umu / Proton / native) via the
launch pipeline (`SpawnProcessStage`, `src/launch/stages/spawn_process.rs`) and then
**blocks on `child.wait()`** until the game exits (`src/steam_client/launch.rs:484-549`).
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
(`check_for_updates` / `update_game`, `src/commands/launch.rs:381-405`) and any Steam Cloud
sync-down/up around the session (`src/steam_client/launch.rs:551-570`) run on the shared
authenticated `SteamClient` (`restored_client()` → `shared_restored_client()`), so a launch
reuses the daemon's single logon rather than authenticating again. The launch is also
recorded in the `running` registry (`record_launch`, `src/steam_client/launch.rs:505-530`)
so a *separate* `aurelia stop <app_id>` invocation, itself forwarded into the same daemon,
can find and terminate the game while the daemon's `play` task is blocked on `wait()`.

**Implication:** a play session occupies one daemon request task (and one detached child
process) for its full duration. This is the same mechanism background installs use: the work
lives in the daemon, while quick client invocations start, observe, and stop it.
