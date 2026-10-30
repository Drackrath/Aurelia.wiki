# Headless Steam memory

How much RAM a Steam client uses as a background service, with and without headless mode
(`aurelia config steam-headless`, see the [setup tutorial](Headless-Steam-Setup)). Measured for both clients Aurelia can start: the host
Linux Steam and the in-Wine Steam of the [Windows Steam runtime](Usage-Windows-Steam-Runtime).

## Results

Idle Steam, signed in, started with `-silent` (no window), no game running.

| Client | Mode | Total RAM | Processes | of which CEF (steamwebhelper) |
|---|---|---:|---:|---:|
| In-Wine Steam | Valve UI | **3,275 MB** | 19 | 2,871 MB (7 processes) |
| In-Wine Steam | Headless | **857 MB** | 14 | 458 MB (2 processes) |
| Host Steam | Valve UI | **1,265 MB** | 16 | 1,023 MB (12 processes) |
| Host Steam | Headless | **515 MB** | 6 | 284 MB (4 processes) |

| Client | Saved by headless | Reduction |
|---|---:|---:|
| In-Wine Steam | 2,418 MB | 74 % |
| Host Steam | 750 MB | 59 % |

The in-Wine totals include about 230 MB of Wine's own services (`wineserver`, `explorer`,
`services`, `winedevice`, …). Those run in any case and are shared with the game, so the
Steam client itself is about 630 MB headless.

### The first minute

Each client was started from cold, and RAM was sampled once a second from the start command.
The marker shows when the command returned with Steam signed in.

![Steam RAM over the first minute: Valve UI vs headless](images/headless-steam-comparison.png)

| Run | Signed in after | Peak | After 60 s |
|---|---:|---:|---:|
| In-Wine Steam, Valve UI | ≈12 s | 3,215 MB | 3,195 MB |
| In-Wine Steam, headless | 8 s | 915 MB | 862 MB |
| Host Steam, Valve UI | 10 s | 2,126 MB | 1,341 MB |
| Host Steam, headless | 15 s | 1,155 MB | 479 MB |

- **In-Wine Steam:** headless also signs in faster. Valve's UI starts seven CEF processes, and
  their memory grows until about 16 s. The headless helper is fully loaded by 7 s.
- **Host Steam:** both modes have short spikes in the first 35 s, while Steam's container
  runtime (pressure-vessel) starts. Each container start generates locales with `localedef`,
  at 80–130 MB per run. Headless also has one bootstrap spike, about 1.1 GB in the first 8 s,
  before any CEF process exists. Both modes settle by about 35 s.
- **Host Steam sign-in:** headless signs in 5 s later than Valve's UI. Before
  `-noverifyfiles` was added it took 26 s. Steam saw the substituted files as damaged and
  unpacked a full update on every start, then failed to apply it.

