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

Total tracked files: **412**, plus the four former repository documents that now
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

## Repository configuration (11)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [.gitattributes](https://github.com/Drackrath/Aurelia/blob/main/.gitattributes) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.gitignore](https://github.com/Drackrath/Aurelia/blob/main/.gitignore) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.typos.toml](https://github.com/Drackrath/Aurelia/blob/main/.typos.toml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [deny.toml](https://github.com/Drackrath/Aurelia/blob/main/deny.toml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/FUNDING.yml](https://github.com/Drackrath/Aurelia/blob/main/.github/FUNDING.yml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/ISSUE_TEMPLATE/bug_report.md](https://github.com/Drackrath/Aurelia/blob/main/.github/ISSUE_TEMPLATE/bug_report.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/ISSUE_TEMPLATE/feature_request.md](https://github.com/Drackrath/Aurelia/blob/main/.github/ISSUE_TEMPLATE/feature_request.md) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/dependabot.yml](https://github.com/Drackrath/Aurelia/blob/main/.github/dependabot.yml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/workflows/ci.yml](https://github.com/Drackrath/Aurelia/blob/main/.github/workflows/ci.yml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/workflows/deny.yml](https://github.com/Drackrath/Aurelia/blob/main/.github/workflows/deny.yml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [.github/workflows/release.yml](https://github.com/Drackrath/Aurelia/blob/main/.github/workflows/release.yml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## Build and packaging (11)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [Cargo.lock](https://github.com/Drackrath/Aurelia/blob/main/Cargo.lock) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [Cargo.toml](https://github.com/Drackrath/Aurelia/blob/main/Cargo.toml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [build.rs](https://github.com/Drackrath/Aurelia/blob/main/build.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [flake.nix](https://github.com/Drackrath/Aurelia/blob/main/flake.nix) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [rust-toolchain.toml](https://github.com/Drackrath/Aurelia/blob/main/rust-toolchain.toml) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [assets/asciiart_banner.txt](https://github.com/Drackrath/Aurelia/blob/main/assets/asciiart_banner.txt) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [assets/aurelia_logo_v6.svg](https://github.com/Drackrath/Aurelia/blob/main/assets/aurelia_logo_v6.svg) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [proto/service_cloudconfigstore.proto](https://github.com/Drackrath/Aurelia/blob/main/proto/service_cloudconfigstore.proto) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [proto/service_storequery.proto](https://github.com/Drackrath/Aurelia/blob/main/proto/service_storequery.proto) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [proto/service_wishlist.proto](https://github.com/Drackrath/Aurelia/blob/main/proto/service_wishlist.proto) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [scripts/aur-push.sh](https://github.com/Drackrath/Aurelia/blob/main/scripts/aur-push.sh) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/ top level (3)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/lib.rs](https://github.com/Drackrath/Aurelia/blob/main/src/lib.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/main.rs](https://github.com/Drackrath/Aurelia/blob/main/src/main.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/test_support.rs](https://github.com/Drackrath/Aurelia/blob/main/src/test_support.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/app/ (73)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/app/cli/args.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/args.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/cloud.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/cloud.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/compat.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/compat.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/config.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/config.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/depots.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/depots.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/install.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/install.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/social.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/social.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/cli/workshop.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/cli/workshop.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/auth.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/auth.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/auth/tests/login_input.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/auth/tests/login_input.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/auth/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/auth/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/capabilities.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/capabilities.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/capabilities/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/capabilities/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/capabilities/tests/report.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/capabilities/tests/report.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/cloud.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/cloud.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/collections.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/collections.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/common.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/common.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/common/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/common/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/common/tests/ops.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/common/tests/ops.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/config.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/config.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/config/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/config/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/config/tests/prefix_dir.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/config/tests/prefix_dir.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/config/tests/settle_entry.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/config/tests/settle_entry.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/depot.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/depot.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/depot/tests/format.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/depot/tests/format.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/depot/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/depot/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/info.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/info.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/control.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/control.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/duplicates.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/duplicates.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/manifests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/manifests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/relocate.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/relocate.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/run.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/run.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/tests/dry_run.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/tests/dry_run.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/tests/manifest_overrides.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/tests/manifest_overrides.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/install/update.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/install/update.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/launch.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/launch.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/market.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/market.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/plugins.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/plugins.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/runtimes.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/runtimes.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/scripts.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/scripts.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/social.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/social.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/store.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/store.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/commands/workshop.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/commands/workshop.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/client.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/client.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/client/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/client/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/client/tests/version.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/client/tests/version.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/proto.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/proto.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/server.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/server.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/tests/session_restore.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/tests/session_restore.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/transport.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/transport.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/transport/tests/endpoint.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/transport/tests/endpoint.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/daemon/transport/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/daemon/transport/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/output.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/output.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/output/tests/input_pump.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/output/tests/input_pump.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/output/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/output/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/run.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/run.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/run/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/run/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/run/tests/parse.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/run/tests/parse.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/run/tests/progress.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/run/tests/progress.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/run/tests/routing.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/run/tests/routing.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/run/tests/snapshots.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/run/tests/snapshots.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/steam_urls.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/steam_urls.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/steam_urls/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/steam_urls/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/app/steam_urls/tests/urls.rs](https://github.com/Drackrath/Aurelia/blob/main/src/app/steam_urls/tests/urls.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/compat/ (25)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/compat/anticheat.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/anticheat.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/anticheat/tests/detect.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/anticheat/tests/detect.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/anticheat/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/anticheat/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/luxtorpeda.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/luxtorpeda.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/luxtorpeda/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/luxtorpeda/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/luxtorpeda/tests/release.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/luxtorpeda/tests/release.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/mapping.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/mapping.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/mapping/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/mapping/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/mapping/tests/tools.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/mapping/tests/tools.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/plugin.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/plugin.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/plugin/tests/assets.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/plugin/tests/assets.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/plugin/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/plugin/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proc_admin.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proc_admin.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proc_admin/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proc_admin/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proc_admin/tests/names.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proc_admin/tests/names.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proton.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proton.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proton/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proton/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/proton/tests/releases.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proton/tests/releases.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/running.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/running.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/running/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/running/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/running/tests/pid_ownership.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/running/tests/pid_ownership.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/umu.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/umu.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/umu/tests/discovery.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/umu/tests/discovery.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/compat/umu/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/compat/umu/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/core/ (58)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/core/acf.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/acf.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/acf/tests/manifest.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/acf/tests/manifest.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/acf/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/acf/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/atomic.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/atomic.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/atomic/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/atomic/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/atomic/tests/write.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/atomic/tests/write.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/components.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/components.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/config.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/config.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/config/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/config/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/config/tests/round_trip.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/config/tests/round_trip.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/config/tests/test_dir.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/config/tests/test_dir.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/config/tests/unknown_keys.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/config/tests/unknown_keys.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/dll_overrides.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/dll_overrides.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/dll_overrides/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/dll_overrides/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/dll_overrides/tests/parse.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/dll_overrides/tests/parse.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/dll_symlinks.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/dll_symlinks.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/error.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/error.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/error/tests/kinds.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/error/tests/kinds.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/error/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/error/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/fsutil.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/fsutil.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/fsutil/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/fsutil/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/fsutil/tests/steam_appid.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/fsutil/tests/steam_appid.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/locale.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/locale.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/locale/tests/languages.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/locale/tests/languages.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/locale/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/locale/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/models.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/models.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/net.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/net.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/net/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/net/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/net/tests/requests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/net/tests/requests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/paths.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/paths/tests/custom_prefix.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths/tests/custom_prefix.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/paths/tests/game_library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths/tests/game_library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/paths/tests/ignore_case.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths/tests/ignore_case.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/paths/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/paths/tests/safe_names.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths/tests/safe_names.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/paths/tests/save_prefix.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths/tests/save_prefix.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/runner.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/runner.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/runner/tests/classify.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/runner/tests/classify.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/runner/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/runner/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/runner/tests/resolve.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/runner/tests/resolve.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/secret.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/secret.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/secret/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/secret/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/secret/tests/redaction.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/secret/tests/redaction.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/session_crypto.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/session_crypto.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/session_crypto/tests/envelope.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/session_crypto/tests/envelope.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/session_crypto/tests/known_vector.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/session_crypto/tests/known_vector.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/session_crypto/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/session_crypto/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/steam_host.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/steam_host.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/steam_host/tests/client_install.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/steam_host/tests/client_install.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/steam_host/tests/launcher.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/steam_host/tests/launcher.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/steam_host/tests/logon.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/steam_host/tests/logon.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/steam_host/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/steam_host/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/sysinfo.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/sysinfo.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/time.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/time.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/time/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/time/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/time/tests/wait_until.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/time/tests/wait_until.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/core/time/tests/ymd.rs](https://github.com/Drackrath/Aurelia/blob/main/src/core/time/tests/ymd.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/launch/ (70)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/launch/context.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/context.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/diagnostics/graphics.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/diagnostics/graphics.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/diagnostics/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/diagnostics/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/diagnostics/prefix.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/diagnostics/prefix.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/diagnostics/tests/duplicate.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/diagnostics/tests/duplicate.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/diagnostics/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/diagnostics/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/dll_provider_resolver.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/dll_provider_resolver.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/dll_provider_resolver/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/dll_provider_resolver/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/dll_provider_resolver/tests/priority.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/dll_provider_resolver/tests/priority.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/error.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/error.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/error/tests/mapping.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/error/tests/mapping.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/error/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/error/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/fixups.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/fixups.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/fixups/tests/lookup.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/fixups/tests/lookup.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/fixups/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/fixups/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/game_process.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/game_process.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/game_process/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/game_process/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/game_process/tests/quoting.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/game_process/tests/quoting.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/launch_script.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/launch_script.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/launch_script/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/launch_script/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/launch_script/tests/selection.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/launch_script/tests/selection.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/pipeline.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/pipeline.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/pipeline/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/pipeline/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/pipeline/tests/run.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/pipeline/tests/run.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/luxtorpeda.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/luxtorpeda.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/runner.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/runner.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/wine_tkg/env.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/wine_tkg/env.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/wine_tkg/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/wine_tkg/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/wine_tkg/prefix.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/wine_tkg/prefix.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/wine_tkg/steam_mode.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/wine_tkg/steam_mode.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/wine_tkg/tests/build_env.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/wine_tkg/tests/build_env.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/wine_tkg/tests/compat_path.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/wine_tkg/tests/compat_path.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/runners/wine_tkg/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/wine_tkg/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/shaders.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/shaders.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/shaders/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/shaders/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/shaders/tests/precache.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/shaders/tests/precache.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/apply_launch_script.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/apply_launch_script.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/apply_launch_script/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/apply_launch_script/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/apply_launch_script/tests/wrap.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/apply_launch_script/tests/wrap.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/build_command.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/build_command.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/build_environment.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/build_environment.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/finalize.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/finalize.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/precache_shaders.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/precache_shaders.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/precache_shaders/tests/env.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/precache_shaders/tests/env.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/precache_shaders/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/precache_shaders/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/preflight.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/preflight.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/preflight/tests/checks.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/preflight/tests/checks.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/preflight/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/preflight/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/prepare_prefix.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/prepare_prefix.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_components.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_components.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_components/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_components/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_components/tests/native_runner.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_components/tests/native_runner.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_dll_providers.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_dll_providers.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_game.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_game.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_game_fixups.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_game_fixups.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/resolve_profile.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_profile.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/spawn_process.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/spawn_process.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/user_launch_options.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/user_launch_options.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/user_launch_options/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/user_launch_options/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/stages/user_launch_options/tests/wrappers.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/user_launch_options/tests/wrappers.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/summary.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/summary.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/tests/verification.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/tests/verification.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/tests/wait.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/tests/wait.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/validators/invariants.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/validators/invariants.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/validators/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/validators/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/launch/validators/overrides.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/validators/overrides.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/library/ (32)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/library/backlog.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/backlog.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/backlog/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/backlog/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/backlog/tests/store.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/backlog/tests/store.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/paths.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/paths.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/plan.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/plan.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/tests/body.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/tests/body.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/tests/mtime.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/tests/mtime.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/tests/outcome.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/tests/outcome.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/tests/paths.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/tests/paths.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/tests/plan.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/tests/plan.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/tests/retry.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/tests/retry.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/transfer.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/transfer.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/transport.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/transport.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/cloud_sync/types.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/cloud_sync/types.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/collections.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/collections.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/collections/tests/merge.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/collections/tests/merge.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/collections/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/collections/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/depot_browser.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/depot_browser.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/depot_browser/tests/entries.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/depot_browser/tests/entries.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/depot_browser/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/depot_browser/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/depot_browser/tests/place.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/depot_browser/tests/place.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/local_library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/local_library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/local_library/tests/localconfig.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/local_library/tests/localconfig.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/local_library/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/local_library/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/relocate.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/relocate.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/relocate/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/relocate/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/relocate/tests/relocation.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/relocate/tests/relocation.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/tests/folders.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/tests/folders.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/library/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/library/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/logging/ (12)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/logging/cli.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/cli.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/cli/tests/filters.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/cli/tests/filters.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/cli/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/cli/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/event_log.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/event_log.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/relay.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/relay.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/relay/tests/child_output.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/relay/tests/child_output.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/relay/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/relay/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/session.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/session.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/tests/events.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/tests/events.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/logging/wine_capture.rs](https://github.com/Drackrath/Aurelia/blob/main/src/logging/wine_capture.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/steam_client/ (77)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/steam_client/achievements.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/achievements.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/anticheat.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/anticheat.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/categories.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/categories.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/chat.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/chat.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/client.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/client.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/cloudconfig.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/cloudconfig.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/collections.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/collections.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/connection.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/connection.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/content.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/content.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/depot_files.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/depot_files.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/depot_files/tests/failures.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/depot_files/tests/failures.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/depot_files/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/depot_files/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/depots.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/depots.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/depots/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/depots/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/depots/tests/selection.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/depots/tests/selection.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/depots/tests/shared.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/depots/tests/shared.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/dlc.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/dlc.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/download.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/download.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/events.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/events.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/friends.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/friends.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/friends/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/friends/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/friends/tests/roster.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/friends/tests/roster.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/genres_table.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/genres_table.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/ident.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/ident.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/ident/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/ident/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/ident/tests/parse.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/ident/tests/parse.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/install.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/install.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/language.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/language.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/language/tests/choices.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/language/tests/choices.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/language/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/language/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/language/tests/swap.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/language/tests/swap.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/launch.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/library.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/library/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/library/tests/update_detection.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library/tests/update_detection.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/manage.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/manage.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/manifests.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/manifests.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/market.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/market.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/pics.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/pics.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/players.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/players.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/process.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/process.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/profile.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/profile.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/registry.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/registry.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/store_mapping.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/store_mapping.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/storequery.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/storequery.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tags.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tags.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tags/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tags/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tags/tests/table.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tags/tests/table.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tags_table.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tags_table.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/achievements.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/achievements.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/appmanifest.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/appmanifest.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/categories.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/categories.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/connection.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/connection.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/dlc.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/dlc.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/download.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/download.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/install_dir.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/install_dir.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/launch.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/launch.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/launch_legacy.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/launch_legacy.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/licences.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/licences.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/login.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/login.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/pics.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/pics.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/pools.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/pools.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/registry.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/registry.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/store_mapping.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/store_mapping.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/ticket.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/ticket.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/tests/ufs.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/tests/ufs.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/types.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/types.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/ufs.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/ufs.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/wishlist.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/wishlist.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop/tests/collections.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop/tests/collections.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop_manifest.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop_manifest.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop_manifest/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop_manifest/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/steam_client/workshop_manifest/tests/store.rs](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/workshop_manifest/tests/store.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## src/web/ (13)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [src/web/cm_list.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/cm_list.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/discovery.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/discovery.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/openid.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/openid.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/openid/tests/assertion.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/openid/tests/assertion.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/openid/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/openid/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/store.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/store.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_session.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_session.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_session/tests/cookies.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_session/tests/cookies.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_session/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_session/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_token.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_token.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_token/tests/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_token/tests/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [src/web/web_token/tests/paste.rs](https://github.com/Drackrath/Aurelia/blob/main/src/web/web_token/tests/paste.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

