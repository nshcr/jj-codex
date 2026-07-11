---
name: jj-vcs
description: Use Jujutsu (jj) version control in Codex. Trigger when the user mentions jj, Jujutsu VCS, jj-vcs, colocated Git repositories managed by jj, workspaces/worktrees, revsets, bookmarks, operation-log recovery, stacked changes, or asks for jj command guidance.
---

# Jujutsu (jj) VCS

Use this skill when working in a repository managed by Jujutsu (`jj`), the Git-compatible version control system. Treat `jj` as the source of truth; use Git only for read-only interoperability checks unless the user explicitly asks for raw Git.

## First checks

- Confirm `jj` exists with `command -v jj` or `jj --version`.
- Detect a jj repo with `jj root`; in a colocated repo, expect both `.jj/` and `.git/`.
- Inspect before editing or history operations:
  ```bash
  jj st
  jj --no-pager log
  jj bookmark list
  ```
- If a command name or flag fails, run `jj help <command>` and adapt to the installed version. Treat installed help as authoritative over this skill or the generated online CLI reference. This skill is verified against local `jj 0.43.0`.

## Core model

- The working copy is automatically represented as a commit. There is no Git-style staging index.
- Edits belong to the current change until the user creates a new change, usually with `jj new`.
- `@` means the working-copy commit. `@-` is its parent. `root()` is the root commit.
- Commit IDs and change IDs are distinct. Prefer change-oriented workflows unless the user asks for exact commit IDs.
- Conflicts can be committed. Do not assume a conflicted state blocks all history operations.
- Bookmarks are named refs, not the same thing as Git's current branch. Moving a bookmark is explicit.
- Workspaces are jj's equivalent of Git worktrees. Each workspace has its own `@`.
- Mutable history is normal in jj. Immutable and private commit policy comes from config and revsets, not from Git branch conventions.
- Resolve bookmarks and tags with jj names such as `main` or `main@origin`. In 0.43, Git-like symbols such as `refs/heads/main` no longer resolve, and the removed `git_head()`/`git_refs()` functions must not appear in revsets or templates.

## JJ/Git Boundary

- In a jj repo, use `jj` as the source of truth for commits, changes, working-copy state, history rewriting, bookmarks, workspaces, sparse checkout, conflict resolution, fetch, and push.
- Use raw `git` only for read-only compatibility checks, such as inspecting `.git`, reading remote URLs, or running third-party tools that only understand Git object data.
- Safe raw Git reads include `git status --short`, `git remote -v`, `git log --oneline --decorate -n <n>`, `git show <rev>`, `git cat-file`, and tooling that only reads repository data.
- Do not use raw Git mutating commands in a jj-managed repo: `git add`, `git commit`, `git checkout`, `git switch`, `git reset`, `git rebase`, `git merge`, `git cherry-pick`, `git worktree`, `git branch -f`, `git tag`, `git fetch`, or `git push`.
- Use `jj git clone`, `jj git init`, `jj git remote`, `jj git fetch`, and `jj git push` instead of the matching Git network/setup commands.
- In colocated workspaces, `.git/` exists and regular Git tools can operate on the repo, but jj automatically imports/exports with the underlying Git repo. Do not run `jj git import` or `jj git export` there unless diagnosing a sync problem.
- In non-colocated workspaces, Git data is hidden under `.jj/`; use `jj git root` to find it and prefer `jj git ...` commands over raw Git.
- Before changing colocation, run `jj git colocation status`. Treat `jj git colocation enable/disable` as a repo-layout change requiring explicit user intent.
- If an external tool mutates Git refs or commits behind jj's back, inspect with `jj st`, `jj --no-pager log`, `jj git import`, and `jj op log` before doing any other mutation.

## Safe workflow defaults

1. Inspect current state:
   ```bash
   jj st
   jj --no-pager log
   ```
2. Edit files normally. Do not run `git add`; jj snapshots automatically.
3. Shape changes with the smallest fitting command:
   ```bash
   jj new
   jj commit -m "message"
   jj squash --use-destination-message
   jj split <fileset> -m "message"
   jj restore <fileset>
   jj describe -m "message"
   ```
4. Review before reporting done:
   ```bash
   jj diff --git
   jj st
   ```

