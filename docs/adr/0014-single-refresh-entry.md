# ADR-0014: One refresh entry point; install.sh is a symlink

## Status

Accepted (2026-12-02). Supersedes the part of ADR-0013 that says `dsh-upgrade`
deliberately does not touch submodules, and amends ADR-0004's `install.sh`
ownership of the local build products. Amended 2026-12-08: `magpie-cli` joins the
default refresh as a portable copy in `dsh-home/magpie`.

## Context

The suite had two entry points with overlapping jobs:

- `install.sh` (bash) initialised submodules, built the TUI checkout, compiled
  `bin/ai-bridge` and `bin/ma`, fetched `photocraft-cli`, created `var/` and
  `dsh-home/`, and reported `PATH`;
- `bin/dsh-upgrade` (zsh) upgraded dsh and every profile's plugins, and rebuilt
  the TUI checkout the profiles link, but explicitly refused to pull
  submodules because that moves a superproject pointer.

The split caused three kinds of drift:

1. `link:` plugins follow their `third-party/` checkout. A `dsh-upgrade` after a
   source change left the TUI, permission rules and trash grant running the
   previous code (or, for the TUI, an unbuilt checkout) with no signal.
   `pull-all` could move the checkout but could not rebuild it, and it was a
   separate manual step.
2. Every `install.sh` recompiled the Rust binaries from scratch and then
   `cargo clean`ed the multi-GB `target/`, even when the submodule commit had
   not moved. There was no record of what commit a `bin/` binary came from.
3. `install.sh` downloaded into the system temp directory and had an
   `rm -rf` cleanup fallback, contrary to the suite's trash-only deletion rule
   and its `tmp/` scratch convention.

`install.sh` is also the name a fresh clone is told to run, so it cannot simply
disappear.

## Decision

1. **One script, one flow.** `bin/dsh-upgrade` owns the bootstrap and the
   refresh. `install.sh` becomes a relative symlink to it. The script resolves
   its own path with `${0:A}` (with a `command -v` fallback for a bare name) so
   both invocation names compute the same `ROOT`.
2. **Refresh order.** Default run:
   submodules → link audit → Rust binaries → TUI builds → `photocraft-cli` →
   `magpie-cli` → global dsh → every profile's plugins. Local products are built
   before the dsh upgrade so a global-npm permission error cannot block the
   bootstrap; the profile updates still run after dsh, so the new dsh resolves
   the profiles.
3. **Submodules move.** Every submodule is initialised if missing, then
   fast-forwarded to its `.gitmodules` branch tip with `--ff-only`. A dirty,
   detached-without-branch, wrongly-branched, or diverged checkout is reported
   and skipped;
   nothing is stashed, merge-committed, reset, or committed. Pointer changes
   are left in the superproject for `push-all` to record. A checkout whose HEAD
   moved is named with its old and new short commit.
4. **Rust commit stamps.** `var/build/<binary>.commit` records the submodule
   commit a binary was built from. A clean checkout at the same commit with an
   executable binary skips cargo entirely; a missing stamp or binary, a moved
   commit, or a dirty checkout rebuilds. A dirty build records
   `<commit>+dirty`, so the next clean checkout at that commit still rebuilds.
   `cargo clean` remains part of a real build (ADR-0004's disk trade-off).
5. **Trash plugin.** `third-party/dsh-sandbox-policy-trash` has no build step.
   It is refreshed by the submodule update and by the per-profile link audit plus
   `dsh plugin update`. The command does not add the plugin to profiles that do
   not already declare it; `dsh-agent` installs it on first use.
6. **Read-only check.** `--check` does not pull, build, install, update, or
   write a stamp (it may resolve a release version over the network). It
   reports submodule state against the last fetch, Rust and TUI build state,
   the installed photocraft and magpie versions, magpie's portable link, and
   `pnpm outdated`.
7. **Scope flags.** `--no-submodules`, `--no-build`, `--no-photocraft`,
   `--no-magpie`, `--no-dsh`, and `--no-plugins` narrow the run;
   `--no-magpie-portable` only stops creating or maintaining the `bin/data`
   link. `install.sh` is not a separate install-only mode; both names run the
   same default flow.

## Consequences

- A fresh clone's `./install.sh` and an existing checkout's `dsh-upgrade` do the
  same thing. There is no second copy of the install logic to drift.
- `dsh-upgrade` now moves submodule commits, so it can leave the superproject
  with modified submodule pointers; `push-all` is the way to record them. This
  is the deliberate reversal of ADR-0013's "never moves a submodule commit"
  promise.
- A no-change refresh is fast: the Rust step is a stamp comparison, the TUI
  step is `dsh-pi-tui-build`'s stat pass, and photocraft is one release lookup.
  A changed Rust submodule is still a full rebuild because of `cargo clean`.
  magpie is also one lookup, but its latest release moves every few minutes, so
  an unpinned run may download about 100 MB; `MAGPIE_CLI_VERSION` pins it.
- A dirty submodule fails the run and rebuilds its binary until it is committed
  or reverted. That is noisy on purpose: the command cannot know whether the
  dirty source is newer than the last build.
- A dangling `link:` target is a failure instead of a profile that boots an old
  copy.
- `install.sh`'s download uses `tmp/` and `bin/trash`; there is no `rm` fallback.
- Symlink support is required for `install.sh` (macOS, Linux, WSL with zsh).
  Native Windows was already out of scope for the zsh launchers.
