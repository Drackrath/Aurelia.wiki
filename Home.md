Documentation for **[Aurelia](https://github.com/Drackrath/Aurelia)**, the command-line Steam client and launcher for Linux and Windows.

The repository's own [README](https://github.com/Drackrath/Aurelia#readme) covers the pitch, install, and quick start. Everything deeper lives here.

> [!IMPORTANT]
> **Prefer the Windows build + Proton, even when a game has a native Linux port.**
>
> Running the Windows version of a game through Proton is always the best-supported path in
> Aurelia. Native Linux ports are implemented inconsistently from developer to developer, so
> not every case can be handled, and the support rate for Linux ports is correspondingly low.
>
> If you run into problems with a Linux port and would like Aurelia to support it, please
> [open an issue](https://github.com/Drackrath/Aurelia/issues). Support for a title usually
> requires owning it, so if you want to help with testing, consider
> [sponsoring the project on GitHub](https://github.com/sponsors/Drackrath).

## User documentation

| Page | Contents |
|---|---|
| [Quick-Start](Quick-Start) | Per-OS setup (Linux, Windows, macOS) and a condensed command cheat sheet |
| [Features](Features) | What works today, area by area |
| [Usage](Usage) | Full reference for every command and flag (index, with one page per area listed below) |
| [Windows Steam Runtime](Windows-Steam-Runtime) | The self-contained Wine Steam prefix (`steam-runtime`): setup, requirements, troubleshooting |

### Usage reference pages

- [Global behavior](Usage-Global-Behavior)
- [Authentication](Usage-Authentication)
- [Library](Usage-Library)
- [Store & discovery](Usage-Store-and-Discovery)
- [Collections](Usage-Collections)
- [Installation & maintenance](Usage-Installation-and-Maintenance)
- [Launching](Usage-Launching)
- [Depots & branches](Usage-Depots-and-Branches)
- [Downgrade & version pinning](Usage-Downgrade-and-Version-Pinning)
- [Steam Cloud](Usage-Steam-Cloud)
- [Steam Workshop](Usage-Steam-Workshop)
- [Friends & chat](Usage-Friends-and-Chat)
- [Inventory, wallet & market](Usage-Inventory-Wallet-and-Market)
- [Configuration](Usage-Configuration)
- [Proton & Wine runtimes](Usage-Proton-and-Wine-Runtimes)
- [Windows Steam runtime](Usage-Windows-Steam-Runtime)
- [Luxtorpeda native-engine plugin (Linux only)](Usage-Luxtorpeda-Plugin)
- [umu-launcher plugin (Linux only)](Usage-umu-launcher-Plugin)
- [Launch scripts](Usage-Launch-Scripts)
- [Session daemon](Usage-Session-Daemon)
- [Files & locations](Usage-Files-and-Locations)
- [Exit codes & logging](Usage-Exit-Codes-and-Logging)

## Maintainer documentation

| Page | Contents |
|---|---|
| [Releasing](Releasing) | How to cut a release and publish per-platform binaries |
| [Files Reviewed](Files-Reviewed) | Provenance / manual-review checklist for every file in the repository |

## Architecture reference

A per-subsystem architectural reference generated from a full read of the `src/` tree and the integration test suite. Start at the [overview](Architecture-00-Overview).

| # | Page |
|---|---|
| 00 | [Overview](Architecture-00-Overview) |
| 01 | [CLI Surface & Entry Flow](Architecture-01-CLI-and-Entry) |
| 02 | [Config, Data Models & Persisted Store](Architecture-02-Config-and-Models) |
| 03 | [Steam Client Core](Architecture-03-Steam-Client-Core) |
| 04 | [Steam Content Download / Install](Architecture-04-Steam-Content-Install) |
| 05 | [Steam Library & Game Launch](Architecture-05-Steam-Library-Launch) |
| 06 | [Steam Social](Architecture-06-Steam-Social) |
| 07 | [Workshop & Community Market](Architecture-07-Steam-Workshop-Market) |
| 08 | [Library, Local Install Scanning & CM Server List](Architecture-08-Library-Local) |
| 09 | [The Staged Launch Pipeline](Architecture-09-Launch-Pipeline) |
| 10 | [Launch Validation & DLL Provider Resolution](Architecture-10-Launch-Validators-DLL) |
| 11 | [Proton / Wine Runtime Management & the Runner Abstraction](Architecture-11-Proton-Runners) |
| 12 | [Cloud Sync & Install Relocation](Architecture-12-Cloud-Relocate) |
| 13 | [The Background Session Daemon](Architecture-13-Daemon) |
| 14 | [Infra: Logging & Observability](Architecture-14-Infra-Logging) |
| 15 | [Shared Utilities & Standalone Modules](Architecture-15-Utils-and-Misc) |
| 16 | [Integration Test Suite](Architecture-16-Tests) |
| 17 | [The umu-launcher Runner](Architecture-17-umu-Runner) |

## Contributing

Contribution guidelines, the code of conduct, the security policy, and the license stay in the main repository:
[CONTRIBUTING](https://github.com/Drackrath/Aurelia/blob/main/CONTRIBUTING.md) ·
[CODE_OF_CONDUCT](https://github.com/Drackrath/Aurelia/blob/main/CODE_OF_CONDUCT.md) ·
[SECURITY](https://github.com/Drackrath/Aurelia/blob/main/SECURITY.md) ·
[LICENSE](https://github.com/Drackrath/Aurelia/blob/main/LICENSE)