Use `jj restore` carefully: inspect `jj diff` first, and pass explicit `--from`/`--to` revisions when moving or discarding content would otherwise be ambiguous.
Use `jj commit -m "message"` when the current change is ready and Codex should leave a new empty working-copy change on top. Use `jj describe -m "message"` when only the current change metadata should change.
Use `jj squash` carefully in automation: if source and destination both have non-empty descriptions, pass `-m "message"` or `--use-destination-message` to avoid an editor prompt.
Use `jj split` only with explicit filesets plus `-m` in non-interactive runs; without filesets it starts a diff editor.
Use `jj diffedit -r <rev>` only when interactive hunk selection is intended. The builtin diff editor is hunk-oriented; do not promise arbitrary line- or token-level selection.
Use `jj metaedit -r <rev>` for author, committer, or timestamp metadata changes; use `jj describe` for ordinary description changes.
Use `jj revert -r <rev> -o <target>` to apply an inverse change while preserving the original revision; use `jj restore` when replacing selected paths or content in an existing change.

## Stacked Changes

- Inspect the stack before rewriting it:
  ```bash
  jj --no-pager log -r '(@ | ancestors(@, 8) | @::)'
  ```
- Prefer `jj new -A <rev>` or `jj new -B <rev>` for inserting a new change into a stack.
- Prefer explicit rebase modes: `jj rebase -r <rev> -A <target>` for one change, `jj rebase -s <rev> -o <target>` for a subtree, and `jj rebase -b <rev> -o <target>` for a branch-shaped stack.
- Use `jj absorb <fileset>` for fixups only after reviewing `jj diff`; review the result with `jj op show -p`.
- Use `jj evolog -r <rev> -p` when a change's content unexpectedly changed across rebases, squash, split, or absorb.
- Avoid `jj edit` as the default way to resume work; jj help recommends `jj new` plus `jj squash`. Use `jj edit <rev>` only when directly editing that existing change is intentional.
- `jj next` and `jj prev` create a new empty working-copy commit by default. Add `--edit` only when direct editing is intended.

## Workspaces

- Use jj workspaces instead of Git worktrees:
  ```bash
  jj workspace add ../repo-task -r <rev> --name task
  jj workspace list
  jj workspace forget task
  ```
- If no `-r` is supplied, the new workspace starts from the current workspace's parent(s), not necessarily the visible bookmark the user has in mind.
- If the new workspace should include the full tree even when the current workspace is sparse, pass `--sparse-patterns full`.
- Do not use `git worktree` in a jj-managed repository unless the user explicitly asks for Git-level behavior.

## Git interop and review

- Use `jj git fetch` and `jj git push` for remote Git synchronization.
- Use `jj bookmark set <name> -r <rev>` to create or update a named review head. Use `jj bookmark move <name> --to <rev>` only for an existing bookmark.
- Use `--allow-backwards` only when deliberately moving a bookmark backwards or sideways.
- Before pushing, inspect bookmarks:
   ```bash
   jj bookmark list
   ```
- Preview then push explicit bookmarks:
  ```bash
  jj git push --dry-run --remote origin --bookmark <name>
  jj git push --remote origin --bookmark <name>
  ```
- jj does not derive the push remote from tracked remote bookmarks. Pass `--remote` when the target is not obvious.
- For ad-hoc review heads, prefer `jj git push --dry-run --remote origin --change <rev>` or `--named <name>=<rev>` before the real push.
- Use `--allow-private` or `--allow-empty-description` only after confirming repo policy.
- Do not use raw `git push` from a colocated jj repo unless the user explicitly asks and you have checked the consequences.

## Conflicts

- Conflicts can live in commits, but report them clearly before claiming work is complete.
- List conflicts first:
  ```bash
  jj resolve --list
  ```
- Prefer direct file edits for simple marker conflicts. Use `jj resolve <fileset> --tool <name>` only when an external merge tool is configured and acceptable.
- Built-in `--tool :ours` or `--tool :theirs` chooses a side; do not use either without explicit user intent.

## Monorepos and sparse workspaces

- Inspect sparse state before changing it:
  ```bash
  jj sparse list
  jj file list -r @
  ```
- Prefer non-interactive sparse changes with `jj sparse set --add <path>`, `--remove <path>`, or `--clear --add <path>`; avoid `jj sparse edit` in automation because it opens an editor.
- Use `jj sparse reset` only when the user wants all files present in the working copy.
- Use `jj file show`, `jj file list`, `jj file search`, and `jj file annotate` for read-only inspection instead of raw Git plumbing.

