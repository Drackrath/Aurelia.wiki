# CLI Surface & Entry Flow (`main.rs` / `app/` / `lib.rs`)

This page documents Aurelia's **command-line surface** and **process entry flow**:
the `aurelia` binary's `main.rs`, the binary-only `src/app/` tree and the crate root `lib.rs`. It is the user-facing
API of the project and the single dispatch point from which every other subsystem
(auth, library, install, **launch**, proton, luxtorpeda, cloud, workshop, etc.) is
reached.

> Integration note (read first if you are wiring in `umu-launcher`): the launch path
> starts at the `Play` subcommand → `cmd_play` → `SteamClient::play_game` → the
> staged **launch pipeline**. See [Launch-relevant notes](#6-launch-relevant-notes).

---

## 1. Purpose & role

`lib.rs` is the crate root. It is tiny. It does nothing but declare the public
module tree that the rest of the codebase (and the binary under `src/app/`) consumes:

| Module | Dir | Contents |
|---|---|---|
| `compat` | `src/compat/` | Optional runtimes and process bookkeeping: `anticheat` (Proton EAC/BattlEye runtimes), `luxtorpeda`, `mapping` (Steam `CompatToolMapping` checks), `plugin`, `proc_admin` (find and kill aurelia processes), `proton` (runtime discovery + install), `running` (games launched via `aurelia play`), `umu` |
| `core` | `src/core/` | `acf`, `atomic` (crash-safe file writes), `config` (launcher/user config, session, caches, dirs), `error`, `locale`, `models` (see [§4](#4-key-types-structs-enums)), `net`, `secret` (redacted tokens), `session_crypto`, and the topical helper modules: `paths` (Wine prefix and library paths), `runner` (runner resolution, `build_runner_command`), `steam_host` (`ensure_steam_running`, etc.), `fsutil`, `time`, `dll_overrides`, `dll_symlinks`, `components`, `sysinfo` |
| `launch` | `src/launch/` | **Staged launch pipeline** (`pipeline`, `context`, `stages`, see [§6](#6-launch-relevant-notes)), `runners` (the `Runner` trait and its impls), plus `diagnostics`, `dll_provider_resolver`, `error`, `fixups`, `game_process` (child or UAC-elevated game process), `launch_script`, `shaders`, `summary`, `validators` |
| `library` | `src/library/` | Owned+installed library merge and app filters (`mod.rs`), `backlog`, `cloud_sync`, `collections`, `depot_browser`, `local_library`, `relocate` |
| `logging` | `src/logging/` | CLI/daemon tracing setup (`cli`), the daemon log `relay`, per-launch `session` logs, `event_log`, `wine_capture` |
| `steam_client` | `src/steam_client/` (root in `mod.rs`) | The `SteamClient` facade over `steam-vent` |
| `web` | `src/web/` | `cm_list`, `discovery`, `openid`, `store` (storefront HTTPS), `web_session`, `web_token` |

Module list: `src/lib.rs:3`.

`main.rs` is eight lines: it declares `mod app` (`#[macro_use]`, for the output macros) and
calls `app::run::main()`. Everything else that belongs to the binary only lives in
`src/app/` (`src/app/mod.rs`):

- `mod output` (`#[macro_use]`, file `src/app/output.rs`): `cli_println!`, `cli_print!`,
  `cli_eprintln!`, `cli_eprint!` macros used everywhere for output, the shared stdin line
  reader (`read_line_opt`) and `user_path` (relative paths against the client's cwd).
- `mod cli` (dir `src/app/cli/`): the clap tree. `mod.rs` holds `Cli`, `Command`,
  `DaemonCommand` and `LoginArgs`; the per-group enums and arg structs sit in `args.rs`
  (value enums), `cloud.rs`, `compat.rs` (Proton, steam-runtime, luxtorpeda, umu, scripts),
  `config.rs`, `depots.rs`, `install.rs`, `library.rs`, `social.rs` and `workshop.rs`, all
  re-exported from `mod.rs`.
- `mod commands` (dir `src/app/commands/`): the `cmd_*` handlers, one file per domain, with
  the install handlers split further into `install/` (`run.rs`, `control.rs`, `update.rs`,
  `manifests.rs`, `relocate.rs`, `duplicates.rs`). Handlers are thin: they build a
  `SteamClient`, resolve config, call into the library modules above, and render output
  (plain text or `--json`).
- `mod daemon` (dir `src/app/daemon/`): background session daemon + thin-client forwarding.
- `mod run` (`src/app/run.rs`): `main()`/`async_main()`, the forwarding gate and the
  dispatch `match`.
- `mod steam_urls` (`src/app/steam_urls.rs`): store and artwork URL builders for `--json`.

`kill` and the daemon process management use the library module
`aurelia::compat::proc_admin` (`src/compat/proc_admin.rs`).

---

## 2. CLI command tree

Top-level CLI struct: `Cli` at `src/app/cli/mod.rs:37`. The `Command` enum is at
`src/app/cli/mod.rs:52`. Global flags apply to **every** subcommand:

| Global flag | Definition | Effect |
|---|---|---|
| `-j`/`--json` | `src/app/cli/mod.rs:42` | Emit results (and errors) as JSON on stdout |
| `-v`/`--verbose` (repeatable) | `src/app/cli/mod.rs:48` | Default logs warnings/errors only. `-v` adds progress/debug, `-vv` unmutes the Steam networking stack at debug. `-vvv` is trace for everything else but keeps `steam_vent` at debug, since its traces can dump tokens. Forwarded commands are logged at the caller's level via the daemon relay. `RUST_LOG`/`AURELIA_LOG` override for local runs |

A bare `aurelia` (no subcommand) prints an ASCII banner + full long help
(`print_banner_and_help`, `src/app/run.rs:14`).

### Auth & account

| Command | Key flags | Handler |
|---|---|---|
| `login` | `-u/--username`, `-p/--password`, `-g/--guard`, `--qr`, `--code`/`--pin`, `--health`, `--reconnect` | `cmd_login` `src/app/commands/auth.rs:126` (+ `cmd_login_qr` 245, `cmd_login_json` 554, `cmd_login_health` 757, `cmd_login_reconnect` 783) |
| `logout` | | `cmd_logout` `src/app/commands/auth.rs:724` |
| `account` | | `cmd_account` `src/app/commands/library.rs:452` |
| `wallet` | | `cmd_wallet` `src/app/commands/market.rs:39` |

`login` enum variant: `src/app/cli/mod.rs:54` (flags in `LoginArgs`, `:582`). Password may come from `AURELIA_PASSWORD`.
An empty username (typed empty, or stdin closed) stops the login with `no Steam username
given` before the password prompt. `--qr` logs in via Steam Mobile QR. `--code`/`--pin`
enters a Guard code interactively: the line is read through `output::read_line_opt`, never
by steam-vent itself. `--health`/`--reconnect` are daemon-oriented. Since v0.4.0
`login --json` sets a confirmation hook (`SteamClient::set_confirmation_hook`) and emits a
`{"event": "confirmation_methods", "methods": [...]}` line on stderr as soon as Steam names the
allowed Steam Guard methods (`email`, `device`, `device_confirmation`), so a driver can tell
a code prompt from a mobile-app approval while it waits.

`logout` (`cmd_logout`, `src/app/commands/auth.rs`) first revokes the stored refresh token at
Steam (`SteamClient::revoke_refresh_token`, `Authentication.RevokeToken` with a permanent
revoke, over the logged-on connection or an anonymous one, bounded to 20 s), then deletes
`session.json` whatever the outcome (an unreadable session is deleted too), so logout
succeeds even when the revoke fails: `--json` reports
`{"logged_out": true, "token": "revoked"|"none"|"not_revoked"}` plus `token_error` on
failure, plain mode warns on stderr when Steam did not revoke the token.

### Library & info

| Command | Key flags | Handler |
|---|---|---|
| `list` | `-i/--installed`, `-s/--search`, `--online`, `--check-updates` | `cmd_list` `src/app/commands/library.rs:215` |
| `info <app_ids...>` | `--extended`, `--no-cache`, `-l/--lang` | `cmd_info` `src/app/commands/info.rs:122` |
| `available <app_id>` | | `cmd_available` `src/app/commands/install/manifests.rs:6` |
| `dlc <app_id>` | `--all` (also retired DLC), `--no-cache` | `cmd_dlc` `src/app/commands/info.rs:591` |
| `achievements <app_id>` | `-l/--lang` | `cmd_achievements` `src/app/commands/info.rs:885` |
| `depots <app_id>` | | `cmd_depots` `src/app/commands/info.rs:954` |
| `depots files <app_id> <depot_id>` | `-m/--manifest`, `-b/--branch`, `-f/--filter` | `cmd_depots_command` `src/app/commands/depot.rs:16` (`cmd_depot_files` 110) |
| `depots download <app_id> <depot_id> <path>` | `-m/--manifest`, `-b/--branch`, `-o/--output`, `-f/--force` | `cmd_depots_command` (`cmd_depot_download` 153) |
| `launch-options <app_id>` | | `cmd_launch_options` `src/app/commands/info.rs:1016` |
| `branches <app_id>` | | `cmd_branches` `src/app/commands/info.rs:73` |
| `set-branch <app_id> <branch>` | | `cmd_set_branch` `src/app/commands/info.rs:93` |
| `set-language <app_id> <language>` | | `cmd_set_language` `src/app/commands/install/update.rs:38` |
| `image <app_id>` | `-o/--output`, `-f/--force` | `cmd_image` `src/app/commands/info.rs:1074` |
| `inventory <app_id>` | `--context` (default 2) | `cmd_inventory` `src/app/commands/market.rs:9` |

`list --json` reports each installed game's `size_on_disk` (the appmanifest's `SizeOnDisk`
in bytes, `null` when not installed). Since v0.4.0 `list` also shows each app's `type`
(`library_app_type`, `src/app/commands/library.rs`): `Removed` or `Delisted` from the store
status, else the store app type, else `Soundtrack` for an install under `music/`. Types,
store status and the hashed store artwork in `assets` (`library_art`) come from
`info_cache/art_cache.json` (`CachedArt`), refreshed once per 14 days per app through
`SteamClient::fetch_store_art`. All CLI tables are rendered by one helper,
`app::output::table::Table` (`src/app/output/table.rs`, PowerShell-style columns, v0.4.0).

`depots` uses the same args-conflict-with-subcommands pattern as `install` (`DepotsArgs` /
`DepotsCommand`, `src/app/cli/depots.rs`): a bare app id lists the depots, `files` lists the
files of one depot manifest (the given `--manifest`, else the current one of `--branch`,
default `public`; `--filter` is a case-insensitive `*`/`?` glob) and `download` fetches one
file from it into `--output` (default: the current directory). Both call
`SteamClient::depot_manifest_files` / `download_depot_file`
(`src/steam_client/depot_files.rs`) with the helpers in `aurelia::library::depot_browser`.

`set-language` swaps an installed game's language depots
(`SteamClient::set_game_language`, `src/steam_client/language.rs`) and reports progress like
an update; it is registered in the install registry (`InstallGuard::begin`).

### Install / update / verify / disk management

| Command | Key flags | Handler |
|---|---|---|
| `install <app_id>` | `-p/--platform`, `--restart-steam`, `--dry-run`, `-l/--library`, `--language`, plus subcommands `install list`, `install stop <app_id>` | `cmd_install` `src/app/commands/install/run.rs:44` (`cmd_install_dry_run` 429; `cmd_install_list` `src/app/commands/install/control.rs:97`, `cmd_install_stop` 8) |
| `update [app_id]` | (omit id ⇒ list updatable) | `cmd_update` `src/app/commands/install/update.rs:19` / `cmd_check_updates` 60 |
| `verify <app_id>` | | `cmd_verify` `src/app/commands/install/update.rs:6` |
| `uninstall <app_id>` | `--delete-prefix` | `cmd_uninstall` `src/app/commands/install/control.rs:239` |
| `move <app_id> <library>` | `--restart-steam`, `--unify[=destination\|source]` | `cmd_move` `src/app/commands/install/relocate.rs:5` |
| `relink <app_id> <library>` | `--restart-steam` | `cmd_relink` `src/app/commands/install/relocate.rs:148` |
| `import <app_id> <library>` | `-p/--platform`, `--restart-steam` | `cmd_import` `src/app/commands/install/relocate.rs:171` |

`--restart-steam` on `install` (DLC), `move`, `relink`, `import` and `enable`/`disable` stops
the host Steam client around the change and starts it again, on Windows, Linux and (since
v0.4.0) macOS, even if the operation fails (`with_steam_stopped` / `settle_with_restart`,
`src/app/commands/common.rs`). Since v0.4.0 `install` also needs it, while Steam runs, for
either build of a game that ships both Windows and Linux builds, so Aurelia can set or remove
the game's Steam Play tool mapping (`src/app/commands/install/windows_build.rs`, see
[04](Architecture-04-Steam-Content-Install)); without it those installs refuse.

`move --unify` (v0.4.0) settles a game that is already installed in the destination library
instead of refusing: `--unify` (`=destination`) keeps that copy and deletes this one,
`--unify=source` replaces it with this one (`UnifyArg` → `library::relocate::plan::Unify`,
see [12](Architecture-12-Cloud-Relocate)). `dlc --all` also lists retired DLC; `dlc` caches
the DLC list and ownership (`config dlc-cache`, see [04](Architecture-04-Steam-Content-Install)),
which `--no-cache` skips.

`install` uses the args-conflict-with-subcommands pattern (`InstallArgs`
`src/app/cli/install.rs:10`, `InstallAction` 47): a positional `app_id` installs, while
`list`/`stop` subcommands manage in-flight installs. `run` (`src/app/run.rs`) packs the
flags into an `InstallCommand` (`src/app/commands/install/run.rs:34`) for `cmd_install`.

`install --language <name>` installs the game in that Steam language (for example
`german`); it must be one of the languages the game offers, otherwise the install fails
before anything downloads. `install --dry-run` also reports the language choices: `--json`
adds `languages`, `default_language` and `installed_language` (`InstallPreview`,
`src/steam_client/types.rs`).

### Launch / running (see [§6](#6-launch-relevant-notes))

| Command | Key flags | Handler |
|---|---|---|
| `play <app_id>` | `-p/--proton <runner>`, `-w/--windows`, `-n/--native-engine`, `-u/--umu`, `--umu-run <PATH>`, `--umu-env KEY=VALUE`, `-x/--script`, `-X/--no-script`, `-s/--steam`, `-N/--no-update` (alias `--noupdate`) | `cmd_play` `src/app/commands/launch.rs:479` |
| `stop [app_id]` | `--force` | `cmd_stop` `src/app/commands/launch.rs:917` |
| `running` | | `cmd_running` `src/app/commands/launch.rs:895` |

### DLC enable/disable

| Command | Key flags | Handler |
|---|---|---|
| `enable <app_id>...` | `--restart-steam` | `cmd_set_dlc(&ids, true, ..)` `src/app/commands/info.rs:18` |
| `disable <app_id>...` | `--restart-steam` | `cmd_set_dlc(&ids, false, ..)` (several ids share one Steam stop/start) |

### Cloud saves (`CloudCommand` `src/app/cli/cloud.rs:10`)

| Command | Key flags | Handler |
|---|---|---|
| `cloud sync <app_id>` | `--up`, `--down`, `--path`, `--resolve cloud\|local` | `cmd_cloud_sync` `src/app/commands/cloud.rs:10` |
| `cloud list <app_id>` | | `cmd_cloud_list` `src/app/commands/cloud.rs:250` |

### Workshop (`WorkshopCommand` `src/app/cli/workshop.rs:8`)

`workshop browse <app_id>` (`-s/--search`, `--sort`, `--count`, `--cursor`, `--tag`),
`info <ids...>`, `list <app_id>`, `install <ids...>` (`--no-recurse`),
`uninstall <ids...>`, `subscribe <ids...>` (`--install`, `--no-recurse`),
`unsubscribe <ids...>`, `status <app_id>`, `rate <id> up|down`,
`comments <id>` (`--count`, `--start`), `comment <id> <text>`.
Handlers `cmd_workshop_*` in `src/app/commands/workshop.rs`.

### Friends & chat

`friends` (default `list`), `friends search|add <user>`, `friends remove <steamid>`
(`FriendsCommand` `src/app/cli/social.rs:6`, handlers in `src/app/commands/social.rs`). Since v0.1.38, `friends search` is
an alias of the top-level `user <user>` command (`cmd_user`, `src/app/commands/social.rs`), and
`wishlist [user]` / `wishlist add|remove <app_id>` live in `src/app/commands/store.rs`. User
arguments are resolved over the CM by `resolve_user_ident` (`src/app/commands/common.rs`) via
`steam_client::ident`.
`chat send <steamid> <message...>`, `chat history <steamid>` (`--count`),
`chat open <steamid>` (interactive) (`ChatCommand` `src/app/cli/social.rs:44`, handlers
`cmd_chat_*` in `src/app/commands/social.rs`).

### Market (`MarketCommand` `src/app/cli/social.rs:18`)

`market price <app_id> <name>` (`--currency`), `market search [query]`
(`--app-id`, `--count`), `market listings`. Handlers `cmd_market_*` in `src/app/commands/market.rs`. Price/search are
login-free (call `aurelia::steam_client::market_*` directly).

### Config (`ConfigCommand` `src/app/cli/config.rs:10`)

| Command | Key flags | Handler |
|---|---|---|
| `config show` | | `cmd_config_show` `src/app/commands/config.rs:10` |
| `config protons` | | `cmd_config_protons` `src/app/commands/config.rs:644` |
| `config presence [online\|offline]` | | `cmd_config_presence` `src/app/commands/config.rs:34` |
| `config language [lang]` (alias `lang`) | | `cmd_config_language` `src/app/commands/config.rs:57` |
| `config country [cc]` (alias `cc`) | | `cmd_config_country` `src/app/commands/config.rs:126` (v0.1.37-2) |
| `config game <app_id>` | `--proton`, `--clear-proton`, `--platform`, `--native-engine`, `--no-native-engine`, `--launch-options`, `--no-launch-options`, `--cloud-sync auto\|on\|off`, `--prefix <DIR>`, `--no-prefix`, `--linux-runtime auto\|none\|scout\|soldier\|sniper\|steamrt4` | `cmd_config_game` `src/app/commands/config.rs:777` (flags in `GameConfigArgs`, `src/app/cli/config.rs:186`) |
| `config download-limit [kbit\|off]` | | `cmd_config_download_limit` `src/app/commands/config.rs:539` |
| `config anticheat-auto-install [on\|off]` | | `cmd_config_anticheat_auto_install` `src/app/commands/config.rs:418` |
| `config cloud-sync [on\|off]` | | `cmd_config_cloud_sync` `src/app/commands/config.rs:385` |
| `config dlc-cache` | `--list <secs>`, `--owned <secs>` | `cmd_config_dlc_cache` `src/app/commands/config.rs:94` (v0.4.0) |
| `config platform-switch-install [play\|switch]` | | `cmd_config_platform_switch_install` `src/app/commands/config.rs:554` (v0.4.0) |
| `config linux-runtime [on\|off]` | | `cmd_config_linux_runtime` `src/app/commands/config.rs:476` (v0.4.1) |
| `config linux-runtime-auto-install [on\|off]` | | `cmd_config_linux_runtime_auto_install` `src/app/commands/config.rs:498` (v0.4.1) |

`config download-limit` sets `LauncherConfig.download_limit_kbit`, one cap for all game
downloads together in kbit/s (8000 = 1 MB/s). `parse_download_limit` (`src/app/cli/args.rs`) accepts
a number or `off`/`none`/`unlimited` (stored as `0`, no limit). Running downloads pick up a
change within seconds. `config anticheat-auto-install` toggles
`LauncherConfig.anticheat_auto_install` (default on): whether `play` downloads a missing
Proton EasyAntiCheat/BattlEye runtime before a Proton launch of a game that ships one.
`config cloud-sync` sets `LauncherConfig.enable_cloud_sync`, the global switch for the Steam
Cloud sync around `play` (`cloud sync` itself keeps working when it is off); its output also
lists the per-game overrides.

`config game` persists **per-game launch settings** (forced Proton version, platform
preference, and the luxtorpeda runner toggle), which is directly relevant to launch (see §6).
`--cloud-sync` stores a per-game override of the global cloud sync switch (`auto` clears
it; `LauncherConfig::cloud_sync_enabled` resolves the two). `--prefix <DIR>` makes the game
use `DIR` in place of its Steam compatdata folder (the Wine prefix is `DIR/pfx`), for
launches and for `cloud sync`; a relative `DIR` is resolved against the client's working
directory (`absolute_prefix_dir`). `--no-prefix` goes back to the compatdata folder.
`--linux-runtime` (v0.4.1) stores `GameConfig.linux_runtime`: `auto` follows Steam's pick,
`none` runs on the host, a named runtime forces that container (for Proton games only `none`
changes anything, Proton picks its own runtime). With `config platform-switch-install switch`,
a `--platform` change installs the pinned build right away (`install_pinned_now`,
`src/app/commands/launch.rs:373`).

`config dlc-cache` sets `dlc_list_cache_secs` / `dlc_owned_cache_secs` (0 to 30 days);
`config platform-switch-install` sets `platform_switch_install`; `config linux-runtime` and
`config linux-runtime-auto-install` set `linux_runtime` and `linux_runtime_auto_install`
(see [02](Architecture-02-Config-and-Models)).

### Proton runtimes (`ProtonCommand` `src/app/cli/compat.rs:8`)

`proton list` (`--installed`), `proton install <version>`, `proton uninstall
<version>`, `proton default <version>`, `proton mappings`. Handlers `cmd_proton_*` in
`src/app/commands/runtimes.rs`. All call into `aurelia::compat::proton` (`src/compat/proton.rs`). `proton anticheat eac|battleye` (`AntiCheatArg`,
handler `cmd_proton_anticheat` in `src/app/commands/runtimes.rs`) installs the Proton
EasyAntiCheat or BattlEye runtime (`aurelia::compat::anticheat::AntiCheat`).
`proton mappings` (`cmd_proton_mappings`) lists the host Steam client's
`CompatToolMapping` entries and marks those naming a tool Steam can no longer resolve
(`aurelia::compat::mapping`, `src/compat/mapping.rs`).

### luxtorpeda native-engine plugin (`LuxtorpedaCommand` `src/app/cli/compat.rs:67`)

`luxtorpeda enable|disable|install|update|status|uninstall`, and `luxtorpeda path
[dir] [--clear]` (use an external install). Handlers `cmd_luxtorpeda_*`
in `src/app/commands/plugins.rs`. They call into `aurelia::compat::luxtorpeda`
(`src/compat/luxtorpeda.rs`).

### Daemon & process control

| Command | Key flags | Handler |
|---|---|---|
| `daemon` (bare) | `--socket` | becomes the server: `daemon::run_server` (intercepted in `async_main`, `src/app/run.rs:156`) |
| `daemon stop [pid]` | | `cmd_daemon_stop` `src/app/commands/launch.rs:961` |
| `daemon list` | | `cmd_daemon_list` `src/app/commands/launch.rs:989` |
| `kill` | | `cmd_kill` `src/app/commands/launch.rs:941` |

`DaemonCommand` enum: `src/app/cli/mod.rs:570`.

`kill` and `daemon list`/`stop` recognise a daemon process by parsing its argv with the
same clap `Cli` (`is_daemon_argv`, `src/app/daemon/mod.rs`, passed to
`proc_admin::find_aurelia_processes`, `src/compat/proc_admin.rs`): only a bare `daemon` counts,
also behind global flags like `-v daemon`, while `daemon list`/`stop` invocations do not.
Each config directory gets its own daemon: with a non-default `AURELIA_CONFIG_DIR` the
socket (or Windows pipe) name carries a hash of that directory, and a daemon refuses a
client whose config dir differs. `AURELIA_DAEMON_IDLE_TIMEOUT` (minutes, `0` off) makes an
idle daemon exit. See [Daemon](Architecture-13-Daemon).

---

## 3. Entry flow

```
main()  (src/main.rs:6)
  └─ app::run::main()  (src/app/run.rs:20)
  └─ installs the configured proxy into the process env (install_proxy_env), then
     spawns "aurelia-main" thread w/ 32 MiB stack (the per-command future + the
     Steam auth path is deep; debug builds overflow the default ~1 MiB stack)
       └─ builds a multi-thread Tokio runtime (16 MiB thread stacks)
            └─ block_on(async_main())
```

`async_main()` (`src/app/run.rs:123`):

1. `Cli::try_parse()`. A bare `aurelia` (MissingSubcommand) prints banner + long help
   and exits 0. All other parse errors keep clap's default rendering/exit codes
   (`src/app/run.rs:124`).
2. Init logging to **stderr** so stdout stays clean for `--json`
   (`aurelia::logging::init_cli_logging(cli.verbose)`, `src/app/run.rs:152`; a bare
   `daemon` uses `init_daemon_logging`).
3. **Daemon server interception**: a bare `daemon` (with `command: None`) becomes the
   shared-session server via `daemon::run_server().await` and never forwards
   (`src/app/run.rs:156`).
4. **Thin-client forwarding**: unless the command `must_run_locally` (see below) or
   `AURELIA_NO_DAEMON` is set, the command is forwarded to a running daemon
   (auto-spawned if needed) so it runs against the single shared Steam session, via
   `daemon::client::try_forward()` (`src/app/run.rs:179`). On a returned exit code the
   process exits directly (to avoid a stdin-forwarding hang).
5. Otherwise run locally: `run_and_report(cli).await` then `std::process::exit(code)`.

`must_run_locally` (`src/app/run.rs:61`): interactive `login` (needs the real tty to
mask the password, as forwarding would echo it), `login --web-token` (only writes the
session file, and the token may come from `AURELIA_WEB_TOKEN`), the `steam-runtime`
`install`/`repair`/`uninstall`/`login`/`stop` flows (they open GUI windows and need the
caller's display env), `duplicates` (a local disk scan), `capabilities`, plus `kill` and
`daemon stop|list` (manage local OS processes and must never forward to a daemon they may
terminate). `login --json`/`--health`/`--reconnect` still forward.

**Dispatch.** `run(cli)` (`src/app/run.rs:326`) first calls
`aurelia::core::config::ensure_config_dirs()`, then `absolutize_path_args(&mut cli.command)`
(`src/app/run.rs:259`), which turns relative path arguments into absolute ones with
`output::user_path`: `play --proton`/`--script`/`--umu-run`, `image -o`, `depots download -o`, the `library` of
`move`/`relink`/`import`, `install`/`downgrade --library`, `cloud sync --path`,
`luxtorpeda path`/`umu path`, `config game --proton`/`--launch-script`/`--prefix` and
`config steam-runtime-runner`. A `--proton` or runner value without a `/` or `\` is a
runtime name and stays as is. Inside the daemon the base is the forwarding client's
working directory (sent in the request header), otherwise the process's own. Then a
single big `match cli.command`
maps every variant to its `cmd_*` handler, threading `json` through. Error/exit-code
handling is centralized:

- `run_and_report` (`src/app/run.rs:226`) → 0 on `Ok`. Otherwise it classifies the error
  chain with `core::error::classify` and prints it as a JSON line
  (`{"error", "type", "hint"?, "retry_after_seconds"?}`) or `Error: ...` (nothing more when
  the chain carries `core::error::Reported`, i.e. the command's own result line already
  said it), then returns `ErrorKind::exit_code()`: 75 for `rate_limited`, 77 for
  `auth_required`, 80-88 for `LoginDenied`, `LoginExpired`, `Timeout`, `Cancelled`,
  `InputClosed`, `DiskFull`, `Offline`, `SteamConfigMismatch` (87, new in v0.3.0) and
  `BuildNotInstalled` (88, new in v0.4.0: the platform build a launch needs is not
  installed), 1 otherwise (see [Exit codes](Usage-Exit-Codes-and-Logging)).
- `run_argv(argv)` (`src/app/run.rs:199`) is the **daemon's** entry point for a forwarded
  command. It re-parses argv and routes `--help`/`--version` to exit 0, parse errors
  to exit 2. Since v0.4.0 `--version` prints `core::version::DISPLAY`, the number and the
  release codename without the program name (for example `0.4.1 Bell Gargoyle`), in both
  `async_main` and `run_argv`.

**Client / config / session construction** (helpers in `src/app/commands/common.rs`):

- `restored_client()` (`:62`): if running **inside** the daemon, returns
  a cheap client over the **shared connection** (`daemon::shared_restored_client()`,
  no re-logon). Otherwise `SteamClient::new()` + `restore_session()` from the stored
  refresh token.
- `authed_client()` (`:127`): `restored_client()` + an
  `is_authenticated()` guard ("not logged in: run `aurelia login`").
- `load_library()` (`:178`): merges owned games (or cache, or the host
  Steam client's local caches via `aurelia::library::local_library`) with
  `scan_installed_app_info()` through `aurelia::library::build_game_library`.
- `merge_family_shared()` (`:310`) and `find_game()` (`:346`).

Output helpers (same file): `print_json` (19), `print_json_line` (30, for NDJSON streams),
`eprint_json_line` (51, intermediate events to stderr so stdout holds one terminal
JSON object).

---

## 4. Key types, structs, enums

Defined under `src/app/` (clap types in `src/app/cli/`, line numbers within the named file):

| Type | Location | Description |
|---|---|---|
| `Cli` | `src/app/cli/mod.rs:37` | Top-level clap parser that holds `command`, global `json`, `verbose` |
| `Command` | `src/app/cli/mod.rs:52` | All top-level subcommands |
| `DaemonCommand` / `LoginArgs` | `src/app/cli/mod.rs:570` / `582` | `daemon` subcommands, `login` flags |
| `ConfigCommand` / `GameConfigArgs` | `src/app/cli/config.rs:10` / `186` | `config` subcommands, the grouped `config game` flags |
| `ProtonCommand` / `LuxtorpedaCommand` | `src/app/cli/compat.rs:8` / `67` | Runtime and plugin subcommand enums (also `SteamRuntimeCommand`, `UmuCommand`, `ScriptsCommand`) |
| `FriendsCommand` / `MarketCommand` / `ChatCommand` | `src/app/cli/social.rs:6` / `18` / `44` | Per-group subcommand enums |
| `CloudCommand` / `WorkshopCommand` | `src/app/cli/cloud.rs:10` / `src/app/cli/workshop.rs:8` | Per-group subcommand enums |
| `InstallArgs` / `InstallAction` | `src/app/cli/install.rs:10` / `47` | `install`'s positional-vs-subcommand args |
| `DepotsArgs` / `DepotsCommand` / `DepotManifestArgs` | `src/app/cli/depots.rs:8` / `16` / `46` | `depots`' positional-vs-subcommand args, `files`/`download`, the shared `--manifest`/`--branch` pair |
| `PlatformArg` | `src/app/cli/args.rs:8` | `windows`/`linux`, with `impl From<PlatformArg> for DepotPlatform` (293) |
| `CloudSyncArg` | `src/app/cli/args.rs:184` | `auto`/`on`/`off` for `config game --cloud-sync`; `as_override()` gives the stored `Option<bool>` |
| `ChatPresenceArg` | `src/app/cli/args.rs:224` | maps to `aurelia::core::config::ChatPresence` |
| `CloudResolve` | `src/app/cli/args.rs:240` | maps to `aurelia::library::cloud_sync::ConflictPolicy` |
| `WorkshopSort` | `src/app/cli/args.rs:258` | maps to `EPublishedFileQueryType` via `query_type()` (274) |
| `VoteArg` | `src/app/cli/args.rs:288` | thumbs up/down |
| `UnifyArg` / `PlatformSwitchInstallArg` / `LinuxRuntimeArg` | `src/app/cli/args.rs:15` / `94` / `130` | `move --unify`, `config platform-switch-install`, `config game --linux-runtime` (v0.4.0, v0.4.0, v0.4.1) |
| `InstallCommand` | `src/app/commands/install/run.rs:34` | `cmd_install`'s options (app id, platform, library, language, ...) |
| `PlayRun` / `PlayTarget` / `PlayWait` | `src/app/commands/launch.rs:341` / `18` / `25` | `cmd_play`'s grouped flags: how to run, which build / Steam mode / launch option, shader and timeout waits |
| `InstallGuard` + `ACTIVE_INSTALLS`/`active_installs()` | `src/app/commands/common.rs:435` / `424` / `427` | Process-global registry of in-flight installs (`HashMap<u32, Arc<RwLock<DownloadState>>>`). RAII guard registers on start, removes on drop. Lets `install list`/`install stop` (served on other daemon connections) reach a running install's abort flag |
| `LOGIN_TIMEOUT` | `src/app/commands/auth.rs:517` | 120 s bound per login attempt |
| `BANNER` | `src/app/run.rs:10` | ASCII banner (`include_str!`) |

Imported from the crate (used pervasively in handlers): `SteamClient`, `SharedApp`,
`StoreAppInfo` (`aurelia::steam_client`), `DepotPlatform`,
`DownloadProgress`, `DownloadState`, `LibraryGame`
(`aurelia::core::models`), and config loaders
(`load_launcher_config`, `load_user_configs`, `load_session`, caches) from
`aurelia::core::config`.

---

## 5. Cross-module interactions

Which subsystem each command path reaches (file paths are repo-relative):

| Command path | Calls into |
|---|---|
| `login`/`logout`/`account` | `SteamClient` auth (`src/steam_client/`), `aurelia::core::config` (session) |
| `list`/`info`/`dlc`/`depots`/etc. | `aurelia::library`, `aurelia::library::local_library`, `aurelia::web::store`, `SteamClient` (PICS/StoreBrowse) |
| `depots files`/`depots download` | `SteamClient::depot_manifest_files` / `download_depot_file` (`src/steam_client/depot_files.rs`), `aurelia::library::depot_browser` |
| `install`/`update`/`verify`/`set-language` | `SteamClient::install_game` (`src/steam_client/install.rs`) / `update_game` / `verify_game` (`src/steam_client/launch.rs`) / `set_game_language` (`src/steam_client/language.rs`), depot download driver, `DownloadState` registry |
| `uninstall`/`move`/`relink`/`import` | `aurelia::library::relocate` (`src/library/relocate.rs`), `SteamClient` |
| **`play`** | **`SteamClient::play_game`** (`src/steam_client/launch.rs:388`) → launch pipeline (§6) |
| `stop`/`running` | `aurelia::compat::running` (`src/compat/running.rs`) |
| `cloud …` | `aurelia::library::cloud_sync` (`src/library/cloud_sync/`), `SteamClient` |
| `workshop …` | `SteamClient` workshop methods, depot browser |
| `friends`/`chat`/`user`/`wishlist` | `SteamClient` (`steam_client::ident`, `profile`, `wishlist`, friends roster). The Community `?xml=1` lookup (`resolve_steam_id`) was removed in v0.1.38 |
| `price`/`search`/`deals`/`similar`/`players`/`events` | `SteamClient` `StoreBrowse` / `StoreQuery` / player-count / marketing-message RPCs (`steam_client::storequery`, `players`, `events`), handlers in `src/app/commands/store.rs` |
| `news`/`reviews` | `aurelia::web::discovery` (public web endpoints, no session) |
| `market …` | `steam_client/market.rs`, re-exported from `aurelia::steam_client` (`market_price`/`market_search` login-free; `inventory_via`/`wallet_via`/`my_listings_via` over a web session) |
| `proton …` | `aurelia::compat::proton` (`src/compat/proton.rs`), `aurelia::compat::anticheat`, `aurelia::compat::mapping` |
| `luxtorpeda …` | `aurelia::compat::luxtorpeda` (`src/compat/luxtorpeda.rs`) + `aurelia::core::config` (toggle) |
| `config …` | `aurelia::core::config` (`LauncherConfig`, `GameRunner`, per-game configs) |
| `daemon`/`kill` | `mod daemon` (`src/app/daemon/`), `aurelia::compat::proc_admin` (`src/compat/proc_admin.rs`) |

The daemon (`src/app/daemon/`) wraps almost everything: `restored_client` returns the
shared client inside the daemon (`shared_restored_client`, `src/app/daemon/mod.rs:485`),
and `try_forward` (`src/app/daemon/client.rs:27`) is the client side. `run_argv`
(`src/app/run.rs:199`) is invoked server-side per forwarded command.

---

## 6. Launch-relevant notes

This is the section to plan **`umu-launcher`** integration against.

### Where launch is wired

```
play <app_id> [--proton R] [--windows] [--native-engine] [--umu] [--steam] [--no-update]
  → cmd_play                          src/app/commands/launch.rs:479
      → authed_client() / find_game()
      → require_licence(): owned list → Steam Family list → ownership ticket;
        none → TypedError access_denied, nothing updated or spawned
                                             src/app/commands/common.rs:264 (called at launch.rs:604)
      → (pre-launch update; mandatory for Family-Shared)   src/app/commands/launch.rs:725
      → resolve runner selection (see below)               src/app/commands/launch.rs:800-819
      → SteamClient::play_game(game, proton_path, user_config, launch_option,
                               on_target_resolved, LaunchFlags { force_windows,
                               force_native_engine, force_umu, steam_enabled, .. })
                         src/app/commands/launch.rs:853 ; impl src/steam_client/launch.rs:388
          → picks the LaunchInfo entry (prefers an installed Windows/Proton target
            when a Proton runner is requested)              src/steam_client/launch.rs:445
          → (optional Cloud sync-down)                      src/steam_client/launch.rs:574
          → branch:
              native_windows ⇒ spawn_windows_native(...)    src/steam_client/process.rs:581
              else           ⇒ spawn_game_process(...)      src/steam_client/process.rs:666
                                  → builds PipelineContext, runs
                                    LaunchPipeline::with_default_stages()
                                                            src/steam_client/process.rs:688-714
          → records the running game (src/compat/running.rs), waits for exit,
            (optional Cloud sync-up)                        src/steam_client/launch.rs:668-705
```

The **staged pipeline** lives under `src/launch/` (`pipeline.rs`, `context.rs` +
`stages/`: `resolve_game`, `resolve_profile`, `resolve_game_fixups`, `resolve_components`,
`linux_runtime` (two stages, since v0.4.1), `resolve_dll_providers`, `prepare_prefix`,
`build_environment`, `build_command`, `precache_shaders`, `preflight`,
`user_launch_options`, `apply_launch_script`, `spawn_process`, `finalize`). `spawn_game_process` is the single
hand-off from the `SteamClient` facade into that pipeline
(`src/steam_client/process.rs:666`). **A umu-launcher integration most naturally
plugs in either as a new runner branch in `play_game` or, preferably, inside the
pipeline's command/spawn stages (`build_command` / `spawn_process`)**. The pipeline
already receives `proton_path`, `force_native_engine`, `force_umu`, `steam_enabled`,
`launch_info`, and `user_config` via `PipelineContext` (`src/launch/context.rs`, filled in
at `src/steam_client/process.rs:688-701`).

> Note: `play_game` currently routes Proton launches through
> `spawn_game_process` → the pipeline. There is also a legacy ad-hoc path,
> `internal_legacy_launch_adhoc` (`src/steam_client/process.rs:722`), marked
> for removal. Do **not** build on it.

### `play`'s flags and how they map to the launch call

`Play` variant: `src/app/cli/mod.rs:229`. `cmd_play` signature: `src/app/commands/launch.rs:479`
(the flags arrive grouped as `PlayRun`, `PlayTarget` and `PlayWait`).

| Flag | Field | Behaviour |
|---|---|---|
| `-p/--proton <R>` | `proton` | Force a specific Proton/Wine runner (Linux only, implies Windows target). Highest precedence in runner resolution |
| `-w/--windows` | `windows` | Run the Windows exe directly, **no** Proton/Wine layer. Rejected on Linux (`src/app/commands/launch.rs:540`) and always implied on Windows. If the spawn fails with `ERROR_ELEVATION_REQUIRED` (740), `spawn_windows_native` retries once through UAC (`ShellExecuteExW` with `runas`, `src/launch/game_process.rs`); the elevated game gets no `SteamAppId` or per-game env and relies on `steam_appid.txt` |
| `-n/--native-engine` | `native_engine` | Route through the luxtorpeda native-engine plugin. **Linux-only** (rejected otherwise, `src/app/commands/launch.rs:516`). `conflicts_with` `--proton`/`--windows` (`src/app/cli/mod.rs:240`) |
| `-s/--steam` | `steam` | Bridge to the host Steam client (started silently if absent) so Steamworks online features work. **Forced on for Family-Shared games** and games whose licence couldn't be confirmed (`forced_steam_reason`, `src/steam_client/launch.rs`); `--json` then reports `steam_forced` |
| `-N/--no-update` (alias `--noupdate`) | `no_update` | Skip the pre-launch update check. **Ignored for Family-Shared games** (update is mandatory, `src/app/commands/launch.rs:720`) |
| `--umu-run <PATH>` / `--umu-env KEY=VALUE` | `umu_run` / `umu_env` | v0.4.1: run this launch through an existing umu-launcher (for example Heroic's `umu_run.py`; a file or a directory holding `umu-run`) and pass umu variables, repeatable, which override Aurelia's own `GAMEID`/`PROTONPATH`. Both imply `--umu` and travel as `PipelineContext.umu_request` (`compat::umu::UmuRequest`). See [17](Architecture-17-umu-Runner) |

On macOS (v0.4.0) a Windows build runs only through the in-Wine Steam runtime:
`mac_steam_mode` (`src/app/commands/launch.rs:35`) turns a missing `--steam-mode` into
`runtime` and refuses `host`/`none`, and `ensure_master_steam_runtime` (`:47`) fails early
when no `config steam-runtime-runner` is set or the Windows Steam runtime isn't installed.
A native macOS build runs directly (`NativeRunner`, an `.app` bundle through its
`CFBundleExecutable`).

### Runner / Proton resolution order (`cmd_play`, `src/app/commands/launch.rs:800-819`)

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
(`src/steam_client/launch.rs:499-508`).

### Per-game launch config (`config game`, also feeds launch)

`cmd_config_game` (`src/app/commands/config.rs:777`) persists, per app id, into
`LauncherConfig.game_configs` (`aurelia::core::config`):

- `--proton <name>` / `--clear-proton` → `forced_proton_version` (consumed at
  `src/app/commands/launch.rs:805`).
- `--platform windows|linux` → `platform_preference` (consumed at `src/app/commands/launch.rs:810`).
  Since v0.4.0 `play` enforces it on Linux (`pinned_platform`, `ensure_pinned_build`,
  `src/app/commands/launch.rs:353`, `:409`): a build Steam swapped for the other platform is
  installed again before the launch (announced as a `platform_install` event in `--json`;
  not with `--no-update`), and a missing build fails instead of falling back to the other
  platform. `play --platform` overrides it for one launch.
- `--linux-runtime auto|none|scout|soldier|sniper|steamrt4` → `linux_runtime` (read by the
  Steam Linux Runtime stages, `src/launch/stages/linux_runtime.rs`).
- `--native-engine` / `--no-native-engine` → `GameRunner::Luxtorpeda` vs
  `GameRunner::Auto` (`src/app/commands/config.rs:887-889`).
- `--cloud-sync auto|on|off` → `cloud_sync` (read by `LauncherConfig::cloud_sync_enabled`
  in `play_game`, `src/steam_client/launch.rs:538`).
- `--prefix <DIR>` / `--no-prefix` → `prefix_dir` (read by `LauncherConfig::prefix_dir` in
  `core::paths::wineprefix_for_game` and `game_compat_data_dir`, `src/core/paths.rs`).

So both `aurelia play --proton …`/`--native-engine` (one-shot) **and**
`aurelia config game … --proton/--native-engine` (persistent) are inputs to the same
runner decision. Any new `umu` runner would want a parallel one-shot flag on `play`
and a persistent toggle on `config game`, plus a `GameRunner` variant in
`aurelia::core::config`.

### Other launch touchpoints

- **Pre-launch update**: `cmd_play` runs `check_for_updates` + `update_game` before
  launching (mandatory for Family-Shared, best-effort otherwise) at
  `src/app/commands/launch.rs:725`.
- **Cloud sync** wraps the spawn inside `play_game`
  (`src/steam_client/launch.rs:574` down, `:705` up), unless cloud sync is switched off
  globally (`config cloud-sync off`) or for the game (`config game --cloud-sync off`).
- **Running registry**: `aurelia::compat::running::record_launch` / `clear`
  (`src/steam_client/launch.rs:674,695`) is what `aurelia stop`/`running`
  (`cmd_stop` `src/app/commands/launch.rs:917`, `cmd_running` 895) read. The per-game Wine prefix
  recorded there (a `compatdata` prefix or a custom `--prefix` one, never the shared master
  prefix) bounds what `stop` may kill.
- **Steam-running prerequisite**: `crate::core::steam_host::ensure_steam_running()` is invoked on
  Linux when Steam integration is enabled (`src/steam_client/launch.rs:431`).
