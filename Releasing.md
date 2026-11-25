# Releasing Aurelia

How to cut a release and publish per-platform binaries, both for end users and so Heroic
can bundle Aurelia as a managed runner.

Builds are produced **from this repository**, so the patched `steam-vent` (git) and vendored
`steam-cdn` resolve correctly. You do **not** publish to crates.io (the patched deps make
that impossible). Distribution is via tagged GitHub releases with attached binaries.

## In short: the automated path (recommended)

[`.github/workflows/release.yml`](https://github.com/Drackrath/Aurelia/blob/main/.github/workflows/release.yml) does §2–§4 for you: a
**native runner per target** (no cross-compiling) builds each binary, renames it to the
Heroic asset convention, and publishes a GitHub Release. Just bump the version and push a tag:

```bash
# edit Cargo.toml: version = "0.1.1"; commit Cargo.toml + Cargo.lock
git tag -a v0.1.1 -m "Aurelia v0.1.1" && git push origin main --tags
```

The release appears with all `aurelia_<os>_<arch>` assets attached. (Run the workflow via
**Actions → Aurelia Release → Run workflow** to build the assets without tagging.) The manual
steps below are for local one-off builds or if you don't use CI.

> The matrix uses GitHub-hosted **ARM runners** (`ubuntu-24.04-arm`, `windows-11-arm`) for the
> arm64 targets, which are free on public repos. Since v0.2.0 the matrix has no macOS jobs, so
> releases ship Linux and Windows binaries only.

---

## 1. Bump the version

Update `version` in [Cargo.toml](https://github.com/Drackrath/Aurelia/blob/main/Cargo.toml), commit, and tag:

```bash
# edit Cargo.toml: version = "0.1.1"
cargo build --release            # refresh Cargo.lock
git commit -am "Release v0.1.1"
git tag -a v0.1.1 -m "Aurelia v0.1.1"
git push origin main --tags
```

Use semantic versions and a `v`-prefixed tag (`v0.1.1`). That tag is what Heroic's
`RELEASE_TAGS` will pin to.

---

## 2. Build the binaries

Aurelia targets **Linux first, Windows too**. Since v0.2.0, releases don't include macOS
binaries (a plain `cargo build --release` on a Mac still works). Build each target in release
mode. The simplest reliable path is to build natively on each OS in CI. Cross-compiling from
one host also works with the right toolchains.

| OS / arch | Rust target | Build command |
| --- | --- | --- |
| Linux x86-64 | `x86_64-unknown-linux-gnu` | `cargo build --release --target x86_64-unknown-linux-gnu` |
| Linux ARM64 | `aarch64-unknown-linux-gnu` | `cargo build --release --target aarch64-unknown-linux-gnu` |
| Windows x86-64 | `x86_64-pc-windows-msvc` | `cargo build --release --target x86_64-pc-windows-msvc` |
| Windows ARM64 | `aarch64-pc-windows-msvc` | `cargo build --release --target aarch64-pc-windows-msvc` |

The binary lands at `target/<triple>/release/aurelia` (`aurelia.exe` on Windows). Install a
target first with `rustup target add <triple>`. Cross-compiling Linux needs the matching
linker (e.g. `gcc-aarch64-linux-gnu`).

> **VS Code shortcut:** `.vscode/tasks.json` has these as tasks. Run **Terminal → Run
> Task…** and pick a per-target task, a host group (`Release: All Windows/Linux/macOS`), or
> `Release: Build All Targets` (the default build task, `Ctrl+Shift+B`). Run `Release: Add
> Rust targets` once first to install the toolchains.

### Cross-compiling from one host

Plain `cargo build --target <other-os>` usually **fails** off-host: some dependencies compile
C code (e.g. `xz2`/liblzma, the vendored `steam-cdn`), so building a Linux target on Windows
errors with `failed to find tool "x86_64-linux-gnu-gcc"`. Two ways around it:

- **`cargo-zigbuild`** (uses zig as the C cross-compiler, so no per-target GCC). One-time:
  `winget install zig.zig` (or scoop/choco) and `cargo install --locked cargo-zigbuild`, then
  `cargo zigbuild --release --target x86_64-unknown-linux-gnu`. The VS Code tasks
  `Release (zig): …` and `Release: Cross-build from Windows (zig)` wrap this (Windows targets
  build natively, Linux targets via zig).
- **Native builds / CI**: the most reliable path. Build each target on its own OS, or let a
  GitHub Actions matrix do it (one job per runner OS). Recommended for actual releases.

---

## 3. Name the assets (Heroic convention)

Heroic downloads runner binaries from GitHub releases and expects a specific asset name per
OS/arch (see `meta/downloadHelperBinaries.ts` in the Heroic repo: the pattern is
`<runner>_<os>_<arch>`, with `.exe` on Windows). Rename each built binary to match, so Heroic
can fetch it unmodified:

| OS / arch | Release asset filename |
| --- | --- |
| Linux x86-64 | `aurelia_linux_x86_64` |
| Linux ARM64 | `aurelia_linux_arm64` |
| Windows x86-64 | `aurelia_windows_x86_64.exe` |
| Windows ARM64 | `aurelia_windows_arm64.exe` |

```bash
# example, Linux x86-64
cp target/x86_64-unknown-linux-gnu/release/aurelia aurelia_linux_x86_64
chmod +x aurelia_linux_x86_64
```

> Keep the OS token exactly as `linux` or `windows` and the arch token as `x86_64` or `arm64`.
> Heroic matches these strings literally. Releases since v0.2.0 have no `aurelia_macOS_*`
> assets, so Heroic on macOS finds no Aurelia binary to download.

---

## 4. Create the GitHub release

With the [`gh`](https://cli.github.com/) CLI:

```bash
gh release create v0.1.1 \
  --title "Aurelia v0.1.1" \
  --notes "..." \
  aurelia_linux_x86_64 \
  aurelia_linux_arm64 \
  aurelia_windows_x86_64.exe \
  aurelia_windows_arm64.exe
```

Or upload the files manually under **Releases → Draft a new release** on GitHub.

### Checksums and signatures

The release workflow hashes every asset into `SHA256SUMS` and signs that file with
[Sigstore](https://www.sigstore.dev/) keyless signing (`cosign sign-blob`, using the
workflow's GitHub OIDC identity, so there is no key to manage). It attaches `SHA256SUMS`,
`SHA256SUMS.sig` and `SHA256SUMS.pem` to the release. A release built by hand should do the
same, or say that it is unsigned.

Users verify a download with:

```bash
sha256sum --ignore-missing -c SHA256SUMS
cosign verify-blob SHA256SUMS \
  --signature SHA256SUMS.sig \
  --certificate SHA256SUMS.pem \
  --certificate-identity-regexp '^https://github\.com/Drackrath/Aurelia/\.github/workflows/release\.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

---

## 5. (Optional) Other artifacts

- **Debian package**: the release workflow already builds a `.deb` on each Linux runner
  (x86_64 and arm64) and attaches it to the release, using the `[package.metadata.deb]`
  block in `Cargo.toml`. To build one locally, `cargo deb` emits a `.deb` under
  `target/debian/`.
- **Nix flake**: `flake.nix` builds from this repository. Since v0.1.37-2 its `buildInputs`
  include `dbus`, which the OS-keyring session storage needs on Linux. Add new native
  dependencies there too when a crate starts linking against a system library. Since v0.3.1
  the flake takes its Rust from `rust-toolchain.toml` through `rust-overlay` (nixpkgs' own
  Rust lags behind the pinned version), and builds the bundled AWS-LC
  (`AWS_LC_SYS_USE_SYSTEM=0`) instead of the system one nixpkgs selects.
- **Rust version**: the toolchain is pinned in `rust-toolchain.toml` (1.100.0 as of v0.3.1,
  with `rustfmt` and `clippy`). rustup, CI and the flake all read that file. Keep it in sync
  with `rust-version` in `Cargo.toml` when raising it, and say so in the release notes, since
  it affects everyone who builds from source.
- **Direct source install**: users with a Rust toolchain can skip releases entirely with
  `cargo install --git https://github.com/Drackrath/Aurelia.git --tag v0.1.1 --locked`.

---

## 6. Wire it into Heroic (one-time, in the Heroic repo)

Once a tagged release with the assets above exists, the Heroic side needs (handled there, not
here):

1. Add the tag to `RELEASE_TAGS` and a `downloadAurelia()` in `meta/downloadHelperBinaries.ts`
   using the asset names from §3.
2. Map `archSpecificBinary('aurelia')` and add `getAureliaBin()` / `altAureliaBin`
   (`src/backend/utils.ts`, `src/common/types.ts`).

---

## 7. Update the AUR packages

After the GitHub release exists, publish it to the AUR packages `aurelia` (built from source)
and `aurelia-bin` (prebuilt binary) with
[`scripts/aur-push.sh`](https://github.com/Drackrath/Aurelia/blob/main/scripts/aur-push.sh).
It needs `git`, `curl`, `makepkg` and `updpkgsums` (an Arch system), and SSH push access to
the AUR.

```bash
scripts/aur-push.sh --dry-run        # update PKGBUILD/.SRCINFO for the latest release, show the diff, push nothing
scripts/aur-push.sh                  # same, then commit "Update to X.Y.Z" and push both packages
scripts/aur-push.sh 0.1.38           # a specific version instead of the latest release
scripts/aur-push.sh -p aurelia-bin   # only this package (repeatable)
```

For each package the script clones (or fast-forwards) the AUR repo under
`~/.cache/aurelia-aur` (`AUR_WORKDIR`), sets `pkgver` and `pkgrel=1`, refreshes the
checksums with `updpkgsums`, and regenerates `.SRCINFO`. A package already at the target
version is skipped. It refuses a dirty checkout or one that has diverged from the AUR, so
local commits are never overwritten. Set `GH_TOKEN` to raise the GitHub API limit when it
looks up the latest release, and `AUR_HOST` to use a different remote.

> The script only accepts plain `X.Y.Z` versions. A tag like `v0.1.37-2` is rejected as a
> `bad version`, so a hotfix tag has to be published to the AUR by hand.

---

## Release checklist

- [ ] `version` bumped in `Cargo.toml`, `Cargo.lock` refreshed and committed
- [ ] `cargo build --release` clean, `cargo test` green
- [ ] CI green on the release commit: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `cargo doc --no-deps`, typos and `cargo-deny`
- [ ] Binaries built for each target
- [ ] Assets renamed to the Heroic convention (§3)
- [ ] `git tag vX.Y.Z` pushed
- [ ] GitHub release created with all assets attached
- [ ] `SHA256SUMS`, `SHA256SUMS.sig` and `SHA256SUMS.pem` attached, and `sha256sum -c SHA256SUMS` passes on the downloaded assets
- [ ] Release notes list the PR number for each change
- [ ] (If bundling) Heroic `RELEASE_TAGS` / `downloadAurelia()` updated to the new tag
- [ ] AUR packages updated with `scripts/aur-push.sh` (§7)
- [ ] `aurelia --version` of the release build matches the tag
