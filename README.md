# dsh-agent

Launcher suite for [DSH](https://www.npmjs.com/package/@deepseek-ai/dsh): opinionated
entry points that give each session its own home, model endpoint, agent preset, and a
dangerous-command guard. It also carries the support files those launchers read and a
`dsh-upgrade` that builds what cannot live in git (`install.sh` is a symlink to it).

> **Status:** Stage 1 of the migration is done — the `bin/`, `assets/` and `var/` layout is
> in place. Stages 2–6 (secret gate, first commit, submodules, build, retiring
> `/opt/home/Bin`) are still outstanding, so `third-party/` is empty and the repository has
> no commits yet. The stage table in [`MIGRATION.md`](MIGRATION.md) is the current truth.

## Layout

```
bin/          everything executable and on PATH
assets/       tracked support files read by scripts (presets, patch overlays, AGENTS template)
third-party/  submodules: ai-bridge, micro-agent, dsh-purge-community, dsh-pi-tui,
              dsh-blender-plugin, dsh-permission-rules, dsh-sillytavern-presets,
              dsh-sandbox-policy-trash
var/          gitignored runtime state: var/logs/<tool>/, var/build/<binary>.commit
dsh-home/     gitignored DSH homes, one directory per launcher (may hold credentials
              and session history)
.env          local secrets, never committed
install.sh    symlink -> bin/dsh-upgrade (same command)
```

Decisions behind this layout are recorded as ADRs in [`docs/adr/`](docs/adr/); vocabulary
is in [`GLOSSARY.md`](GLOSSARY.md).

## Install

```sh
git clone --recursive https://github.com/darklinden/dsh-agent.git
cd dsh-agent
cp .env.example .env && chmod 600 .env   # fill in the values
./install.sh
```

`./install.sh` is a symlink to `bin/dsh-upgrade`, so a fresh clone runs the same
command an existing checkout uses to refresh itself. It initialises submodules,
builds the linked `dsh-pi-tui` checkout (`dist/` is gitignored, so a fresh clone
has no TUI build — see below), builds `bin/ai-bridge` and `bin/ma` with
`cargo build --release` (a no-op while `var/build/<binary>.commit` matches the
submodule commit, the checkout is clean, and the binary exists; a real build is
followed by `cargo clean` of the multi-GB `target/`), fetches `photocraft-cli`
from its GitHub release (macOS only —
elsewhere it warns and skips, or installs a binary you pass as
`PHOTOCRAFT_CLI=/path/to/photocraft-cli`), fetches `magpie-cli` from
`yetone/magpie` (macOS and Linux; skipped elsewhere), installs it as
`bin/magpie`, creates `var/` and `dsh-home/`, then upgrades the global dsh and
every profile. The magpie copy is portable: `bin/data` is a symlink to
`dsh-home/magpie`, so its settings, providers and logins stay in this repo
instead of the XDG config folder. Its data folder is separate from a globally
installed Magpie app's. An existing `bin/data` that points elsewhere is left
alone: the run reports the conflict and exits 1 rather than overwriting it. It
never edits your shell configuration; add this line yourself, above any older
copy of these scripts:

```sh
export PATH="/path/to/dsh-agent/bin:$PATH"
```

Requirements: `zsh` (every launcher and helper), `node`/`npm` for the global
dsh, `pnpm` (profile installs and the TUI build), a Rust toolchain (`rustup`)
when a binary needs rebuilding, `curl` for photocraft-cli and magpie-cli,
`unzip` for photocraft-cli, `shasum` or `sha256sum` for magpie-cli, and `git`
for submodules and the plugin install. `dsh` itself is installed or upgraded by
this command.

## Upgrade

`bin/dsh-upgrade` refreshes the sources and local build products, the global
dsh, then every profile's plugins:

```sh
dsh-upgrade          # submodules, local binaries, dsh@latest, then every profile
dsh-upgrade --check  # report submodule, binary, TUI, photocraft, magpie, dsh and profile status
```

Needs `node` and `pnpm` (`dsh plugin` forwards to pnpm); the dsh half also needs
a global `npm`. It refreshes submodules and local binaries first, upgrades dsh
next, and the profile updates then run npm's own global dsh
(`npm prefix -g`/bin/dsh), never a different dsh earlier on `PATH`. `--no-dsh`
skips the upgrade and uses the dsh already on `PATH` instead.

Each profile's `package.json`, `pnpm-lock.yaml` and `pnpm-workspace.yaml` are
copied to `backups/dsh-upgrade/<timestamp>/` before pnpm runs, and pnpm's output
is kept next to them as `pnpm.log`. If pnpm refuses the update because
`node_modules` was linked from another store, that profile is relinked once (a
frozen `dsh plugin -- install`) and the update retried; a failed update prints
the exact `cp` commands plus the `pnpm install` that rebuilds `node_modules`
from them. A profile that fails does not stop the others, and the command exits
1 if any failed. `--latest` lets pnpm cross the ranges in `package.json` (major
versions included, not with `--check`); `--no-dsh` / `--no-plugins` run one part
only.

`--check` reports submodule state (against the last fetch), Rust and TUI build
state, the installed photocraft-cli and magpie-cli versions (and magpie's
portable config state), and `pnpm outdated`; it downloads, builds, installs and
updates nothing.

Scope: submodules, local binaries (the Rust builds, TUI, photocraft-cli and
magpie-cli), the global dsh, and profile dependencies. Every submodule is
fast-forwarded to its `.gitmodules` branch tip
with `--ff-only`; a dirty, diverged, or wrongly-branched checkout is reported
and skipped, never stashed, merge-committed or reset. Moving a submodule HEAD leaves the
superproject's pointer uncommitted, so run `push-all` to record it — this
command never commits.

`bin/ai-bridge` and `bin/ma` are rebuilt only when `var/build/<binary>.commit`
does not match the submodule commit, the binary is missing, or the checkout is
dirty. A dirty build records `<commit>+dirty`, so a later clean checkout at the
same commit still rebuilds. The TUI checkout(s) are rebuilt with
`dsh-pi-tui-build` after the update (a no-op while `dist/` is current), and every
profile's `link:` dependency is checked for a live checkout; a dangling link is
a failure instead of a boot on an old copy. The trash grant plugin has no build
step: it follows its submodule and the profile update like every other `link:`
plugin.

`--no-submodules`, `--no-build`, `--no-photocraft` and `--no-magpie` skip their
steps; `--no-magpie-portable` leaves `bin/data` alone, so an unlinked copy uses
`$XDG_CONFIG_HOME/magpie` or `~/.config/magpie`; `--no-dsh` / `--no-plugins`
run one part only. The Blender plugin is loaded by file path, so a dsh upgrade
may need its rebuild. If dsh reports an incompatible plugin at boot, review the
printed `dsh plugin ... allow-version` command before granting it.

Run it from a normal shell: an agent tool shell routes `git` through the suite
guard, which blocks `git pull`/`git merge`, so the submodule step only
initialises missing checkouts and warns instead of moving existing pointers.

## Entry points

| command | what it does |
|---|---|
| `dsh-agent` | a DSH session with its own home, endpoint, preset, guard and an `AGENTS.md` symlinked to the repo template |
| `dsh-stop` | list running or stop the `dsh-pi-tui` Daemon Hosts under `dsh-home/` (`-l`, `<home>`, `--all`) |
| `dsh-photocraft` | `dsh-agent` with the Photocraft automation scope |
| `dsh-jailbreak` | `dsh-agent` with the purge plugin installed into the profile |
| `dsh-blender` | `dsh-agent` in the Blender home, with the Blender plugin row (needs the `dsh-blender-plugin` submodule built) |
| `dsh-sillytavern` | `dsh-agent` in its own home with a SillyTavern AI preset imported as the active TUI prompt layer (no Web UI needed) |
| `dsh-upgrade` | refresh submodules, `bin/ai-bridge`/`bin/ma`, the TUI build, `bin/photocraft-cli`, `bin/magpie`, the global dsh, and every plugin in `dsh-home/*/profiles/*`; `install.sh` is a symlink to it (see `--help`) |
| `dsh-pi-tui-build` | build the local `dsh-pi-tui` checkout the profiles link (`--check` reports, `--force` rebuilds) |
| `gen-img-grsai` | generate or edit images through GrsAI Nano Banana / GPT Image: pass `-i` zero or more times for text-to-image or image-to-image, submit asynchronously, poll, and save the result locally; reads its API key from Bitwarden with `bw get password grsai` (unlocked vault and exported `BW_SESSION` required), reads optional `GRSAI_BASE_URL` from the process or repository `.env`, and `--help` lists every supported model with its parameter enums |
| `ai-bridge`, `ai-bridge-with-log` | the local model bridge, foreground or logged in the background |
| `ccc`, `commit` | small helpers |
| `pull-all`, `push-all` | pull/push this superproject and every submodule, with pointer consistency checks |
| `trash` | move files/directories to the real OS trash (macOS, Linux, WSL) |
| `comment-remover` | remove code comments under a directory: dry run by default, `--write` applies, `--check` gates |
| `wrong-cmd`, `wrong-cmd-subcmd`, `wrong-cmd.d/` | the guard (see below) |

## Configuration

`.env` at the repository root. See [`.env.example`](.env.example) for the required
endpoint, MCP and ccc variables plus the optional switches. Three of them are secrets:
`DDD_AUTH_TOKEN`, `TAVILY_API_KEY`, `CCC_AUTH_TOKEN`.

The session's context window is discovered at launch from the endpoint it is about to
use: `dsh-agent` requests `<base>/v1/models` (with the same token), matches the current
model — or accepts the only entry, because a gateway such as ai-bridge may force a
different upstream model than `DDD_MODEL` — and reads the window from
`max_input_tokens` (Anthropic's field), `context_window`, `context_length`,
`top_provider.context_length` or `max_model_len`. ai-bridge serves the value declared by
the active profile's `context_window`, so switching the bridge between a 256k and a 1M
upstream needs no launcher or `.env` edit. A direct OpenAI endpoint exposes no window at
all, and an older gateway may not implement the route: the explicit fallback is
`DDD_CONTEXT_WINDOW`, and the final fallback is pi-ai's own 262144. The lookup is one
bounded request (1 s connect, 3 s total); a missing `curl`/`jq`, a 4xx, a timeout or an
unfamiliar body only falls back and never fails the launch (a black-holed endpoint can
delay it by up to the 3 s cap).

## Composition

Every launch composes the same rows — the `dsa` provider route, the default
model, the Tavily MCP server, the preset takeover that disables the built-in
`time-context` and `latest-reminder` readings and keeps `web_fetch` while
dropping `web_search`, the permission-rule table and the trash grant — into
`$DSH_HOME/cordis.patch.yml`, the home layer dsh applies over every profile's own
`cordis.patch.yml` and below an explicit `--patch`. The generated rows sit
between two marker comments; whatever you write outside them is preserved
verbatim.

The preset takeover is derived from the installed preset at launch for
`standard`, `ptc`, `cordis` and `chat`. `DSH_TIME_CONTEXT=off` (the default)
disables the preset's clock/date reminder row — `time-context` in `standard`,
`ptc` and `cordis`, `latest-reminder` in `chat` — so no periodic time or
browser-zone readings and no per-turn date reminder are injected;
`DSH_TIME_CONTEXT=on` keeps the stock row. `DSA_WEB_SEARCH=on` likewise keeps
the stock `web_search` tool instead of dropping it. `minimal` ships neither
clock row and stays unchanged.

The placement is what makes the route reach the Host: since dsh-pi-tui 0.6 the
TUI is a split process — the Client runs `dsh`, and a supervisor-started Host is
what creates the Agents — and the Host boots with the home directory but with
none of the launcher's `--patch` files. Mounted only as overlays, the rows
configured the Client and left the Host on dsh-base's
`provider: deepseek-official` default, which needs `DEEPSEEK_API_KEY` and fails
at the first request with `MISSING_CREDENTIAL`. `DSH_HOME_PATCH=off` returns to
`--patch`-only mounting: Client-only, so a single-process TUI only.

The home layer also means a plain `dsh --profile pi-tui` in that home inherits
the deployment route. The rows hold environment-variable *names*, never keys.

A Host left behind by another dsh release still owns this profile's local
registry. The launcher reports it — pid, recorded dsh/bundle versions — with
the exact `DSH_HOME=... dsh --profile ... daemon stop` command for that profile,
instead of letting the Client die with `HOST_PROTOCOL_INCOMPATIBLE` /
`HOST_START_TIMEOUT`; it never kills the process itself, because that Host may
serve a session in another terminal.

## Daemon lifecycle

`dsh-agent` defaults to the `dsh-pi-tui` Daemon backend; an explicit
`DSH_PI_TUI_BACKEND` still overrides that default for one launch, and newer
`dsh-pi-tui` builds reject the retired `direct` value. Each Profile has one
Host; `dsh-agent` normally launches `pi-tui`, so a home has one Host in the
usual case. Several TUIs started from the same home and Profile are clients of
that Host and can run independent Sessions, while different homes or Profiles
have separate Hosts. `/exit` or closing the terminal disconnects only that
client: the Host and any work it is still running keep going.

`dsh-stop` finds installed TUI profiles under `dsh-home/`, checks their Daemon
instance records and Host PIDs, and asks the official read-only `daemon status`
command to confirm that those Hosts are still running. It manages the confirmed
repo-local Hosts through DSH's authenticated control command; it never kills a
PID.

```sh
dsh-stop -l          # list running <home><TAB><profile> pairs
dsh-stop dsh-agent   # stop every running dsh-pi-tui profile Host in that home
dsh-stop --all       # stop every running dsh-pi-tui Host in this checkout
```

`-l` prints nothing when no Host is running. Naming an installed home whose
Hosts are already stopped is a successful no-op. Stopping a Host interrupts its
in-flight Turns and Jobs, but does not delete Sessions, history, credentials or
profiles. Run it when retiring a Host after changing `.env` or generated
configuration, or after updating the TUI or plugins: a running Host keeps the
environment and build it started with. `--all` covers only running
`dsh-pi-tui` Hosts discovered under this checkout's `dsh-home/`, not unrelated
DSH processes. `dsh-agent` does not stop Hosts on exit, so multiple TUIs sharing
a home do not terminate each other's work.

## The guard

`dsh-agent` prepends `bin/wrong-cmd.d/` to `PATH` immediately before `exec`;
`dsh-photocraft`, `dsh-jailbreak`, `dsh-blender` and `dsh-sillytavern` inherit it by
exec'ing `dsh-agent`. `DSH_GUARD_ROOT` selects another guard bundle directory (default
`bin/`); `DSH_BLENDER_GUARD_ROOT` remains a legacy alias read by `dsh-blender`.
Every guarded name is a symlink in that directory — `rm`, `ssh`, `dd`, `mkfs`, … resolve
to `wrong-cmd`, while `git`, `npm`, `pnpm` resolve to `wrong-cmd-subcmd`, which refuses
the dangerous subcommands and passes everything else through. To guard another command,
add a symlink to the directory; the listing is the guarded set. Scope is `PATH`
resolution only.

## The TUI bundle

`dsh-agent` boots `dsh --profile pi-tui`, and that profile links the TUI bundle
from the `third-party/dsh-pi-tui` submodule instead of installing the published
package (ADR-0013). A TUI change is a checkout edit plus a build:

```sh
# edit third-party/dsh-pi-tui/src/...
dsh-pi-tui-build     # install once, then pnpm build; a no-op while dist/ is current
dsh-agent            # links it on first use, then boots it
```

The launcher links it per profile on first use (`dsh plugin -- add <checkout>`),
checks that the profile's `node_modules` really resolves to that checkout (a
half-finished add must not keep booting the previous copy), rebuilds only when
the sources are newer than the last build, and shows the result as
`TUI: @xmoon76/dsh-pi-tui <- <checkout>` in its status block. A missing checkout
or a failed build with no profile linked yet falls back to the published package
with a warning — a profile that already links the checkout is the exception, it
never switches source behind your back; a failed rebuild with a previous build on
disk boots that build and says so; a link that resolves to nothing is refused
with the repair command rather than booted on the old copy. `DSH_PI_TUI_SOURCE=npm` keeps the published
package — against an already-linked profile it prints the exact revert command
instead of pretending to have switched.

