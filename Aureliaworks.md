# [Experimental] aureliaworks stand-in steamclient

> **Experimental.** Linux only, and only on Aurelia's `dev` branch. aureliaworks is new, covers only part of
> the Steamworks API and may break games. If something goes wrong, turn it off with
> `aurelia config aureliaworks off`.

aureliaworks is a stand-in for Valve's `steamclient.so`. Games load it through their own `steam_api`
(Proton games through `lsteamclient`). It answers Steamworks calls with real answers from Steam's
servers, through the Aurelia [session daemon](Usage-Session-Daemon). It is not an emulator: it never
reports a game as owned without Steam's answer, and license checks fail when the daemon is unreachable.

For each launch, Aurelia mounts the stand-in at `~/.steam/sdk64/steamclient.so` in a private mount
namespace (bubblewrap) that only the game sees. Your real `~/.steam` is never written.

**macOS:** not supported. There is no macOS build, and Aurelia turns the stand-in off there. On a Mac,
games keep using [In-Wine Steam](Usage-Steam-Wine) or the host Steam the normal way.

---

## 1. Build

Needs cmake, perl, make and a C++17 compiler. Protobuf and OpenSSL are built from source and linked
statically, so the finished `.so` depends only on glibc, libstdc++ and libgcc_s.

```sh
cd aureliaworks
git submodule update --init      # GameNetworkingSockets in vendor/
cargo build --release            # target/release/libsteamclient.so (64-bit)
```

| Build | Command | Notes |
|---|---|---|
| 32-bit (`sdk32`) | `cargo build --release --target i686-unknown-linux-gnu` | Needs the Rust target and 32-bit glibc (`lib32-glibc` on Arch). No networking. Current Proton loads the 64-bit build even for 32-bit Windows games. |
| No networking | `cargo build --release --no-default-features` | Skips GameNetworkingSockets. |
| Tests | `cargo test` | |

## 2. Install into Aurelia

```sh
aurelia config aureliaworks --path ~/path/to/aureliaworks
```

`--path` takes the checkout, its `target` directory, a directory with `sdk64/steamclient.so` and
`sdk32/steamclient.so`, or a single `.so` (its ELF header picks sdk64 or sdk32). The file is copied into
Aurelia's own directory, so **run `--path` again after every rebuild**. It does not turn the stand-in on.

## 3. Turn it on

```sh
aurelia config aureliaworks on     # always use the stand-in
aurelia config aureliaworks auto   # only while Steam is down
aurelia config aureliaworks off    # never (default)
aurelia config aureliaworks        # print the current settings
```

## 4. Choose the Steam install

The stand-in pairs each launch with a Steam install. Proton games need one for their prefix and
Steam's Windows-side files.

| Value | What the game runs with |
|---|---|
| `in-wine` | Aurelia's in-Wine Steam prefix. Its steamclient DLLs are replaced with Proton-ready ones for that launch. |
| `host` | The host Steam's compatdata prefix. Proton installs Valve's steamclient files from the host Steam. |
| `auto` (default) | `in-wine` when In-Wine Steam is installed, else `host`. |

```sh
aurelia config aureliaworks --steam-install in-wine      # default for all games
aurelia config game <appid> --steam-install host         # one game
aurelia play <appid> --steam-install host                # one launch
```

## Walkthrough: Windows games with Steam-Wine

The stand-in is never copied into Wine. It stays a Linux `.so`; the game's Steam calls reach it
through Proton's `lsteamclient`. With the stand-in on, In-Wine Steam is **not started**: the game runs
in the In-Wine Steam prefix only for Steam's files, and the stand-in plus the daemon answer it.

```sh
aurelia steam-wine install                          # once: the in-Wine Steam prefix
aurelia login                                       # the daemon needs your Steam session
aurelia config aureliaworks --path ~/path/to/aureliaworks
aurelia config aureliaworks on
aurelia config aureliaworks --steam-install in-wine # auto picks this anyway once installed
aurelia play <appid>
```

Things that change the result:

- **Per-game Steam-Wine setting:** keep it on `auto`. An explicit per-game Steam-Wine setting wins,
  and the game then gets normal Steam-Wine handling instead of the stand-in.
- **Ticket check:** before launch Aurelia asks Steam for the game's ownership ticket and refuses
  without one. Games that run without Steam auth need `--no-ticket-check`.
- **Anti-cheat:** VAC, EasyAntiCheat and BattlEye games are refused unless allowed with `--allow`.
- **Luxtorpeda:** games set to the Luxtorpeda runner never use the stand-in.
- **`--steam-install host`** refuses while Valve's Steam client is running; quit it or use `in-wine`.
- **No In-Wine Steam and `in-wine` chosen:** the launch fails with a hint to run `aurelia steam-wine install`.

## 5. Optional permissions

Everything that writes to your account is off by default.

| Option | Lets games |
|---|---|
| `--stats-writes on` | store stats and unlock achievements |
| `--cloud-write on` | write and delete Steam Cloud files (uploaded by the after-exit Cloud sync; asks for confirmation) |
| `--workshop-publish on` | create Workshop items and change their title, description, visibility and tags |
| `--allow <appid>` / `--disallow <appid>` | use the stand-in in a VAC, EasyAntiCheat or BattlEye game. **Anti-cheat may ban the real account.** |
| `--ticket-check off` | launch without asking Steam for an ownership ticket first (default on). For one launch: `aurelia play <appid> --no-ticket-check`. |

## 6. Logs

```sh
AURELIAWORKS_LOG=~/aureliaworks.log aurelia play <appid>
```

`AURELIAWORKS_LOG` is a file the log is appended to; without it the log goes to stderr. Calls to
interfaces that are not implemented yet are logged once each, which shows what a game still needs.
Add `-v` to also see Aurelia's launch logs and the game's own output.

## Limits

- Multiplayer may not connect: there is no Steam Datagram Relay, so P2P works only over direct or ICE paths.
- Workshop content and preview uploads are not supported.
- `ResetAllStats` always fails, so a game cannot wipe the account's stats.
