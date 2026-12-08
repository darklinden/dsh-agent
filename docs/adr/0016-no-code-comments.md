# ADR-0016: Code carries no comments, and `comment-remover` enforces it

## Status

Accepted (2026-12-08)

## Context

Every DSH session loads the AGENTS template on every turn, and code is the material
the agent reads most. Explanatory comments spend that context, age into claims that
contradict the code, and steer the model with prose that is not executable — a stale
comment is worse than none when the model follows it instead of the code. The suite
spans many languages and repos, so a habit recorded only in one repository's
instructions drifts; and the existing tree is deliberately comment-documented (every
`bin/*` script opens with a header), so a prose ban without a tool leaves agents
hand-editing comment blocks.

Two existing decisions make a single fix possible. `assets/global-AGENTS.md` is the one
copy of the user-global instructions, symlinked into every DSH home (ADR-0009), so a
hard gate there reaches every session and repository. `bin/` is the flat directory put
on `PATH` (ADR-0005), so a script there is reachable from any session.

## Decision

1. A7 in the global AGENTS template: code written or edited carries no explanatory
   comments — no line, block, or TODO/FIXME notes. Names carry the "what"; `docs/`, an
   ADR, the commit message, or the tool's `--help` carry the "why".
2. Machine-read directives stay: shebang, coding/encoding declarations, `eslint-disable`,
   `@ts-expect-error`, `# type: ignore`, `//go:build`, `// +build`,
   `SPDX-License-Identifier`/license headers, `sourceMappingURL`, and the
   format/lint/coverage pragmas the tool recognises. The tool keeps and reports them.
3. `bin/comment-remover` is the one supported way to clear a tree. It is dry-run by
   default; `--write` rewrites through an atomic same-directory replace; `--check` exits
   1 when a removable comment exists (or a file fails); `--exclude`, `--verbose`,
   `--no-verify` and `--self-test` cover the rest, and `--` terminates options. It never
   follows symlinks, skips binary, non-UTF-8, oversized and vendored/cache trees, and
   preserves BOM, CRLF style and file mode.
4. The tool itself carries no comments, so A7 is self-demonstrating; its contract lives
   in `--help` and the README.
5. This decision does not strip the comments already in the repository. A7 binds code
   written or edited from now on; a tree is cleaned only when someone explicitly runs
   the tool, reviews the dry run, and passes `--write`.

## Consequences

- Agents stop paying context for prose and stop following claims the code no longer
  makes; the cost is that rationale must be reached in `docs/`, an ADR or the history.
- The ban is checkable (`comment-remover --check`) instead of a style preference that
  drifts per repository.
- The directive whitelist is a moving target: a new pragma must be added to the tool or
  it will be deleted. The list deliberately errs toward keeping comments (under-removal
  over corruption).
- The lexers are heuristics across many languages. When a construct cannot be classified
  confidently the file is skipped with an error and exit 1 rather than guessed. Known
  gaps: MySQL `#` comments are not treated as comments; Python docstrings are
  documentation and preserved; TS/TSX/JSX have no local syntax checker, and a `.js`
  file containing JSX is written unverified.
- There is no automatic backup: the dry run is the review, and git is the recovery path.
  `--write` stays a deliberate step.
- `bin/comment-remover` is the rare `bin/` script whose documentation is not a header
  comment, because A7 forbids one. This ADR is the record of why.

## Alternatives considered

- **A lint rule per repository** (ESLint, ruff, …) — language-specific, needs
  per-repo configuration, and cannot remove existing comments.
- **Auto-strip on every launch** — rewrites user trees without review and is
  irreversible without a backup.
- **A ban in this repository's `AGENTS.md` only** — does not reach other DSH homes and
  repos, and hand-editing comment blocks drifts.
- **Strip every comment, directives and license headers included** — breaks builds, type
  checks, format gates and license compliance.
- **Treat docstrings as comments** — docstrings are documentation consumed by tooling;
  removing them is a separate and riskier decision.
- **Automatic backup under `backups/`** — deliberately declined; the dry run plus git is
  the agreed safety net.

## References

- ADR-0005 — executables live in `bin/`
- ADR-0009 — the AGENTS template is symlinked into every DSH home
- `assets/global-AGENTS.md` — A7
- `bin/comment-remover` — `--help`
- `README.md` — "Comments"
- `GLOSSARY.md` — `comment-remover`