![In-Wine Steam with Valve's UI](images/headless-steam-wine-ui-timeline.png)
![In-Wine Steam, headless](images/headless-steam-wine-headless-timeline.png)
![Host Steam with Valve's UI](images/headless-steam-host-ui-timeline.png)
![Host Steam, headless](images/headless-steam-host-headless-timeline.png)

### With Steam Linux Runtime 3

The same four runs, with `aurelia config steamrt3 both true`:

- **Host Steam:** Valve's 64-bit steamrt3c client (`steamrt64/steam`) replaces the 32-bit `ubuntu12_32` client.
- **In-Wine Steam:** Wine runs inside the SteamLinuxRuntime_sniper container.

| Client | Mode | Total RAM | Processes | CEF | vs. without steamrt3 |
|---|---|---:|---:|---:|---:|
| In-Wine Steam | Valve UI | **2,878 MB** | 21 | 2,478 MB | −397 MB |
| In-Wine Steam | Headless | **844 MB** | 16 | 447 MB | −13 MB |
| Host Steam | Valve UI | **1,207 MB** | 17 | 968 MB | −58 MB |
| Host Steam | Headless | **482 MB** | 8 | 262 MB | −33 MB |

| Run | Signed in after | Peak (first 60 s) | After 60 s |
|---|---:|---:|---:|
| In-Wine Steam, Valve UI | 18 s | 2,997 MB | 2,982 MB |
| In-Wine Steam, headless | 12 s | 903 MB | 835 MB |
| Host Steam, Valve UI | 7 s | 1,903 MB | 1,438 MB |
| Host Steam, headless | 8 s | 1,272 MB | 481 MB |

- Headless still saves 71 % in Wine and 60 % on the host.
- **In-Wine Steam:** the container adds two processes (`srt-bwrap`, `pv-adverb`) and about 4 s to sign-in.
- **Host Steam:** the steamrt3c client signs in about 7 s faster headless (8 s vs 15 s). Headless still has one short spike, about 1.3 GB at 11 s, and settles by 27 s.

![Steam RAM over the first minute on steamrt3](images/headless-steam-rt3-comparison.png)

![In-Wine Steam in steamrt3 with Valve's UI](images/headless-steam-rt3-wine-ui-timeline.png)
![In-Wine Steam in steamrt3, headless](images/headless-steam-rt3-wine-headless-timeline.png)
![Host steamrt3c Steam with Valve's UI](images/headless-steam-rt3-host-ui-timeline.png)
![Host steamrt3c Steam, headless](images/headless-steam-rt3-host-headless-timeline.png)

### Steam on Windows

Measured under Wine so far: the Windows build of Aurelia ran in the in-Wine Steam's prefix and
started that Steam as its host Steam, with headless mode on. After a minute, signed in, it used
**821 MB** (13 processes, including Wine's services). With Valve's UI the same Steam used about
3.2 GB. Real Windows hasn't been measured yet. Windows shares one copy of `libcef` between
Steam's browser processes, so Valve's UI likely costs less there than under Wine.

### While a game runs

With Brawlhalla running through the headless in-Wine Steam, the Steam side stayed
at about 745 MB: CEF 495 MB, `steam.exe` 245 MB, CEF wrapper 4 MB. Wine's services
used another 230 MB. The game itself used 2,520 MB.

## Why the in-Wine UI is so expensive

On Linux, Chromium's processes share one mapped copy of `libcef`. Under Wine, every
`steamwebhelper.exe` process loads its own private copy, about 250 MB each. Valve's UI runs
seven of them. Headless mode runs the helper as a single process. It also turns off the GPU
process and the crash reporter, so only the wrapper and one helper remain.

## What headless mode does

- **Host Steam**:
  - Runs in a bubblewrap mount namespace, so Valve's install stays untouched.
  - A stand-in page replaces the React UI and signs the client in with Aurelia's session.
  - The CEF helper is started with trimmed flags.
- **In-Wine Steam**:
  - Aurelia owns this prefix, so it swaps `steamwebhelper.exe` for a small wrapper that adds the trimmed flags. It also swaps in the stand-in page.
  - The originals are kept and restored when headless is turned off, or when `steam-runtime login` needs the real UI.
  - The tray icon is hidden, because clicking it would open a UI that doesn't exist.
    `aurelia steam-runtime tray show|hide|auto` overrides this. `auto` is the default and
    hides the icon only when headless. A change takes effect the next time the in-Wine Steam
    starts.

Steam's background services keep working in both modes: logon, licences, DRM and app
tickets, cloud, and launching games.

## Reproducing

```bash
aurelia config steam-headless true     # or false for Valve's UI

aurelia steam-runtime start            # in-Wine Steam; returns once signed in
aurelia steam-runtime stop

aurelia host-steam start               # host Steam; returns once signed in
aurelia host-steam stop
```

Method:
- **Metric:** PSS (proportional set size) from `/proc/<pid>/smaps_rollup`. Shared pages
  are split between the processes that map them, so the totals don't double-count.
- **Sampling:** three samples, 20 s apart, starting 90 s after the client signed in. The
  table shows their average. The samples differed by less than 1 %.
- **In-Wine Steam:** counts every process whose `WINEPREFIX` is the master prefix.
- **Host Steam:** counts every process descended from Steam's launcher (`steam.sh`).

Setup:
- **Date:** 2026-10-30.
- **Steam client:** build 1792618285.
- **Runner:** in-Wine Steam under Proton Experimental (wine-11.0).
- **OS:** Arch Linux, kernel 7.2.
