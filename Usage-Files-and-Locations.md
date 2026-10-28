# Files & locations

> Part of the **[Usage reference](Usage)**. · ← Previous: [Session daemon](Usage-Session-Daemon) · Next: [Exit codes & logging](Usage-Exit-Codes-and-Logging) →

Aurelia stores its data under the user config directory (override it with
`AURELIA_CONFIG_DIR`):

- **Linux:** `~/.config/Aurelia`
- **Windows:** `%USERPROFILE%\.config\Aurelia`

| Path | Contents |
| --- | --- |
| `session.json` | Persisted login session (refresh token). Encrypted with a key held in the OS keyring when one is available, otherwise plaintext with owner-only permissions. See [Session storage](Usage-Authentication#session-storage). |
| `install_backlog.json` | The [install backlog](Usage-Installation-and-Maintenance#install-backlog): installs that are paused, stopped or interrupted, with the options they were started with and how far they got. Written atomically. |
| `images/` | Cached cover/header artwork (`<APP_ID>_library.jpg`). |
| `info_cache/` | Cached `info` metadata (`<APP_ID>.<LANGUAGE>.<COUNTRY>.json`), TTL via `AURELIA_INFO_CACHE_TTL` (default 6h). |
| `tag_names.<LANGUAGE>.json` | Cached store tag names for a language, used to label `info` tags. |
| `logs/` | Per-launch session folders (`events.jsonl`, `summary.json`, `command.txt`, the effective env, and a native game's `stdout.log`/`stderr.log`), plus `wine_<appid>.log` with Proton/Wine's stderr. |

The OS keyring entry is stored under service `aurelia`, account `session-key`. Deleting it
makes an encrypted `session.json` unreadable. Run `aurelia login` again to create a new
one.

Game installs live in your Steam libraries (`steamapps/common/...`), which Aurelia
discovers automatically across all connected drives.

The [Windows Steam runtime](Usage-Windows-Steam-Runtime) keeps every `repair` backup of its
master prefix as a timestamped `.bak-<unix-time>` sibling. Nothing deletes them except
`steam-runtime uninstall`.