`dsh-upgrade` updates the submodules and rebuilds the checkout; `install.sh` is
the same command, so a fresh clone builds it too. The checkout pins
`pnpm` in `packageManager`; where that pin cannot be materialized (read-only
`HOME`, a sandboxed home), the build retries once with the `pnpm` on `PATH`.

## Permission rules

`dsh-agent` mounts `assets/permission-rules.patch.yml` as part of the
[composition](#composition) and installs `@darklinden/dsh-permission-rules` into
the profile on first
use (install-once, like the jailbreak plugin). The table declares `deny` / `ask` rules
matched against a tool name plus one narrow surface — shell command, file path,
URL, or serialized arguments — so the A2 (no `rm`) and A4 (no secrets) statements
in `AGENTS.md` are enforced at the tool boundary as well as in prose. Command
rules can be scoped to simple commands: the plugin splits `&&` / `;` / `|`
lines, resolves quotes, and strips `sudo` / `timeout` / `env` wrappers before
matching, so `echo rm` is allowed while `sudo rm` and `git -C repo commit` are
caught.

A `deny` is returned before any slower reviewer and again from the monotonic tool
guard, so neither an LLM reviewer (the experimental Auto preset) nor a human
approval can override it; an `ask` goes through the normal approval flow and
becomes a denial under `approval: never` (Full access, delegated children). The
plugin never changes the sandbox mode or the approval policy, so the
`/permission` presets stay intact.

`DSH_PERMISSION_RULES=off` launches without the patch; `_PATCH`, `_SOURCE` and
`_PKG` move the rule file, the install source and the package name. The rules are
a policy aid, not the isolation boundary: patterns run on text and can be dodged
by quoting or encoding, while the sandbox and approval policy remain what
confines effects.

## Trash grant

`dsh-agent` mounts `assets/sandbox-policy-trash.patch.yml` as an additional
layer of the [composition](#composition) and installs
`@darklinden/dsh-sandbox-policy-trash` into the profile on first use. The plugin
grants the OS trash directory — macOS `~/.Trash`, Linux
`$XDG_DATA_HOME/Trash` or `~/.local/share/Trash` — as an additional writable
root for `workspace-write` Sessions, so the system `trash` command used by
`bin/trash` is not blocked by the sandbox. The grant is per Session and
runtime-only: it never changes `sandbox/mode` or `approval/policy`, and it is
removed when the Agent is disposed.

`DSH_TRASH_GRANT=off` launches without the patch. `_PATCH`, `_SOURCE` and `_PKG`
move the grant patch, install source and package name. The patch row names a
fixed package, so a non-default `_PKG` needs a matching `_PATCH` that names that
package; the launcher refuses the default patch in that case instead of mounting
an unresolvable row. `_SOURCE` is used only when the plugin is not already
installed; re-run `dsh plugin add` to switch an installed copy. A missing plugin
or a failed install costs a warning and an unpatched launch, never the boot; a
patch file that exists but is malformed is trusted configuration and can still
fail at load.

The plugin rejects symlinked or aliased trash paths, matching the sandbox's own
additional-root validation. On a system whose `$HOME` or `$XDG_DATA_HOME` is a
symlink, edit `assets/sandbox-policy-trash.patch.yml` (or point `_PATCH` at a
copy) and add `roots: ['/physical/path/to/Trash']` to the row's `config`.

The plugin is the `third-party/dsh-sandbox-policy-trash` submodule. A fresh
checkout needs `git submodule update --init third-party/dsh-sandbox-policy-trash`
(or `./install.sh`).

## SillyTavern presets

`dsh-sillytavern` is a thin front end for `dsh-agent` with its own home
(`dsh-home/dsh-sillytavern`) and the `dsh-sillytavern-presets` plugin installed into
that home's `pi-tui` profile. On first use it bootstraps `@xmoon76/dsh-pi-tui@0.5.6`
when the profile is missing, installs the plugin from the checked-out
`third-party/dsh-sillytavern-presets` submodule, imports one SillyTavern **AI preset**
and selects it before the TUI starts. The plugin's own settings page is a Web client
the TUI never mounts; this launcher is the supported way to point the TUI at a preset.

An "AI preset" here is the JSON with `prompts` / `prompt_order` / `temperature` /
`openai_max_tokens` — SillyTavern's AI Response Configuration. It is not a character
card, worldbook, chat log or the preset's display regex. The plugin injects the active
prompts as one System Prompt section and applies temperature/maxTokens to the request;
the other sampler fields are preserved by the plugin but not applied.

The preset comes from `DSH_SILLYTAVERN_PRESET`; the default is the repo's
`assets/sillytavern/preset.json` when that file exists. The import is
idempotent by content hash: an unchanged file is only re-selected, a changed file
imports a new preset, selects it and archives the previous launcher-managed one.
`DSH_SILLYTAVERN_IMPORT=off` skips the import, `_FORCE_IMPORT=on` re-imports even when
unchanged, and `_BOOTSTRAP=off` reports a missing profile instead of installing one.
The plugin store is
`dsh-home/dsh-sillytavern/plugin-data/dsh-sillytavern-presets/presets.json`;
`launcher-import.json` next to it records the source path, hash and preset id.

First install needs the plugin submodule: `git submodule update --init
third-party/dsh-sillytavern-presets` (or `./install.sh`). Set
`DSH_SILLYTAVERN_PLUGIN_SOURCE` to another directory, tarball or git spec to override it.
The preset becomes system instructions and can conflict with `AGENTS.md` or the
conversation's own rules. The permission rules still deny/ask at the tool boundary, but
the model's behaviour can change; only import presets you trust.

## Trash

`bin/trash` is the suite's cross-platform deletion path. It never invents a
`~/.trash`: macOS uses a real `trash` binary when installed, then Finder, then a
same-filesystem `mv` fallback into `~/.Trash`; Linux uses `gio trash` /
`trash-cli` and falls back to the freedesktop XDG Trash; and WSL sends
`/mnt/<drive>` paths to the Windows Recycle Bin while keeping Linux-side files in
the XDG Trash. The `mv` fallbacks append `-YYYYMMDDHHmmss-<random>` to the trash
entry name and use `mv -n`, so an existing entry is never overwritten. The macOS
fallback does not create Finder's Put Back metadata. `bin/trash` accepts one or
more paths, refuses `/` and drive/mount roots, and on success logs
`trash <path> => <trash location>` to stderr.

## Comments

`bin/comment-remover` removes explanatory comments from every supported code file under a
path (unknown extensions are skipped; `--verbose` lists them). It is dry-run by default:
the summary names each file it would rewrite, and `--write` applies the change through an
atomic same-directory replace. `--check` exits 1 when any removable comment exists (or a
file fails), so a repository can gate on it. Machine-read directives — shebang,
`eslint-disable`, `@ts-expect-error`, `# type: ignore`, `//go:build`, SPDX/license headers,
`sourceMappingURL` — are kept and reported. The walk skips `.git`, `node_modules`, vendored
trees (`third-party`, `third_party`, `vendor`, `deps`, `external`), build outputs and
caches; `--verbose` lists what was skipped and why. There is no automatic backup: run the
dry run first, and keep the tree in git before `--write`. See
[ADR-0016](docs/adr/0016-no-code-comments.md).

## License

MIT — see [LICENSE](LICENSE).
