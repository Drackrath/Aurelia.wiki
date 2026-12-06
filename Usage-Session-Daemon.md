# Session daemon

> Part of the **[Usage reference](Usage)**. · ← Previous: [Launch scripts](Usage-Launch-Scripts) · Next: [Files & locations](Usage-Files-and-Locations) →

## `daemon`

Run a background process that logs in to Steam **once** and serves every other `aurelia`
command over a local socket, so a whole session's worth of commands shares **one** Steam
connection instead of re-authenticating on each call.

```text
aurelia daemon [-s <PATH>]
aurelia daemon list [--json]
aurelia daemon stop [PID] [--json]
```

| Option | Description |
| --- | --- |
| `-s, --socket <PATH>` | Override the socket/pipe path (also settable via `AURELIA_DAEMON_SOCKET`). |

`aurelia daemon list` shows running daemons as a `Pid / Command` table. `aurelia daemon
stop` terminates the daemon(s), or just one when given a `PID` from the list. These run
locally and never forward to (or auto-spawn) the daemon they manage. See also
[`kill`](#kill), which terminates **every** aurelia process. JSON shapes:
`{ "daemons": [{ "pid", "command" }] }` and `{ "killed", "pids" }`.

**Why:** Aurelia is otherwise a per-invocation CLI: each command opens a fresh Steam CM
connection and re-authenticates with the stored refresh token. Steam throttles repeated
logons aggressively (surfacing as `RateLimitExceeded`, or even a transient
`invalid credentials` lockout), which a front-end that polls Aurelia (e.g. Heroic) trips
easily. The daemon collapses that to a **single logon per daemon lifetime**.

**How it works:**

- **One server.** Start `aurelia daemon` once (e.g. at Heroic startup). It restores the
  saved session in the background and listens on a per-user endpoint: a Unix domain socket
  (`$XDG_RUNTIME_DIR/aurelia-<uid>.sock`) on Linux/macOS, or a named pipe
  (`\\.\pipe\aurelia-<user>`) on Windows. Without an (absolute) `XDG_RUNTIME_DIR`, the
  socket goes to a private `aurelia-<uid>` folder in the temp directory
  (`/tmp/aurelia-<uid>/`) instead.
- **Only you can connect.** On Linux/macOS the socket is readable and writable by your user
  only (`0600`). Its folder is created private (`0700`), or tightened to that if others can
  write to it, and the daemon drops connections from any other user. A client refuses a
  socket that another user owns, or a socket folder that another user owns or can write to
  (unless you chose the socket with `AURELIA_DAEMON_SOCKET`). The command then runs without
  that daemon.
- **One daemon per config folder.** With a non-default `AURELIA_CONFIG_DIR`, the endpoint name
  gets a short suffix derived from that folder (`aurelia-<uid>-<tag>.sock`,
  `\\.\pipe\aurelia-<user>-<tag>`), so a launcher with its own config folder gets its own
  daemon and session. If a command still reaches a daemon serving a different config folder
  (for example through a shared `AURELIA_DAEMON_SOCKET`), the daemon refuses it with exit code
  2 and names both folders. Point `AURELIA_DAEMON_SOCKET` at a separate socket, or set
  `AURELIA_NO_DAEMON=1`.
- **Transparent forwarding.** Every other `aurelia <cmd>` automatically connects to the
  daemon and runs there against the shared session, relaying stdin, stdout, stderr and the
  exit code, so the command behaves exactly as if run directly. Relative path arguments are
  resolved against the folder you ran the command in, not the daemon's. If no daemon is
  running, an invocation **auto-spawns** one and then connects.
- **Opt out.** Set `AURELIA_NO_DAEMON=1` to force a command to run standalone (its own
  one-off logon), bypassing the daemon entirely. `AURELIA_NO_SPAWN=1` still uses a running
  daemon but never starts one: with none running, the command runs standalone. It is meant
  for a driver that starts and stops the daemon itself.
- **Idle timeout.** The daemon keeps running until `aurelia daemon stop`. Run
  [`aurelia config daemon-idle-timeout <minutes>`](Usage-Configuration#config-daemon-idle-timeout)
  to let it exit once no command has used it for that long and no install, move or game is
  running. The next command starts a new daemon, which logs on to Steam again. `0` or `off`
  (the default) means no timeout. A running daemon picks up a change within a minute.
  `AURELIA_DAEMON_IDLE_TIMEOUT=<minutes>` in the daemon's environment overrides the setting.
- **Logs follow the caller.** Logs a forwarded command produces are sent back to its
  terminal at the caller's `-v` level, not the daemon's. A verbose `play` also receives the
  daemon's own background activity (reconnects, heartbeats, liveness probes), prefixed
  `[daemon] `, so a launch problem caused by the shared session is visible. The daemon's own
  stderr stays at the level it was started with.
- **Login/logout** performed through the daemon update its shared session in place, so
  subsequent commands immediately use the new (or cleared) credentials.
- **Installs live in the daemon.** A forwarded `install` keeps running if its client goes
  away, and `install list`/`pause`/`stop` from another terminal reach it. With
  [`config install-resume auto`](Usage-Configuration#config-install-resume) the daemon also
  resumes `interrupted` backlog installs once its session is up, in the background, and it
  doesn't restart itself for a binary upgrade while one runs.

```bash
aurelia daemon                       # start the shared-session server (run once)
aurelia daemon --socket /tmp/a.sock  # custom endpoint
aurelia info 730 --json              # auto-connects to the daemon (or spawns one)
AURELIA_NO_DAEMON=1 aurelia info 730 # bypass the daemon, run standalone
```

**Staying healthy.** The daemon keeps its session alive with Steam's connection heartbeat,
and self-heals if it drops: a background liveness probe re-establishes the shared session if
the connection dies, and a failed session restore is retried (after a short backoff) on a
later command rather than wedging the daemon. `aurelia login --reconnect` forces an immediate
re-establish. If no session is stored, commands needing auth return a clean `not logged in`
error. If a session is stored but the daemon's last restore failed, they report **why**
instead, with the classified error type (e.g. `rate_limited` with `retry_after_seconds`, or
`auth_required` for a rejected token, see [Exit codes](Usage-Exit-Codes-and-Logging)). A
throttled restore is not retried blindly. Run `aurelia login` (which the daemon picks up) to
establish the shared session.

**Session encryption.** The daemon reads the `session.json` key from the OS keyring by
itself, the same way the CLI does, so no password or environment variable has to be handed
to it. See [Session storage](Usage-Authentication#session-storage).

> **Fixed in v0.1.38:** restoring a session rewrites `session.json`. The daemon used to
> remember the file's timestamp from *before* that rewrite, so it saw a "changed" session on
> every forwarded command and logged on again each time. Commands that touch the session
> twice (e.g. `user <friend name>`, `wishlist <friend name>`) could lose their connection
> mid-call. The daemon now records the timestamp after the restore.

### Logon IDs

Steam tells the sessions of one account apart by a **logon ID** sent at logon. When a new
session logs on with the same ID from the same public IP, Steam ends the older one
(`LogonSessionReplaced`, EResult 34). Before v0.2.0 every Aurelia logon sent the same ID, so a
standalone command, a second Aurelia daemon (for example one bundled with Heroic) or
`aurelia login` logged the daemon out, and its friends, chat or cloud calls failed with
"closed connection".

Since v0.2.0:

- The daemon logs on with a **stable** logon ID derived from its config folder and socket
  path. A restarted daemon replaces only its own earlier session. `aurelia account` shows it
  as `DaemonLogonID`.
- Every other Aurelia process logs on with its own **random** ID, so standalone commands run
  next to the daemon without logging it out.
- If Steam still ends the daemon's session, the daemon drops it and reconnects on the next
  command. It doesn't reconnect right away, so two sessions can't keep replacing each other.
- `session.json` is only rewritten when the token changes, so a standalone command no longer
  makes the daemon log on again.

Aurelia builds older than v0.2.0 still send the shared ID. Update copies bundled with other
launchers so they stop logging each other out.

## `kill`

Terminate **every** running aurelia process, including the session daemon. Useful after
deploying a new binary (the long-lived daemon keeps running the old code until restarted).

```text
aurelia kill [--json]
```

The invoking process is excluded, so the command lives long enough to report its result.
To stop only daemons, use [`daemon stop`](#daemon) instead. The `--json` result is
`{ "found", "killed", "pids" }`.

```bash
aurelia kill
```
