---
name: git-commit
description: "Commit git changes with a Conventional Commits message, invoked explicitly as /git-commit [--staged | --all]."
user-invocable: true
disable-model-invocation: true
---

# /git-commit

Commit changes using a message derived from the actual diff.

## Modes

- `/git-commit` or `/git-commit --staged`: commit only the changes already staged in the index. This is the default.
- `/git-commit --all`: stage and commit all changes in the current repository and its nested submodules.
- Any other invocation: show this usage and stop without changing the index or history.

## Commit message format — Conventional Commits

Every commit message MUST follow this format:

    type(scope): subject

    body

- **type** must be one of: build, chore, ci, docs, feat, fix, perf, refactor, revert, style, test
- **scope** is optional (parenthesized). Use a short noun describing the area changed.
- **subject** must be lowercase, no trailing period, describe the change concisely.
- The entire header line (type + scope + ": " + subject) must be ≤ 72 characters.
- Body is optional. If used, separate from subject with a blank line. Each body line ≤ 100 characters.
- Breaking changes: add `!` after the type/scope, e.g. `feat!: drop support for X`
- If a scope is not clearly applicable, omit it: just `type: subject`.

Describe only what the committed changes actually do. Use the body when the subject alone would hide an important consequence, migration, or reason that is visible in the diff.

## Staged mode

1. Run `git rev-parse --is-inside-work-tree`. If it fails, report that this is not inside a git work tree and stop.
2. Run `git diff --cached --quiet`. Exit 0 means nothing is staged: report that and stop without creating an empty commit or falling back to unstaged changes. Exit 1 means staged changes exist. Treat any other exit as a git error and stop.
3. Run `git diff --cached --name-status`, then `git diff --cached`. The staged index is the only input for the commit message.
4. Generate one message using the format above, then run `git commit -m "<message>"`. The commit must contain exactly the current staged index.

Never run `git add`, `git status`, or any `git submodule` command in this mode. Never use `git commit -a`, `--all`, `--amend`, `--allow-empty`, `--no-verify`, or a pathspec. Do not commit unstaged or untracked changes. If the staged list contains a submodule pointer, treat it as an ordinary path: do not enter that submodule or commit inside it.

## All mode

1. Run `git rev-parse --show-toplevel` to get the current repository root. Never go above it. If this root is itself a submodule of a larger repository, leave the parent untouched.
2. List nested submodules under this root with `git submodule foreach --recursive 'echo "$sm_path"'`. Process them from deepest to shallowest.
3. For each submodule, run `git -C <submodule_path> status --porcelain`. If there are no changes, skip it. Otherwise inspect its pending changes, generate a message using the format above, then run `git -C <submodule_path> add -A` followed by `git -C <submodule_path> commit -m "<message>"`. Do not inspect or commit in any repository outside this submodule tree.
4. Back at the root, run `git status --porcelain`. If there are no changes, including no updated submodule pointers, report that there is nothing to commit. Otherwise inspect the root changes, generate a message using the format above, then run `git add -A` and `git commit -m "<message>"`.

Only stage with `add -A` in this mode. Never use `--amend`, `--allow-empty`, `--no-verify`, or a pathspec on any repository.

## Report

On success, report each created commit's short hash and full message. On failure, report the git error, leave the repository for the user to resolve, and do not retry with bypass flags.
