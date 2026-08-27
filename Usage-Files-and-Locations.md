# Files & locations

> Part of the **[Usage reference](Usage)**. · ← Previous: [Session daemon](Usage-Session-Daemon) · Next: [Exit codes & logging](Usage-Exit-Codes-and-Logging) →

Aurelia stores its data under the user config directory:

- **Linux:** `~/.config/Aurelia`
- **Windows:** `%USERPROFILE%\.config\Aurelia`

| Path | Contents |
| --- | --- |
| `session.json` | Persisted login session (refresh token). |
| `images/` | Cached cover/header artwork (`<APP_ID>_library.jpg`). |
| `info_cache/` | Cached `info` metadata (`<APP_ID>.<LANGUAGE>.json`), TTL via `AURELIA_INFO_CACHE_TTL` (default 6h). |
| `logs/` | Per-launch event logs. |

Game installs live in your Steam libraries (`steamapps/common/...`), which Aurelia
discovers automatically across all connected drives.
