# Files reviewed by human

Provenance checklist covering every file tracked in the repository: source, tests,
packaging, and documentation. Tick one column per file. Every file
is marked **★**, so the whole tree is in scope for the latest code review
(`git diff <file>` to see what changed).

Files we author are classified by how they were written. Vendored files are
third-party by definition, so they get their own two columns instead.

| Column | Applies to | Meaning |
|---|---|---|
| **Manual** | Authored | Written by hand, no model involved |
| **AI Assisted** | Authored | Drafted or edited with a model, then read and approved line by line |
| **Vibecoded** | Authored | Produced by a model and accepted without a full line-by-line read |
| **Vendored** | Third-party | Copied into the tree from upstream, not authored here |
| **Altered** | Third-party | Diverges from upstream, we patched it locally |
| **Reviewed** | Every file | A human has read this file end to end and approved it |

Total tracked files: **225**, plus the four former repository documents that now
live in this wiki (listed under Project documentation).
Tick a box by replacing `⬜` with `✅`.

## Project documentation (9)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [CODE_OF_CONDUCT.md](https://github.com/Drackrath/Aurelia/blob/main/CODE_OF_CONDUCT.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [CONTRIBUTING.md](https://github.com/Drackrath/Aurelia/blob/main/CONTRIBUTING.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [FILES_REVIEWED.md](Files-Reviewed) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [LICENSE](https://github.com/Drackrath/Aurelia/blob/main/LICENSE) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [README.md](https://github.com/Drackrath/Aurelia/blob/main/README.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [RELEASE.md](Releasing) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [SECURITY.md](https://github.com/Drackrath/Aurelia/blob/main/SECURITY.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [USAGE.md](Usage) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [WINDOWS_STEAM_RUNTIME.md](Windows-Steam-Runtime) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## Repository configuration (6)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [.gitattributes](https://github.com/Drackrath/Aurelia/blob/main/.gitattributes) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.gitignore](https://github.com/Drackrath/Aurelia/blob/main/.gitignore) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/FUNDING.yml](https://github.com/Drackrath/Aurelia/blob/main/.github/FUNDING.yml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/ISSUE_TEMPLATE/bug_report.md](https://github.com/Drackrath/Aurelia/blob/main/.github/ISSUE_TEMPLATE/bug_report.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/ISSUE_TEMPLATE/feature_request.md](https://github.com/Drackrath/Aurelia/blob/main/.github/ISSUE_TEMPLATE/feature_request.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/workflows/release.yml](https://github.com/Drackrath/Aurelia/blob/main/.github/workflows/release.yml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## Build and packaging (10)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [Cargo.lock](https://github.com/Drackrath/Aurelia/blob/main/Cargo.lock) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [Cargo.toml](https://github.com/Drackrath/Aurelia/blob/main/Cargo.toml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [build.rs](https://github.com/Drackrath/Aurelia/blob/main/build.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [flake.nix](https://github.com/Drackrath/Aurelia/blob/main/flake.nix) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [assets/asciiart_banner.txt](https://github.com/Drackrath/Aurelia/blob/main/assets/asciiart_banner.txt) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [assets/aurelia_logo_v6.svg](https://github.com/Drackrath/Aurelia/blob/main/assets/aurelia_logo_v6.svg) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [proto/service_cloudconfigstore.proto](https://github.com/Drackrath/Aurelia/blob/main/proto/service_cloudconfigstore.proto) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [proto/service_storequery.proto](https://github.com/Drackrath/Aurelia/blob/main/proto/service_storequery.proto) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [proto/service_wishlist.proto](https://github.com/Drackrath/Aurelia/blob/main/proto/service_wishlist.proto) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [scripts/aur-push.sh](https://github.com/Drackrath/Aurelia/blob/main/scripts/aur-push.sh) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/ top level (6)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/cli.rs](https://github.com/Drackrath/Aurelia/blob/main/src/cli.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/lib.rs](https://github.com/Drackrath/Aurelia/blob/main/src/lib.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/main.rs](https://github.com/Drackrath/Aurelia/blob/main/src/main.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/main_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/main_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/commands/ (22)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/commands/auth.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/auth.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/auth_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/auth_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/capabilities.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/capabilities.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/capabilities_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/capabilities_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/cloud.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/cloud.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/collections.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/collections.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/common.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/common.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/common_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/common_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/config.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/config.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/info.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/info.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/install.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/install.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/install_downgrade_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/install_downgrade_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/launch.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/launch.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/market.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/market.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/plugins.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/plugins.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/runtimes.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/runtimes.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/scripts.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/scripts.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/social.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/social.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/store.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/store.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/commands/workshop.rs](https://github.com/Drackrath/Aurelia/blob/main/src/commands/workshop.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/compat/ (15)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/compat/anticheat.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/anticheat.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/anticheat_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/anticheat_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/luxtorpeda.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/luxtorpeda.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/luxtorpeda_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/luxtorpeda_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/plugin.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/plugin.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/plugin_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/plugin_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proc_admin.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proc_admin.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proc_admin_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proc_admin_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proton.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proton.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proton_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proton_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/running.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/running.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/running_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/running_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/umu.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/umu.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/umu_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/umu_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/core/ (29)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/core/acf.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/acf.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/atomic.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/atomic.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/config.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/config.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/config_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/config_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/error.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/error.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/error_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/error_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/locale.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/locale.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/locale_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/locale_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/models.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/models.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/net.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/net.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/net_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/net_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/output.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/output.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/output_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/output_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/secret.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/secret.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/session_crypto.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/session_crypto.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_dll_overrides_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_dll_overrides_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_game_library_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_game_library_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_path_ignore_case_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_path_ignore_case_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_resolve_runner_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_resolve_runner_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_runner_classification_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_runner_classification_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_safe_dir_name_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_safe_dir_name_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_save_prefix_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_save_prefix_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_steam_appid_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_steam_appid_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_steam_client_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_steam_client_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_steam_launcher_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_steam_launcher_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_steam_logon_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_steam_logon_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/utils_wait_until_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils_wait_until_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/daemon/ (8)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/daemon/client.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/client.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/daemon/client_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/client_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/daemon/daemon_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/daemon_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/daemon/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/daemon/proto.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/proto.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/daemon/server.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/server.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/daemon/transport.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/transport.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/daemon/transport_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/daemon/transport_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/infra/ (15)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/infra/logging/cli.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/cli.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/cli_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/cli_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/event_log.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/event_log.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/relay.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/relay.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/relay_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/relay_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/session.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/session.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/logging/wine_capture.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/logging/wine_capture.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/runners/luxtorpeda.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/runners/luxtorpeda.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/runners/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/runners/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/runners/tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/runners/tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/runners/trait.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/runners/trait.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/infra/runners/wine_tkg.rs](https://github.com/Drackrath/Aurelia/blob/main/src/infra/runners/wine_tkg.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/launch/ (35)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/launch/dll_provider_resolver.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/dll_provider_resolver.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/dll_provider_resolver_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/dll_provider_resolver_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/fixups/fixups_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/fixups/fixups_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/fixups/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/fixups/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/game_process.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/game_process.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/game_process_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/game_process_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/launch_script.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/launch_script.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/launch_script_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/launch_script_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/pipeline.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/pipeline.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/pipeline_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/pipeline_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/shaders.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/shaders.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/shaders_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/shaders_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/apply_launch_script.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/apply_launch_script.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/apply_launch_script_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/apply_launch_script_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/build_command.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/build_command.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/build_environment.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/build_environment.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/finalize.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/finalize.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/precache_shaders.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/precache_shaders.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/precache_shaders_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/precache_shaders_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/preflight.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/preflight.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/preflight_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/preflight_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/prepare_prefix.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/prepare_prefix.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_components.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_components.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_dll_providers.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_dll_providers.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_game.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_game.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_game_fixups.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_game_fixups.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_profile.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_profile.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/spawn_process.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/spawn_process.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/validators/invariants.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/validators/invariants.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/validators/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/validators/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/validators/overrides.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/validators/overrides.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/verification_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/verification_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/wait_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/wait_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/library/ (13)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/library/backlog.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/backlog.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/backlog_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/backlog_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/collections.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/collections.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/collections_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/collections_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/depot_browser.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/depot_browser.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/library_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/library_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/local_library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/local_library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/local_library_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/local_library_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/relocate.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/relocate.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/relocate_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/relocate_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/steam_client/ (32)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/steam_client/anticheat.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/anticheat.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/categories.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/categories.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/chat.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/chat.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/client.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/client.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/cloudconfig.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/cloudconfig.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/collections.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/collections.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/content.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/content.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/events.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/events.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/friends.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/friends.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/friends_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/friends_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/genres_table.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/genres_table.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/ident.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/ident.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/ident_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/ident_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/install.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/install.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/launch.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/library_update_detection_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library_update_detection_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/manage.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/manage.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/manifests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/manifests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/market.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/market.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/players.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/players.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/process.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/process.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/profile.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/profile.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/storequery.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/storequery.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tags.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tags.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tags_table.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tags_table.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tags_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tags_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/wishlist.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/wishlist.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop_manifest.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop_manifest.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop_manifest_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop_manifest_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/web/ (12)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/web/cm_list.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/cm_list.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/discovery.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/discovery.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/openid.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/openid.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/openid_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/openid_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/steam_urls.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/steam_urls.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/steam_urls_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/steam_urls_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/store.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/store.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_session.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_session.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_session_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_session_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_token.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_token.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_token_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_token_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## tests/ (17)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [tests/compat_discovery.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/compat_discovery.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/compatibility_validator_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/compatibility_validator_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/config_game_steam_runtime.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/config_game_steam_runtime.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/config_load_errors.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/config_load_errors.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/dll_override_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/dll_override_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/dll_resolution_report.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/dll_resolution_report.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/dxvk_evidence_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/dxvk_evidence_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_summary_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_summary_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/login_warning.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/login_warning.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/path_resolution.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/path_resolution.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/preflight_integration_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/preflight_integration_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/runner_root_derivation.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/runner_root_derivation.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/session_encryption.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/session_encryption.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/staged_launch_failure_tests.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/staged_launch_failure_tests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/steam_runtime_install.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/steam_runtime_install.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/steam_runtime_runner_config.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/steam_runtime_runner_config.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/symlink_deployment.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/symlink_deployment.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

---

**★ In scope for the latest code review.** Every tracked file carries the mark, so
nothing in the tree is exempt from a manual read-through.
