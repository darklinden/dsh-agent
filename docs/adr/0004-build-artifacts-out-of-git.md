# ADR-0004: Build artifacts stay out of git; `install.sh` produces them

## Status

Accepted (2026-11-16). Amended 2026-11-16: `photocraft-cli` now tracks the latest release
instead of a pinned version — see "Version selection" below. The `var/home/dsh` creation
below is superseded by ADR-0008 (`dsh-home/` is the DSH home root now). Amended
2026-12-02: `install.sh` is now a symlink to `bin/dsh-upgrade`, and the Rust builds are
skipped when `var/build/<binary>.commit` matches the submodule commit — see ADR-0014.
Amended 2026-12-08: `bin/magpie` joins the release-managed binaries and is installed as a
portable copy whose files live in `dsh-home/magpie`.

## Context

`ai-bridge` (8.9 MB) and `ma` (13.9 MB) are Mach-O binaries built from two of the
submodules, plus `photocraft-cli` (133 MB, universal), which comes from a third party.
`usrbin` already gitignored all three, so the historical decision was "do not track
binaries" — but nothing ever replaced them automatically, which is why the copies were
hand-managed and always stale after a rebuild.

## Decision

`bin/ai-bridge`, `bin/ma`, `bin/photocraft-cli` and `bin/magpie` are gitignored and
produced by one idempotent `install.sh` at the repository root:

- `git submodule update --init --recursive`
- `cargo build --release --manifest-path third-party/<repo>/Cargo.toml`, then
  `install -m 0755 target/release/<name> bin/<name>`, then
  `cargo clean --manifest-path third-party/<repo>/Cargo.toml` to reclaim the multi-GB
  `target/` directory that a submodule checkout would otherwise leave behind
- fetch `photocraft-cli` from the `storytold/photocraft` GitHub release
  (`photocraft-cli-<ver>-macos-universal.zip`), unpack, install to `bin/photocraft-cli`,
  skipping the download when the installed `--version` already matches
- fetch `magpie-cli` from the `yetone/magpie` GitHub release
  (`magpie-cli-<os>-<arch>`), verify it against the release's `SHA256SUMS`, install to
  `bin/magpie`, and link `bin/data` to `dsh-home/magpie` so magpie runs portable and
  keeps its settings, providers and logins in this repository; skip the download when
  the installed `--version` already matches
- create `var/logs/{ai-bridge,ma}` and `var/home/dsh`
- report whether `bin/` is on `PATH`, without editing shell configuration

The `photocraft-cli` version is **the latest release**, resolved at install time from the
`/releases/latest` redirect (which avoids the unauthenticated API's 60 requests/h limit).
`PHOTOCRAFT_CLI_VERSION` still overrides it when a specific version is wanted, but it is
no longer set by default: pinning made every install lag upstream, and the artifact is
gitignored anyway, so there is no history to protect.

> Amended 2026-11-16. The original decision pinned `0.8.2`, on the argument that the
> launcher's flags (`--tiff-layers`, `--tga-bits`, …) were written against it. Those
> flags are not used anywhere in this repository — the only CLI surface the launcher
> touches is `mcp`, `--automation-read-root`, `--automation-write-root` and `--version`.
> A version bump is therefore a smoke test of three arguments, not a compatibility
> project. `PHOTOCRAFT_CLI_VERSION=0.8.2 ./install.sh` reproduces the old behaviour.

The `magpie-cli` version follows the same rule: the latest `yetone/magpie` release,
resolved from the `/releases/latest` redirect, with `MAGPIE_CLI_VERSION` as the override.
The binary is about 100 MB and upstream cuts releases every few minutes, so a pinned
version is the practical choice when a refresh must not download again; `--no-magpie`
skips the step. The comparison is equality, so a local build newer than the latest
release is replaced on the next refresh unless `MAGPIE_CLI_VERSION` pins it.

magpie has no dedicated `--config-dir`; it chooses its folder at startup from an absolute
`XDG_CONFIG_HOME`, else `~/.config/magpie`, unless a `data/` folder or `.portable` marker
sits beside the executable, which makes it portable. `magpie data move` can relocate the
files but leaves a link where they were, and `XDG_CONFIG_HOME` affects every XDG app in
that shell. The project therefore uses the portable form: `bin/data` is a relative symlink
to `dsh-home/magpie`, so the files stay inside the gitignored `dsh-home/` tree. The
download is verified against the release's `SHA256SUMS`; this copy's data folder is
separate from a globally installed Magpie app's `~/.config/magpie`.

## Consequences

- No binary provenance in git history; the source of every artifact is a submodule commit
  plus a release tag, both recoverable from `.gitmodules` and the script.
- A fresh install compiles `ai-bridge` from scratch (its `target/` is not carried over),
  which is slow, and then deletes `target/` again — the trade is disk over rebuild time.
- `dsh-photocraft` now defaults `PHOTOCRAFT_CLI` to `$SCRIPT_DIR/photocraft-cli`; the old
  `/opt/home/Bin` default disappears with the `usrbin` cleanup, and the patch overlay
  resolves it through `DSH_AGENT_ROOT`.
- magpie's portable data holds providers, keys and logins under `dsh-home/magpie`; that
  tree is already gitignored, and `bin/data` is ignored as a link, so neither reaches a
  commit. An existing `bin/data` that is not that link is never overwritten: the step
  warns, records `magpie-portable-conflict`, and the run exits 1.
- The downloaded magpie binary is staged as `bin/magpie.new`, run for `--version`, and
  only then renamed over `bin/magpie`, so a binary for the wrong platform or a corrupt
  download cannot replace a working copy.
- `install.sh` never touches `~/.zshrc`, so `PATH` remains the user's decision and the
  single manual step in setup.
