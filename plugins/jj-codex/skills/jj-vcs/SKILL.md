---
name: jj-vcs
description: Use Jujutsu (jj) version control safely and precisely in Codex. Use when a task mentions jj, Jujutsu VCS, jj-vcs, a jj-managed colocated repository, workspaces, revsets, bookmarks, operation-log recovery, stacked changes, or jj command guidance.
---

# Jujutsu (jj) VCS

In jj-managed repositories, treat `jj` as the source of truth. Use Git only for read-only interoperability checks unless the user explicitly asks for raw Git.

## First checks

- Confirm `jj` exists with `command -v jj` or `jj --version`.
- Detect a jj repo with `jj root`; in a colocated repo, expect both `.jj/` and `.git/`.
- Inspect before editing or history operations:
  ```bash
  jj st
  jj --no-pager log
  jj bookmark list
  ```
- If a command or flag fails, run `jj help <command>` and adapt. Installed help overrides this Skill and generated CLI docs. This Skill is verified against local `jj 0.44.0`; do not assume unreleased behavior is installed.

## Core model

- The working copy is automatically represented as a commit. There is no Git-style staging index.
- Edits belong to the current change until the user creates a new change, usually with `jj new`. If the working-copy commit becomes immutable, jj may proactively create a fresh mutable `@`; re-read `jj st` after operations that change immutability.
- `@` means the working-copy commit. `@-` is its parent. `root()` is the root commit.
- Commit IDs and change IDs are distinct. Prefer change-oriented workflows unless the user asks for exact commit IDs.
- Conflicts can be committed. Do not assume a conflicted state blocks all history operations.
- Bookmarks are named refs, not the same thing as Git's current branch. Moving a bookmark is explicit.
- Workspaces are jj's equivalent of Git worktrees. Each workspace has its own `@`.
- Mutable history is normal in jj. Immutable and private commit policy comes from config and revsets, not from Git branch conventions.
- Resolve bookmarks and tags with jj names such as `main` or `main@origin`. In 0.43, Git-like symbols such as `refs/heads/main` no longer resolve, and the removed `git_head()`/`git_refs()` functions must not appear in revsets or templates.

## Git interop and remotes

Read [references/git-interop-and-remotes.md](references/git-interop-and-remotes.md) before using raw Git, diagnosing colocation/import/export, or fetching, pushing, moving bookmarks, or handling tracked tags.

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

## History rewriting, batch runs, and recovery

Read [references/history-and-recovery.md](references/history-and-recovery.md) before rewriting stacked changes, using `jj run`, or recovering through the operation log.

## Workspaces, conflicts, and sparse trees

Read [references/workspaces-and-files.md](references/workspaces-and-files.md) when the task involves jj workspaces, conflict resolution, sparse patterns, or `jj file` inspection.

## Advanced workflows

Read [references/advanced-workflows.md](references/advanced-workflows.md) when the task involves `jj fix`, configuration, custom revsets or templates, bisect, release tags or signing, Gerrit, `jj arrange`, or workspace maintenance.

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
