# Features

> What Aurelia does today, area by area. Commands for each area are on the [Usage](Usage)
> pages; the [Quick-Start](Quick-Start) gets you going.

| Area | Status | What works |
|---|---|---|
| **Authentication** | ✅ | Password, Steam Guard (email and device codes), Mobile App confirmation, refresh-token session restore |
| **Library** | ✅ | Fetch owned games, scan local installs, search & filter, Family Sharing |
| **Install & updates** | ✅ | 4-phase download pipeline (manifest → security → chunks) that downloads files in parallel from a pool of the least-loaded CDN servers, retries failed chunks on another server and times out stalled requests, plus updates, uninstall, integrity verification, and moving installs between library folders, with Steam's `appmanifest` and `libraryfolders.vdf` kept in sync. Installs run in the background daemon, can be listed, paused, resumed, cancelled, and kept across restarts in an install backlog that resumes from the files already on disk (`install list`, `install pause`, `install resume`, `install stop`, `install forget`, optional automatic resume with `config install-resume auto`) |
| **Version pinning and downgrade** | ✅ | Install & pin a specific depot manifest (`downgrade`, `manifests`, `pin`, `unpin`), holding a game at an older build |
| **Localized metadata** | ✅ | Store text (`info`) and achievement names and descriptions follow a `--lang` flag or the `config language` default, used by the Heroic Steam integration |
| **DLC** | ✅ | Install, enable or disable, and per-DLC ownership and install status |
| **Steam Cloud** | ✅ | Enumerate, download, upload save data |
| **Proton and Wine** | ✅ | Runtime discovery, a download manager (official Valve Proton, GE builds, and **Proton-CachyOS** with AVX2 or `x86_64_v3` microarch selection), automatic **modern unified-layout** discovery (Proton 11+, GE, CachyOS, WOW64-aware) with strict bitness filtering, per-game version pinning, and launch integration. Depot-aware executable selection (native vs Proton), running-game tracking, and graceful or forced stop (`running`, `stop --force`). Launch records survive crashes and reboots: each pairs the PID with the process start time, so a stale record with a recycled PID is cleared, never signalled |
| **Self-contained Windows Steam runtime** | ✅ | Install or repair a master Wine Steam prefix (`steam-runtime install`, `repair`, `stop`, `uninstall`, `status`) to satisfy Steamworks and DRM handshakes without a host Steam client. `play --steam` falls back to it automatically when no host Steam is installed (`config steam-runtime-policy auto\|on\|off`). **Linux only**: Proton/Wine runners are Linux binaries, so on Windows Aurelia uses the installed Steam client instead |
| **Steam Linux Runtime** | ✅ | Linux games and Proton run in Valve's pressure-vessel containers, like Steam: native games in the runtime Steam picks for them (Steam Linux Runtime 1.0 "scout" on soldier unless Steam or you mapped another), Proton in the runtime its `toolmanifest.vdf` requires (sniper, 4.0, …). Missing runtimes are installed before launch. `config linux-runtime on\|off`, `config linux-runtime-auto-install on\|off`, per game `config game <app> --linux-runtime auto\|none\|scout\|soldier\|sniper\|steamrt4` |
| **Optional launch plugins** | ✅ | Linux, opt-in, never bundled: **luxtorpeda** native engines, and **umu-launcher** (Proton via `umu-run`). Both are downloaded on demand and routed per-game |
| **Steam integration (opt-in)** | ✅ | Launch with real Steam integration (`play --steam`): the host Steam client bridged in, started silently if needed, or the in-Wine Steam runtime when no host Steam exists, for Steamworks and DRM. Auto-enabled on Family-Shared games |
| **Depot browser** | ✅ | List depots, inspect manifest trees, download single files |
| **Workshop** | ✅ | Browse and search, install and uninstall, subscribe, collections, rate, and read or post comments |
| **Friends & chat** | ✅ | Friends roster with live persona status and current game, user profiles and wishlists over the Steam connection (by SteamID64, profile URL or friend name), send or cancel friend requests, plus direct messaging (send, history, and an interactive live session). Presence is configurable, defaulting to invisible, and isn't announced while the Steam client runs on the same machine |
| **Inventory & market** | ✅ Read-only | View your inventory, look up item prices, search the Community Market, and see your wallet and listings. Buying & selling are planned |
| **Collections and categorization** | ✅ | Create, rename and delete library collections, add and remove games, a `list` COLLECTIONS column and `--collection` filter, and on-demand pull, push and sync with Steam's cloud collections |
