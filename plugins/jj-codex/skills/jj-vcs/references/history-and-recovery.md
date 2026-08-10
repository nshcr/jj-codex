# History and recovery

## Stacked changes

- Inspect the stack before rewriting it:
  ```bash
  jj --no-pager log -r '(@ | ancestors(@, 8) | @::)'
  ```
- Prefer `jj new -A <rev>` or `jj new -B <rev>` for inserting a new change into a stack.
- Prefer explicit rebase modes: `jj rebase -r <rev> -A <target>` for one change, `jj rebase -s <rev> -o <target>` for a subtree, and `jj rebase -b <rev> -o <target>` for a branch-shaped stack.
- Use `jj absorb <fileset>` for fixups only after reviewing `jj diff`; use `jj absorb -i` or `--tool <name>` to select hunks, and review the result with `jj op show -p`. Unselected or unabsorbable hunks remain in the source change.
- Use `jj evolog -r <rev> -p` when a change's content unexpectedly changed across rebases, squash, split, or absorb.
- Avoid `jj edit` as the default way to resume work; jj help recommends `jj new` plus `jj squash`. Use `jj edit <rev>` only when directly editing that existing change is intentional.
- `jj next` and `jj prev` create a new empty working-copy commit by default. Add `--edit` only when direct editing is intended.

## Run commands across changes (0.43+)

- By default, treat `jj run` as a history-rewriting command: it checks out each selected revision in an isolated working copy, runs the command, amends that revision, and rebases descendants. In 0.44, revisions start oldest-first.
- Preview an explicit revset, ensure the command is deterministic and non-interactive, then run it with bounded concurrency:
  ```bash
  jj --no-pager log -r '<revset>'
  jj run -r '<revset>' -j <jobs> -- <command> <args...>
  jj op show -p
  ```
- Use `--restore-descendants` only when descendants' final content must remain unchanged; the default propagates rewritten diffs through descendants.
- Use `--ignore-changes` for a repository-read-only test or lint pass; it discards command changes and can run on immutable commits, but it does not prevent network, credential, deployment, or other external side effects.
- Use `--passthrough` only with one job when direct subprocess output is needed. Use `--ignore-errors` only when failed revisions will be inspected separately; it continues after subprocess failures and can make aggregate exit status unsuitable as the acceptance signal.
- Use `--clean` when cached build artifacts could invalidate results. Otherwise, expect private working copies and build artifacts to be reused between invocations.
- Treat the executed command as arbitrary code. Do not use `jj run` for commands with network, deployment, credential, or other external side effects without explicit user approval.

## Recovery

- jj records repository operations in the operation log.
- For accidental history edits, inspect first:
  ```bash
  jj op log
  jj op show <operation>
  jj --at-op=<operation> log
  ```
- Prefer `jj undo` for the most recent bad operation.
- Use `jj op restore <operation>` only after identifying the target operation and previewing the repo state with `--at-op`.
- Use `jj op diff --from <operation> --to <operation>` or `jj op show -p <operation>` to compare repository-state changes. Use `jj op revert <operation>` when reversing a specific operation is clearer than undoing the latest one.
- `--no-integrate-operation` still creates a detached operation for commands that accept it and does not update the working copy. Inspect it with `jj --at-op=<id>` and integrate deliberately with `jj op integrate <id>`. In 0.44, Git fetch, push, and export reject this flag; use command-specific preview such as `jj git push --dry-run`.
