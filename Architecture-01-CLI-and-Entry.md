# CLI Surface & Entry Flow (`main.rs` / `lib.rs`)

This page documents Aurelia's **command-line surface** and **process entry flow**:
the `aurelia` binary's `main.rs` and the crate root `lib.rs`. It is the user-facing
API of the project and the single dispatch point from which every other subsystem
(auth, library, install, **launch**, proton, luxtorpeda, cloud, workshop, etc.) is
reached.

> Integration note (read first if you are wiring in `umu-launcher`): the launch path
> starts at the `Play` subcommand → `cmd_play` → `SteamClient::play_game` → the
> staged **launch pipeline**. See [Launch-relevant notes](#6-launch-relevant-notes).

---

## 1. Purpose & role

`lib.rs` is the crate root. It is tiny. It does nothing but declare the public
module tree that the rest of the codebase (and `main.rs`) consumes:

| Module | Dir | Contents |
|---|---|---|
| `compat` | `src/compat/` | Optional runtimes and process bookkeeping: `anticheat` (Proton EAC/BattlEye runtimes), `luxtorpeda`, `plugin`, `proton` (runtime discovery + install), `running` (games launched via `aurelia play`), `umu` |
| `core` | `src/core/` | `acf`, `atomic` (crash-safe file writes), `config` (launcher/user config, session, caches, dirs), `error`, `locale`, `models` (see [§4](#4-key-types-structs-enums)), `net`, `secret` (redacted tokens), `session_crypto`, `utils` (Wine prefix paths, `ensure_steam_running`, etc.) |
| `infra` | `src/infra/` | `logging` and `runners` (the `Runner` trait and its impls) |
| `launch` | `src/launch/` | **Staged launch pipeline** (see [§6](#6-launch-relevant-notes)), plus `dll_provider_resolver`, `fixups`, `game_process` (child or UAC-elevated game process), `launch_script`, `shaders`, `validators` |
| `library` | `src/library/` | Owned+installed library merge and app filters (`mod.rs`), `backlog`, `cloud_sync`, `collections`, `depot_browser`, `local_library`, `relocate` |
| `steam_client` | `src/steam_client.rs` + `src/steam_client/` | The `SteamClient` facade over `steam-vent` |
| `web` | `src/web/` | `cm_list`, `discovery`, `openid`, `store` (storefront HTTPS), `web_session`, `web_token` |

Module list: `src/lib.rs:3`. The older flat names (`aurelia::config`, `aurelia::proton`, …) used below refer to the same code under these directories.

`main.rs` (~5051 lines) is the **CLI definition + dispatcher + command handlers**.
It declares the clap command tree, runs `main()`/`async_main()`, and contains every
`cmd_*` handler. Handlers are thin: they build a `SteamClient`, resolve config, call
into the library modules above, and render output (plain text or `--json`). Several
private submodules live alongside it:

- `mod output` (`#[macro_use]`, `src/main.rs:6`, file `src/core/output.rs`): `cli_println!`,
  `cli_print!`, `cli_eprintln!` macros used everywhere for output, the shared stdin line
  reader (`read_line_opt`) and `user_path` (relative paths against the client's cwd).
- `mod daemon` (`src/main.rs:7`, dir `src/daemon/`): background session daemon +
  thin-client forwarding.
- `mod proc_admin` (`src/main.rs:9`, file `src/compat/proc_admin.rs`): `kill` / daemon
  process management.
- `mod steam_urls` (`src/main.rs:11`, file `src/web/steam_urls.rs`).
- `mod cli` (`src/cli.rs`): the clap tree; `mod commands` (`src/commands/`): the `cmd_*`
  handlers.

---

## 2. CLI command tree

Top-level CLI struct: `Cli` at `src/main.rs:36`. The `Command` enum is at
`src/main.rs:50`. Global flags apply to **every** subcommand:

| Global flag | Definition | Effect |
|---|---|---|
| `--json` | `src/main.rs:41` | Emit results (and errors) as JSON on stdout |
| `-v`/`--verbose` (repeatable) | `src/cli.rs` | Default logs warnings/errors only. `-v` adds progress/debug, `-vv` unmutes the Steam networking stack at debug. `-vvv` is trace for everything else but keeps `steam_vent` at debug, since its traces can dump tokens. Forwarded commands are logged at the caller's level via the daemon relay. `RUST_LOG`/`AURELIA_LOG` override for local runs |

A bare `aurelia` (no subcommand) prints an ASCII banner + full long help
(`print_banner_and_help`, `src/main.rs:24`).

### Auth & account

| Command | Key flags | Handler |
|---|---|---|
| `login` | `-u/--username`, `-p/--password`, `-g/--guard`, `--qr`, `--code`/`--pin`, `--health`, `--reconnect` | `cmd_login` `src/main.rs:1207` (+ `cmd_login_qr` 1294, `cmd_login_json` 1348, `cmd_login_health` 1467, `cmd_login_reconnect` 1485) |
| `logout` | | `cmd_logout` `src/main.rs:1453` |
| `account` | | `cmd_account` `src/main.rs:1733` |
| `wallet` | | `cmd_wallet` `src/main.rs:2078` |

`login` enum variant: `src/main.rs:52`. Password may come from `AURELIA_PASSWORD`.
An empty username (typed empty, or stdin closed) stops the login with `no Steam username
given` before the password prompt. `--qr` logs in via Steam Mobile QR. `--code`/`--pin`
enters a Guard code interactively: the line is read through `output::read_line_opt`, never
by steam-vent itself. `--health`/`--reconnect` are daemon-oriented.

`logout` (`cmd_logout`, `src/commands/auth.rs`) first revokes the stored refresh token at
Steam (`SteamClient::revoke_refresh_token`, `Authentication.RevokeToken` with a permanent
revoke, over the logged-on connection or an anonymous one, bounded to 20 s), then deletes
`session.json` whatever the outcome (an unreadable session is deleted too), so logout
succeeds even when the revoke fails: `--json` reports
`{"logged_out": true, "token": "revoked"|"none"|"not_revoked"}` plus `token_error` on
failure, plain mode warns on stderr when Steam did not revoke the token.

### Library & info

| Command | Key flags | Handler |
|---|---|---|
| `list` | `-i/--installed`, `-s/--search`, `--online`, `--check-updates` | `cmd_list` `src/main.rs:1562` |
| `info <app_ids...>` | `--extended`, `--no-cache`, `-l/--lang` | `cmd_info` `src/main.rs:3043` |
| `available <app_id>` | | `cmd_available` `src/main.rs:2607` |
| `dlc <app_id>` | | `cmd_dlc` `src/main.rs:3371` |
| `achievements <app_id>` | `-l/--lang` | `cmd_achievements` `src/main.rs:3451` |
| `depots <app_id>` | | `cmd_depots` `src/main.rs:3510` |
| `launch-options <app_id>` | | `cmd_launch_options` `src/main.rs:3546` |
| `branches <app_id>` | | `cmd_branches` `src/main.rs:3005` |
| `set-branch <app_id> <branch>` | | `cmd_set_branch` `src/main.rs:3025` |
| `image <app_id>` | `-o/--output`, `-f/--force` | `cmd_image` `src/main.rs:3595` |
| `inventory <app_id>` | `--context` (default 2) | `cmd_inventory` `src/main.rs:2052` |

### Install / update / verify / disk management

| Command | Key flags | Handler |
|---|---|---|
| `install <app_id>` | `-p/--platform`, `--restart-steam`, `--dry-run`, plus subcommands `install list`, `install stop <app_id>` | `cmd_install` `src/main.rs:2217` (`cmd_install_dry_run` 2308, `cmd_install_list` 2388, `cmd_install_stop` 2350) |
| `update [app_id]` | (omit id ⇒ list updatable) | `cmd_update` `src/main.rs:2645` / `cmd_check_updates` 2659 |
| `verify <app_id>` | | `cmd_verify` `src/main.rs:2633` |
| `uninstall <app_id>` | `--delete-prefix` | `cmd_uninstall` `src/main.rs:2464` |
| `move <app_id> <library>` | `--restart-steam` | `cmd_move` `src/main.rs:2482` |
| `relink <app_id> <library>` | `--restart-steam` | `cmd_relink` `src/main.rs:2547` |
| `import <app_id> <library>` | `-p/--platform`, `--restart-steam` | `cmd_import` `src/main.rs:2573` |

`--restart-steam` on `install` (DLC), `move`, `relink`, `import` and `enable`/`disable` stops
the host Steam client around the change and starts it again, on Windows and Linux, even if
the operation fails (`with_steam_stopped` / `settle_with_restart`, `src/commands/common.rs`).

`install` uses the args-conflict-with-subcommands pattern (`InstallArgs`
`src/main.rs:596`, `InstallAction` 615): a positional `app_id` installs, while
`list`/`stop` subcommands manage in-flight installs.

### Launch / running (see [§6](#6-launch-relevant-notes))

| Command | Key flags | Handler |
|---|---|---|
| `play <app_id>` | `-p/--proton <runner>`, `-w/--windows`, `-n/--native-engine`, `-u/--umu`, `-x/--script`, `-X/--no-script`, `-s/--steam`, `-N/--no-update` (alias `--noupdate`) | `cmd_play` `src/main.rs:2725` |
| `stop [app_id]` | `--force` | `cmd_stop` `src/main.rs:2853` |
| `running` | | `cmd_running` `src/main.rs:2832` |

### DLC enable/disable

| Command | Key flags | Handler |
|---|---|---|
| `enable <app_id>` | `--restart-steam` | `cmd_set_dlc(.., true, ..)` `src/main.rs:2948` |
| `disable <app_id>` | `--restart-steam` | `cmd_set_dlc(.., false, ..)` |

### Cloud saves (`CloudCommand` `src/main.rs:475`)

| Command | Key flags | Handler |
|---|---|---|
| `cloud sync <app_id>` | `--up`, `--down`, `--path`, `--resolve cloud\|local` | `cmd_cloud_sync` `src/main.rs:4153` |
| `cloud list <app_id>` | | `cmd_cloud_list` `src/main.rs:4263` |

### Workshop (`WorkshopCommand` `src/main.rs:499`)

`workshop browse <app_id>` (`-s/--search`, `--sort`, `--count`, `--cursor`, `--tag`),
`info <ids...>`, `list <app_id>`, `install <ids...>` (`--no-recurse`),
`uninstall <ids...>`, `subscribe <ids...>` (`--install`, `--no-recurse`),
`unsubscribe <ids...>`, `status <app_id>`, `rate <id> up|down`,
`comments <id>` (`--count`, `--start`), `comment <id> <text>`.
Handlers `cmd_workshop_*` `src/main.rs:4316`–4710.

### Friends & chat

`friends` (default `list`), `friends search|add <user>`, `friends remove <steamid>`
(`FriendsCommand` `src/main.rs:414`, handlers 1789–1880). Since v0.1.38, `friends search` is
an alias of the top-level `user <user>` command (`cmd_user`, `src/commands/social.rs`), and
`wishlist [user]` / `wishlist add|remove <app_id>` live in `src/commands/store.rs`. User
arguments are resolved over the CM by `resolve_user_ident` (`src/commands/common.rs`) via
`steam_client::ident`.
`chat send <steamid> <message...>`, `chat history <steamid>` (`--count`),
`chat open <steamid>` (interactive) (`ChatCommand` `src/main.rs:453`, handlers
1892–2052).

### Market (`MarketCommand` `src/main.rs:427`)

`market price <app_id> <name>` (`--currency`), `market search [query]`
(`--app-id`, `--count`), `market listings`. Handlers 2098–2153. Price/search are
login-free (call `aurelia::steam_client::market_*` directly).

### Config (`ConfigCommand` `src/main.rs:327`)

| Command | Key flags | Handler |
|---|---|---|
| `config show` | | `cmd_config_show` `src/main.rs:3650` |
| `config protons` | | `cmd_config_protons` `src/main.rs:3713` |
| `config presence [online\|offline]` | | `cmd_config_presence` `src/main.rs:3660` |
| `config language [lang]` (alias `lang`) | | `cmd_config_language` `src/main.rs:3688` |
| `config country [cc]` (alias `cc`) | | `cmd_config_country` `src/commands/config.rs` (v0.1.37-2) |
| `config game <app_id>` | `--proton`, `--clear-proton`, `--platform`, `--native-engine`, `--no-native-engine`, `--launch-options`, `--no-launch-options` | `cmd_config_game` `src/main.rs:3757` |
| `config download-limit [kbit\|off]` | | `cmd_config_download_limit` `src/commands/config.rs` |
| `config anticheat-auto-install [on\|off]` | | `cmd_config_anticheat_auto_install` `src/commands/config.rs` |

`config download-limit` sets `LauncherConfig.download_limit_kbit`, one cap for all game
downloads together in kbit/s (8000 = 1 MB/s). `parse_download_limit` (`src/cli.rs`) accepts
a number or `off`/`none`/`unlimited` (stored as `0`, no limit). Running downloads pick up a
change within seconds. `config anticheat-auto-install` toggles
`LauncherConfig.anticheat_auto_install` (default on): whether `play` downloads a missing
Proton EasyAntiCheat/BattlEye runtime before a Proton launch of a game that ships one.

`config game` persists **per-game launch settings** (forced Proton version, platform
preference, and the luxtorpeda runner toggle), which is directly relevant to launch (see §6).

### Proton runtimes (`ProtonCommand` `src/cli.rs:657`)

`proton list` (`--installed`), `proton install <version>`, `proton uninstall
<version>`, `proton default <version>`. Handlers `cmd_proton_*` in
`src/commands/runtimes.rs`. All call into `aurelia::compat::proton` (`src/compat/proton.rs`). `proton anticheat eac|battleye` (`AntiCheatArg`,
handler `cmd_proton_anticheat` in `src/commands/runtimes.rs`) installs the Proton
EasyAntiCheat or BattlEye runtime (`aurelia::compat::anticheat::AntiCheat`).

### luxtorpeda native-engine plugin (`LuxtorpedaCommand` `src/cli.rs:714`)

`luxtorpeda enable|disable|install|update|status|uninstall`, and `luxtorpeda path
[dir] [--clear]` (use an external install). Handlers `cmd_luxtorpeda_*`
in `src/commands/plugins.rs`. They call into `aurelia::compat::luxtorpeda`
(`src/compat/luxtorpeda.rs`).

### Daemon & process control

| Command | Key flags | Handler |
|---|---|---|
| `daemon` (bare) | `--socket` | becomes the server: `daemon::run_server` (intercepted in `async_main`, `src/main.rs:795`) |
| `daemon stop [pid]` | | `cmd_daemon_stop` `src/main.rs:2894` |
| `daemon list` | | `cmd_daemon_list` `src/main.rs:2922` |
| `kill` | | `cmd_kill` `src/main.rs:2877` |

`DaemonCommand` enum: `src/main.rs:316`.

`kill` and `daemon list`/`stop` recognise a daemon process by parsing its argv with the
same clap `Cli` (`cmd_is_daemon`, `src/compat/proc_admin.rs`): only a bare `daemon` counts,
also behind global flags like `-v daemon`, while `daemon list`/`stop` invocations do not.
Each config directory gets its own daemon: with a non-default `AURELIA_CONFIG_DIR` the
socket (or Windows pipe) name carries a hash of that directory, and a daemon refuses a
client whose config dir differs. `AURELIA_DAEMON_IDLE_TIMEOUT` (minutes, `0` off) makes an
idle daemon exit. See [Daemon](Architecture-13-Daemon).

---

## 3. Entry flow

```
main()  (src/main.rs:30)
  └─ spawns "aurelia-main" thread w/ 32 MiB stack (the per-command future + the
     Steam auth path is deep; debug builds overflow the default ~1 MiB stack)
       └─ builds a multi-thread Tokio runtime (16 MiB thread stacks)
            └─ block_on(async_main())
```

`async_main()` (`src/main.rs:133`):

1. `Cli::try_parse()`. A bare `aurelia` (MissingSubcommand) prints banner + long help
   and exits 0. All other parse errors keep clap's default rendering/exit codes
   (`src/main.rs:134`).
2. Init logging to **stderr** so stdout stays clean for `--json`
   (`aurelia::infra::logging::init_cli_logging(cli.verbose)`, `src/main.rs:157`; a bare
   `daemon` uses `init_daemon_logging`).
3. **Daemon server interception**: a bare `daemon` (with `command: None`) becomes the
   shared-session server via `daemon::run_server().await` and never forwards
   (`src/main.rs:170`).
4. **Thin-client forwarding**: unless the command `must_run_locally` (see below) or
   `AURELIA_NO_DAEMON` is set, the command is forwarded to a running daemon
   (auto-spawned if needed) so it runs against the single shared Steam session, via
   `daemon::client::try_forward()` (`src/main.rs:184`). On a returned exit code the
   process exits directly (to avoid a stdin-forwarding hang).
5. Otherwise run locally: `run_and_report(cli).await` then `std::process::exit(code)`.

`must_run_locally` (`src/main.rs:71`): interactive `login` (needs the real tty to
mask the password, as forwarding would echo it), `login --web-token` (only writes the
session file, and the token may come from `AURELIA_WEB_TOKEN`), the `steam-runtime`
`install`/`repair`/`uninstall`/`login`/`stop` flows (they open GUI windows and need the
caller's display env), `duplicates` (a local disk scan), `capabilities`, plus `kill` and
`daemon stop|list` (manage local OS processes and must never forward to a daemon they may
terminate). `login --json`/`--health`/`--reconnect` still forward.

**Dispatch.** `run(cli)` (`src/main.rs:319`) first calls
`aurelia::config::ensure_config_dirs()`, then `absolutize_path_args(&mut cli.command)`
(`src/main.rs:261`), which turns relative path arguments into absolute ones with
`output::user_path`: `play --proton`/`--script`, `image -o`, the `library` of
`move`/`relink`/`import`, `install`/`downgrade --library`, `cloud sync --path`,
`luxtorpeda path`/`umu path`, `config game --proton`/`--launch-script` and
`config steam-runtime-runner`. A `--proton` or runner value without a `/` or `\` is a
runtime name and stays as is. Inside the daemon the base is the forwarding client's
working directory (sent in the request header), otherwise the process's own. Then a
single big `match cli.command`
maps every variant to its `cmd_*` handler, threading `json` through. Error/exit-code
handling is centralized:

- `run_and_report` (`src/main.rs:228`) → 0 on `Ok`. Otherwise it classifies the error
  chain with `core::error::classify` and prints it as a JSON line
  (`{"error", "type", "hint"?, "retry_after_seconds"?}`) or `Error: ...`, then returns
  `ErrorKind::exit_code()`: 75 for `rate_limited`, 77 for `auth_required`, 1 otherwise
  (since v0.1.37-2, see [Exit codes](Usage-Exit-Codes-and-Logging)).
- `run_argv(argv)` (`src/main.rs:204`) is the **daemon's** entry point for a forwarded
  command. It re-parses argv and routes `--help`/`--version` to exit 0, parse errors
  to exit 2.

**Client / config / session construction** (helpers near `src/main.rs:1109`):

- `restored_client()` (`src/main.rs:1113`): if running **inside** the daemon, returns
  a cheap client over the **shared connection** (`daemon::shared_restored_client()`,
  no re-logon). Otherwise `SteamClient::new()` + `restore_session()` from the stored
  refresh token.
- `authed_client()` (`src/main.rs:1130`): `restored_client()` + an
  `is_authenticated()` guard ("not logged in: run `aurelia login`").
- `load_library()` (`src/main.rs:1139`): merges owned games (or cache, or the host
  Steam client's local caches via `aurelia::local_library`) with
  `scan_installed_app_info()` through `aurelia::library::build_game_library`.
- `merge_family_shared()` (`src/main.rs:1169`) and `find_game()` (`src/main.rs:1198`).

Output helpers: `print_json` (1083), `print_json_line` (1091, for NDJSON streams),
`eprint_json_line` (1102, intermediate events to stderr so stdout holds one terminal
JSON object).

---

## 4. Key types, structs, enums

Defined in `main.rs`:

| Type | Location | Description |
|---|---|---|
| `Cli` | `src/main.rs:36` | Top-level clap parser that holds `command`, global `json`, `verbose` |
| `Command` | `src/main.rs:50` | All top-level subcommands |
| `DaemonCommand` / `ConfigCommand` / `ProtonCommand` / `LuxtorpedaCommand` / `FriendsCommand` / `MarketCommand` / `ChatCommand` / `CloudCommand` / `WorkshopCommand` | 316, 327, 369, 388, 414, 427, 453, 475, 499 | Per-group subcommand enums |
| `InstallArgs` / `InstallAction` | 596 / 615 | `install`'s positional-vs-subcommand args |
| `PlatformArg` | 623 | `windows`/`linux`, with `impl From<PlatformArg> for DepotPlatform` (698) |
| `ChatPresenceArg` | 629 | maps to `aurelia::config::ChatPresence` |
| `CloudResolve` | 645 | maps to `aurelia::cloud_sync::ConflictPolicy` |
| `WorkshopSort` | 663 | maps to `EPublishedFileQueryType` via `query_type()` (679) |
| `VoteArg` | 693 | thumbs up/down |
| `InstallGuard` + `ACTIVE_INSTALLS`/`active_installs()` | 2196 / 2188 / 2190 | Process-global registry of in-flight installs (`HashMap<u32, Arc<RwLock<DownloadState>>>`). RAII guard registers on start, removes on drop. Lets `install list`/`install stop` (served on other daemon connections) reach a running install's abort flag |
| `LOGIN_TIMEOUT` | 1311 | 120 s bound per login attempt |
| `BANNER` | 20 | ASCII banner (`include_str!`) |

Imported from the crate (used pervasively in handlers): `SteamClient`, `SharedApp`,
`StoreAppInfo` (`aurelia::steam_client`, `src/main.rs:18`), `DepotPlatform`,
`DownloadProgress`, `DownloadState`, `LibraryGame`
(`aurelia::models`, `src/main.rs:15`), and config loaders
(`load_launcher_config`, `load_user_configs`, `load_session`, caches) from
`aurelia::config` (`src/main.rs:10`).

---

## 5. Cross-module interactions

Which subsystem each command path reaches (file paths are repo-relative):

| Command path | Calls into |
|---|---|
| `login`/`logout`/`account` | `SteamClient` auth (`src/steam_client/`), `aurelia::core::config` (session) |
| `list`/`info`/`dlc`/`depots`/etc. | `aurelia::library`, `aurelia::library::local_library`, `aurelia::web::store`, `SteamClient` (PICS/StoreBrowse) |
| `install`/`update`/`verify` | `SteamClient::install_game` (`src/steam_client/install.rs`) / `update_game` / `verify_game` (`src/steam_client/launch.rs`), depot download driver, `DownloadState` registry |
| `uninstall`/`move`/`relink`/`import` | `aurelia::library::relocate` (`src/library/relocate.rs`), `SteamClient` |
| **`play`** | **`SteamClient::play_game`** (`src/steam_client/launch.rs:286`) → launch pipeline (§6) |
| `stop`/`running` | `aurelia::compat::running` (`src/compat/running.rs`) |
| `cloud …` | `aurelia::library::cloud_sync` (`src/library/cloud_sync.rs`), `SteamClient` |
| `workshop …` | `SteamClient` workshop methods, depot browser |
| `friends`/`chat`/`user`/`wishlist` | `SteamClient` (`steam_client::ident`, `profile`, `wishlist`, friends roster). The Community `?xml=1` lookup (`resolve_steam_id`) was removed in v0.1.38 |
| `price`/`search`/`deals`/`similar`/`players`/`events` | `SteamClient` `StoreBrowse` / `StoreQuery` / player-count / marketing-message RPCs (`steam_client::storequery`, `players`, `events`), handlers in `src/commands/store.rs` |
| `news`/`reviews` | `aurelia::web::discovery` (public web endpoints, no session) |
| `market …` | `steam_client/market.rs`, re-exported from `aurelia::steam_client` (`market_price`/`market_search` login-free; `inventory_via`/`wallet_via`/`my_listings_via` over a web session) |
| `proton …` | `aurelia::compat::proton` (`src/compat/proton.rs`), `aurelia::compat::anticheat` |
| `luxtorpeda …` | `aurelia::compat::luxtorpeda` (`src/compat/luxtorpeda.rs`) + `aurelia::core::config` (toggle) |
| `config …` | `aurelia::core::config` (`LauncherConfig`, `GameRunner`, per-game configs) |
| `daemon`/`kill` | `mod daemon` (`src/daemon/`), `mod proc_admin` (`src/compat/proc_admin.rs`, included by `main.rs`) |

The daemon (`src/daemon/`) wraps almost everything: `restored_client` returns the
shared client inside the daemon (`shared_restored_client`, `src/daemon/mod.rs:479`),
and `try_forward` (`src/daemon/client.rs:27`) is the client side. `run_argv`
(`src/main.rs:204`) is invoked server-side per forwarded command.

---

## 6. Launch-relevant notes

This is the section to plan **`umu-launcher`** integration against.

### Where launch is wired

```
play <app_id> [--proton R] [--windows] [--native-engine] [--steam] [--no-update]
  → cmd_play                          src/main.rs:2725
      → authed_client() / find_game()
      → require_licence(): owned list → Steam Family list → ownership ticket;
        none → TypedError access_denied, nothing updated or spawned
                                                           src/commands/common.rs
      → (pre-launch update; mandatory for Family-Shared)   src/main.rs:2759
      → resolve runner selection (see below)               src/main.rs:2794-2806
      → SteamClient::play_game(game, proton_path, user_config,
                               force_windows, native_engine, steam)
                                       src/main.rs:2814 ; impl src/steam_client/launch.rs:8
          → picks the LaunchInfo entry (prefers an installed Windows/Proton target
            when a Proton runner is requested)              src/steam_client/launch.rs:38-94
          → (optional Cloud sync-down)                      src/steam_client/launch.rs:101
          → branch:
              native_windows ⇒ spawn_windows_native(...)    src/steam_client/process.rs:291
              else           ⇒ spawn_game_process(...)      src/steam_client/process.rs:345
                                  → builds PipelineContext, runs
                                    LaunchPipeline::with_default_stages()
                                                            src/steam_client/process.rs:355-377
          → records the running game (src/running.rs), waits for exit,
            (optional Cloud sync-up)                        src/steam_client/launch.rs:150-181
```

The **staged pipeline** lives under `src/launch/` (`pipeline.rs` +
`stages/`: `resolve_game`, `resolve_profile`, `resolve_components`,
`resolve_dll_providers`, `prepare_prefix`, `build_environment`, `build_command`,
`spawn_process`, `preflight`, `finalize`). `spawn_game_process` is the single
hand-off from the `SteamClient` facade into that pipeline
(`src/steam_client/process.rs:375`). **A umu-launcher integration most naturally
plugs in either as a new runner branch in `play_game` or, preferably, inside the
pipeline's command/spawn stages (`build_command` / `spawn_process`)**. The pipeline
already receives `proton_path`, `force_native_engine`, `steam_enabled`,
`launch_info`, and `user_config` via `PipelineContext`
(`src/steam_client/process.rs:358-365`).

> Note: `play_game` currently routes Proton launches through
> `spawn_game_process` → the pipeline. There is also a legacy ad-hoc path,
> `internal_legacy_launch_adhoc` (`src/steam_client/process.rs:384`), marked
> for removal. Do **not** build on it.

### `play`'s flags and how they map to the launch call

`Play` variant: `src/main.rs:130`. `cmd_play` signature: `src/main.rs:2725`.

| Flag | Field | Behaviour |
|---|---|---|
| `-p/--proton <R>` | `proton` | Force a specific Proton/Wine runner (Linux only, implies Windows target). Highest precedence in runner resolution |
| `-w/--windows` | `windows` | Run the Windows exe directly, **no** Proton/Wine layer. Rejected on Linux (`src/main.rs:2741`) and always implied on Windows. If the spawn fails with `ERROR_ELEVATION_REQUIRED` (740), `spawn_windows_native` retries once through UAC (`ShellExecuteExW` with `runas`, `src/launch/game_process.rs`); the elevated game gets no `SteamAppId` or per-game env and relies on `steam_appid.txt` |
| `-n/--native-engine` | `native_engine` | Route through the luxtorpeda native-engine plugin. **Linux-only** (rejected otherwise, `src/main.rs:2734`). `conflicts_with` `--proton`/`--windows` (`src/main.rs:141`) |
| `-s/--steam` | `steam` | Bridge to the host Steam client (started silently if absent) so Steamworks online features work. **Forced on for Family-Shared games** and games whose licence couldn't be confirmed (`forced_steam_reason`, `src/steam_client/launch.rs`); `--json` then reports `steam_forced` |
| `-N/--no-update` (alias `--noupdate`) | `no_update` | Skip the pre-launch update check. **Ignored for Family-Shared games** (update is mandatory, `src/main.rs:2754`) |

### Runner / Proton resolution order (`cmd_play`, `src/main.rs:2794-2806`)

1. `force_windows = windows || cfg!(windows)` → native, no Proton.
2. Proton path resolution (`proton_path`, passed to `play_game`):
   - explicit `--proton` flag, else
   - the game's stored `forced_proton_version` (per-game config), else
   - when the game prefers Windows (`platform_preference == "windows"`), the global
     `launcher_config.proton_version`.
   - `None` ⇒ run natively.
3. `native_engine` flag is passed through separately as `force_native_engine`.

Inside `play_game`, if the chosen `LaunchInfo.target == WindowsProton` and no path was
supplied, it falls back to `launcher_config.proton_version`
(`src/steam_client/launch.rs:85-93`).

### Per-game launch config (`config game`, also feeds launch)

`cmd_config_game` (`src/main.rs:3757`) persists, per app id, into
`LauncherConfig.game_configs` (`aurelia::config`):

- `--proton <name>` / `--clear-proton` → `forced_proton_version` (consumed at
  `src/main.rs:2798`).
- `--platform windows|linux` → `platform_preference` (consumed at `src/main.rs:2799`).
- `--native-engine` / `--no-native-engine` → `GameRunner::Luxtorpeda` vs
  `GameRunner::Auto` (`src/main.rs:3789-3794`).

So both `aurelia play --proton …`/`--native-engine` (one-shot) **and**
`aurelia config game … --proton/--native-engine` (persistent) are inputs to the same
runner decision. Any new `umu` runner would want a parallel one-shot flag on `play`
and a persistent toggle on `config game`, plus a `GameRunner` variant in
`aurelia::config`.

### Other launch touchpoints

- **Pre-launch update**: `cmd_play` runs `check_for_updates` + `update_game` before
  launching (mandatory for Family-Shared, best-effort otherwise) at `src/main.rs:2759`.
- **Cloud sync** wraps the spawn inside `play_game`
  (`src/steam_client/launch.rs:101` down, `:164` up).
- **Running registry**: `aurelia::running::record_launch` / `clear`
  (`src/steam_client/launch.rs:150,161`) is what `aurelia stop`/`running`
  (`cmd_stop` `src/main.rs:2853`, `cmd_running` 2832) read. The per-game Wine prefix
  recorded there (`compatdata` only) bounds what `stop` may kill.
- **Steam-running prerequisite**: `crate::utils::ensure_steam_running()` is invoked on
  Linux when Steam integration is enabled (`src/steam_client/launch.rs:25`).