## tests/ (22)

| File | Manual | AI Assisted | Vibecoded | Reviewed |
|---|:---:|:---:|:---:|:---:|
| [tests/cli_json_shapes.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/cli_json_shapes.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/common/mod.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/common/mod.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/compat_discovery.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/compat_discovery.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/compat_runner_root.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/compat_runner_root.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/compat_steam_runtime_install.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/compat_steam_runtime_install.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/config_game_prefix.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/config_game_prefix.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/config_game_steam_runtime.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/config_game_steam_runtime.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/config_load_errors.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/config_load_errors.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/config_path_resolution.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/config_path_resolution.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/config_steam_runtime_runner.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/config_steam_runtime_runner.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_dll_overrides.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_dll_overrides.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_dll_resolution.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_dll_resolution.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_dxvk_evidence.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_dxvk_evidence.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_preflight.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_preflight.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_staged_failure.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_staged_failure.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_summary.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_summary.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_symlink_deployment.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_symlink_deployment.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/launch_validators.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/launch_validators.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/login_warning.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/login_warning.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/session_encryption.rs](https://github.com/Drackrath/Aurelia/blob/main/tests/session_encryption.rs) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/snapshots/cli_help.txt](https://github.com/Drackrath/Aurelia/blob/main/tests/snapshots/cli_help.txt) ★ | ⬜ | ⬜ | ⬜ | ⬜ |
| [tests/snapshots/cli_json_shapes.txt](https://github.com/Drackrath/Aurelia/blob/main/tests/snapshots/cli_json_shapes.txt) ★ | ⬜ | ⬜ | ⬜ | ⬜ |

---

**★ In scope for the latest code review.** Every tracked file carries the mark, so
nothing in the tree is exempt from a manual read-through.