## Formatting and generated fixes

- Use `jj fix <fileset>` only when repo config defines deterministic fix tools.
- Before `jj fix`, inspect the target revset and files. Afterward review with `jj op show -p` and `jj diff --git`.
- For stack-wide formatting, prefer an explicit source revset such as `jj fix -s 'reachable(@, mutable())' <fileset>`.

## Run commands across changes (0.43+)

- Treat `jj run` as a history-rewriting command, not as a read-only test loop. It checks out each selected revision in an isolated working copy, runs the command, amends that revision, and rebases descendants.
- Preview an explicit revset, ensure the command is deterministic and non-interactive, then run it with bounded concurrency:
  ```bash
  jj --no-pager log -r '<revset>'
  jj run -r '<revset>' -j <jobs> -- <command> <args...>
  jj op show -p
  ```
- Use `--restore-descendants` only when descendants' final content must remain unchanged; the default propagates rewritten diffs through descendants.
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
- `--no-integrate-operation` still creates an operation but leaves it detached and does not update the working copy. Inspect it with `jj --at-op=<id>` and integrate deliberately with `jj op integrate <id>`; do not mistake the flag for a dry run because external side effects such as pushes still happen.

## Config, revsets, and templates

- Inspect config with `jj config list`, `jj config get <name>`, and `jj config path` before changing behavior.
- Use `jj config set --repo ...` for repo-local behavior and global config only when the user explicitly wants it.
- Use `jj config gc` only to remove config directories for repositories whose paths no longer exist; it is maintenance, not general repository garbage collection.
- Common policy/config areas: `user.name`, `user.email`, `revsets.*`, `templates.*`, `git.private-commits`, `revsets.fix`, `revsets.sign`, and merge/fix tools.
- Use revsets for precise selection instead of ad hoc shell filtering.
- Common revsets:
  - `@` for the working-copy commit.
  - `@..` for descendants of the working copy.
  - `ancestors(@)` for reachable ancestors.
  - `mine()` for changes authored by the current user.
  - `description(*text*)` for message searches.
  - `forks()` for revisions with more than one child (0.43+).
- Use `jj --no-pager log -r '<revset>'` to preview a revset before destructive operations.

## Lower-frequency flows

- Use `jj bisect run` for regression search only with a deterministic command and explicit good/bad bounds from `jj help bisect run`.
- Use `jj tag` for release tags and `jj sign`/`jj unsign` only when repo signing policy is known. `jj sign` can re-sign revisions and may touch hardware-backed keys.
- Use `jj gerrit` only in repositories that already use Gerrit; check `jj help gerrit` and repo policy first.
- Avoid interactive graph tools such as `jj arrange` unless the user explicitly asks for an interactive session.
- Use `jj workspace rename` for the current workspace, `jj workspace update-stale` after another workspace rewrites shared history, and `jj workspace root` when scripts need that workspace's path.
- Before unfamiliar or low-frequency commands, use `jj help <command>` rather than extrapolating from Git or an older jj release.

## Guardrails

- Never run destructive commands such as `jj abandon`, `jj rebase`, `jj absorb`, `jj run`, `jj op restore`, sparse reset, bookmark rewrites, or remote pushes without first showing the current `jj st`/`jj --no-pager log` context and explaining the target.
- Treat `--ignore-immutable` as an exceptional policy bypass requiring explicit user intent. Do not add it merely to make a failed rewrite succeed.
- Do not run `git add`, `git commit`, `git checkout`, `git reset`, `git rebase`, or `git worktree` as a substitute for jj commands.
- Do not translate jj's model into Git branch/staging language when giving instructions. State the jj concept directly.
- For automation, prefer explicit revsets and bookmarks over ambiguous defaults.
- In non-interactive Codex runs, avoid commands that open an editor or selector unless the user explicitly wants an interactive session.
- If the user is migrating from Git, explain only the smallest model difference needed for the task.

## Official references

- Documentation: https://docs.jj-vcs.dev/
- Tutorial: https://docs.jj-vcs.dev/latest/tutorial/
- CLI reference: https://docs.jj-vcs.dev/latest/cli-reference/
- Configuration: https://docs.jj-vcs.dev/latest/config/
- Operation log: https://docs.jj-vcs.dev/latest/operation-log/
- GitHub repository: https://github.com/jj-vcs/jj
