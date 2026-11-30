# Files & locations

> Part of the **[Usage reference](Usage)**. · ← Previous: [Session daemon](Usage-Session-Daemon) · Next: [Exit codes & logging](Usage-Exit-Codes-and-Logging) →

Aurelia stores its data under the user config directory (override it with
`AURELIA_CONFIG_DIR`):

- **Linux:** `~/.config/Aurelia`
- **macOS:** `~/.config/Aurelia`
- **Windows:** `%USERPROFILE%\.config\Aurelia`

| Path | Contents |
| --- | --- |
| `session.json` | Persisted login session (refresh token). Encrypted with a key held in the OS keyring when one is available, otherwise plaintext with owner-only permissions. See [Session storage](Usage-Authentication#session-storage). |
| `machine_tokens.json` | Steam Guard machine tokens, so logins on this machine don't ask for a code again. Owner-only (`0600`). See [Session storage](Usage-Authentication#session-storage). |
| `library_cache.json` | Your owned games from the last successful library fetch, with the SteamID of the account they belong to. If the owned-games fetch fails during a session, only a cache written by the signed-in account is used. Older caches without the SteamID still load for display. |
| `user_apps.json` | Per-game Steam settings set with [`config game`](Usage-Configuration#config-game), such as launch options and the Steam-runtime policy. |
| `install_backlog.json` | The [install backlog](Usage-Installation-and-Maintenance#install-backlog): installs that are paused, stopped or interrupted, with the options they were started with and how far they got. Written atomically. |
| `images/` | Cached cover/header artwork (`<APP_ID>_library.jpg`). |
| `info_cache/` | Cached `info` metadata (`<APP_ID>.<LANGUAGE>.<COUNTRY>.json`), TTL via `AURELIA_INFO_CACHE_TTL` (default 6h). |
| `info_cache/dlc/` | The [`dlc` cache](Usage-Library#dlc-cache) (`<APP_ID>.<LANGUAGE>.<COUNTRY>.json`): DLC list and store records (default 24h) and the account's DLC ownership (default 1h), set with [`config dlc-cache`](Usage-Configuration#config-dlc-cache). |
| `info_cache/art_cache.json` | Store artwork URLs, app types and store status for [`list`](Usage-Library#list), kept 14 days. |
| `tag_names.<LANGUAGE>.json` | Cached store tag names for a language, used to label `info` tags. |
| `logs/` | Per-launch session folders (`events.jsonl`, `summary.json`, `command.txt`, the effective env, and a native game's `stdout.log`/`stderr.log`), plus `wine_<appid>.log` with Proton/Wine's stderr. |

The OS keyring entry is stored under service `aurelia`, account `session-key`. Deleting it
makes an encrypted `session.json` unreadable. Run `aurelia login` again to create a new
one.

Game installs live in your Steam libraries (`steamapps/common/...`), which Aurelia
discovers automatically across all connected drives.

The Steam files Aurelia writes there (`appmanifest_<APP_ID>.acf`, `libraryfolders.vdf`,
Workshop manifests and `steam.cfg`) are written atomically: to a temporary file that then
replaces the old one. A crash or a full disk can't leave a truncated file that Steam
rejects. Rewriting a config or Steam file keeps its permissions and owner.

`config.json` may contain settings this build doesn't know, for example ones written by a
newer Aurelia. They are kept when the configuration is saved.

The [Windows Steam runtime](Usage-Windows-Steam-Runtime) keeps every `repair` backup of its
master prefix as a timestamped `.bak-<unix-time>` sibling. Nothing deletes them except
`steam-runtime uninstall`.
