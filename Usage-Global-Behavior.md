# Global behavior

> Part of the **[Usage reference](Usage)**. · Next: [Authentication](Usage-Authentication) →

- **`--json`:** A global flag accepted by **every** command (before or after the command,
  e.g. `aurelia --json list` or `aurelia list --json`). Output is emitted as JSON on
  stdout, and any error is printed as `{ "error": "..." }` with a non-zero exit code.
  Diagnostics and progress are written to stderr, so stdout stays clean for piping into
  tools like `jq`.
- **`-v, --verbose`:** A global, repeatable flag that increases log verbosity. Logs are
  written to stderr. At the default level Aurelia prints high-level progress (connecting,
  fetching owned games, …) while the chatty Steam networking stack is quieted. `-v`, `-vv`
  and `-vvv` progressively unmute it. This is the way to diagnose a command that appears to
  **hang**: the last line printed shows exactly which step is stuck (typically a Steam CM
  connection or RPC). `RUST_LOG`/`AURELIA_LOG` (standard `tracing` env-filter syntax, e.g.
  `RUST_LOG=steam_vent=trace`) override the flag entirely.
- **Session:** After `login`, a refresh token is stored so subsequent commands reuse the
  session automatically. Commands that need Steam (`account`, `install`, `play`, …) will
  error with `not logged in — run \`aurelia login\` first` if no valid session exists.
- **Library discovery:** Installed games are detected across **all** Steam libraries,
  including secondary libraries on other drives (e.g. `F:\SteamLibrary`) even if they are
  not listed in `libraryfolders.vdf`.
- **Logging:** Set `RUST_LOG` to control tracing verbosity, e.g. `RUST_LOG=debug` (to
  stderr).
- **Config location:** Aurelia stores its session, config, caches and launch logs under
  `~/.config/Aurelia` by default. Set **`AURELIA_CONFIG_DIR`** to relocate them, useful for
  an embedding driver (e.g. Heroic) that needs Aurelia's state isolated from a user's
  standalone install.
- **`AURELIA_DIAGNOSE_INSTALL=1`:** opt-in diagnostic mode for the
  [Windows Steam runtime](Usage-Windows-Steam-Runtime) install/repair flow, which runs the installer
  with verbose `WINEDEBUG` and captures output to a timestamped log under
  `~/.config/Aurelia/logs/`. No effect on normal game launches.

`<APP_ID>` is the numeric Steam application id (visible via `aurelia list`).
