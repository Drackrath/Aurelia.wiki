# Quick-Start

Get from zero to a running game on each OS, then a condensed command cheat sheet.
Placeholders in `<angle brackets>`: `<appid>` is a game's Steam app id (find it with
`aurelia search "<title>"`), `<path>` a library folder, `<steamid>` a SteamID64, profile URL
or friend name. Every command has `--help`; the full reference is on the [Usage](Usage) page.

## Contents

- [Linux](#linux)
- [Windows](#windows)
- [macOS](#macos)
- [Cheat sheet](#cheat-sheet)

---

## Linux

Linux is the primary target. Windows games run through Proton, native ports run directly.

**1. Install**

```bash
yay -S aurelia                                   # Arch (AUR), or: paru -S aurelia
nix profile install github:Drackrath/Aurelia     # Nix / NixOS
sudo apt install ./aurelia_*_amd64.deb           # Debian / Ubuntu (from the latest release)
cargo install aurelia-steam                      # crates.io (needs build prerequisites)
```

Or download `aurelia_linux_x86_64` / `aurelia_linux_arm64` from the
[latest release](https://github.com/Drackrath/Aurelia/releases/latest) and put it on `PATH`.

**2. Sign in and install a game**

```bash
aurelia login                     # password + Steam Guard (or: aurelia login --qr)
aurelia list                      # your library with app ids
aurelia install <appid>           # download into your Steam library
aurelia play <appid>              # launch and wait for exit
```

**3. Set up Proton** (for Windows games)

```bash
aurelia proton list               # installable runtimes and what's installed
aurelia proton install <runner>   # e.g. a GE-Proton build, Proton-CachyOS, "Proton 9.0"
aurelia proton default <runner>   # global default
aurelia config game <appid> --proton <runner>   # per-game override
```

An existing Steam install is detected automatically, including its Proton builds and library
folders (`aurelia config protons`, `aurelia libraries`).

Like Steam, native games and Proton run inside Valve's Steam Linux Runtime containers, which
are installed before the first launch that needs them. `aurelia config linux-runtime off`
(or per game `config game <appid> --linux-runtime none`) runs on the host instead.

**4. Games that need Steam running** (Steamworks, DRM, Family Sharing)

```bash
aurelia play <appid> --steam      # uses the host Steam client if installed
```

Without a host Steam, set up the self-contained in-Wine Steam once:

```bash
aurelia config steam-runtime-runner <runner>
aurelia steam-runtime install     # sign in inside the window that opens
```

See [Windows Steam Runtime](Windows-Steam-Runtime).

**Optional:** [umu-launcher](Usage-umu-launcher-Plugin) and
[Luxtorpeda](Usage-Luxtorpeda-Plugin) plugins, and [launch scripts](Usage-Launch-Scripts)
for `gamemoderun`, `mangohud` or `gamescope`.

> [!TIP]
> Prefer the Windows build + Proton even when a native port exists; it is the
> best-supported path. Vulkan shaders are pre-compiled before `play`
> (skip with `--skip-shaders`).

---

## Windows

Games run natively. Proton, `steam-runtime`, umu and Luxtorpeda are Linux-only and refuse
with an explanation.

**1. Install**: download `aurelia_windows_x86_64.exe` (or `_arm64`) from the
[latest release](https://github.com/Drackrath/Aurelia/releases/latest), rename it to
`aurelia.exe` and put it in a folder on your `PATH`.

**2. Sign in, install, play**

```powershell
aurelia login
aurelia libraries                             # Steam library folders + free space
aurelia install <appid> --library D:\SteamLibrary
aurelia play <appid>
aurelia play <appid> --steam                  # games that need the Steam client running
```

`move`, `relink` and `import` refuse while Steam is open; add `--restart-steam` to let Aurelia
close and reopen it.

---

## macOS

Native macOS builds of games install and launch directly (app bundles included). Windows
builds go through the in-Wine Steam runtime on a native Wine build (GPTK, CrossOver or Wine
Staging). Proton, umu and Luxtorpeda are Linux-only.

**1. Install**: download `aurelia_macos_arm64` (Apple Silicon) or `aurelia_macos_x86_64`
(Intel) from the [latest release](https://github.com/Drackrath/Aurelia/releases/latest):

```bash
chmod +x aurelia_macos_arm64 && sudo mv aurelia_macos_arm64 /usr/local/bin/aurelia
```

Or build it yourself with `cargo build --release` (only the Rust toolchain is needed).

**2. Sign in, install, play**

```bash
aurelia login
aurelia install <appid>
aurelia play <appid>                          # native macOS build
aurelia play <appid> --steam                  # games that need the Steam client running
```

**3. Windows games** (optional)

```bash
aurelia config steam-runtime-runner <wine>    # path or name of your Wine build
aurelia steam-runtime install                 # sign in inside the window that opens
```

See [Windows Steam Runtime](Windows-Steam-Runtime).

---

## Cheat sheet

```bash
# Account
aurelia login | login --qr | logout | account

# Library & store
aurelia list [--installed] [--search <text>] [--check-updates]
aurelia info <appid> [--extended]       aurelia search "<title>"
aurelia dlc <appid> [--all]             aurelia achievements <appid>
aurelia deals | events | players <appid> | reviews <appid> | news <appid>

# Install & maintain
aurelia install <appid> [--library <path>] [--language <lang>]
aurelia install list | pause <appid> | resume <appid> | stop <appid>
aurelia update <appid> | verify <appid> | uninstall <appid>
aurelia move <appid> <path> [--unify]   aurelia duplicates

# Versions, branches, DLC
aurelia branches <appid>                aurelia set-branch <appid> <branch>
aurelia manifests <appid>               aurelia downgrade <appid> --depot <depot> --manifest <manifest>
aurelia pin <appid> | unpin <appid>     aurelia enable <dlc_appid> | disable <dlc_appid>

# Launch
aurelia play <appid> [--proton <runner>] [--steam] [-v]
aurelia launch-targets <appid>          aurelia running | stop <appid> [--force]

# Cloud & Workshop
aurelia cloud sync <appid>              aurelia workshop browse <appid>
aurelia workshop install <item_id>      aurelia workshop status <appid>

# Friends & chat
aurelia friends                         aurelia friends add <steamid>
aurelia chat send <steamid> "<text>"    aurelia chat open <steamid>

# Configuration
aurelia config show                     aurelia config game <appid> --launch-options "<opts> %command%"
aurelia config presence online          aurelia config download-limit <kbit/s>
aurelia collections list | pull | push --yes
```

Add `--json` to any command for machine-readable output. Logs go to stderr; `-v` to `-vvv`
for more detail. Exit codes are listed in [Exit codes & logging](Usage-Exit-Codes-and-Logging).
