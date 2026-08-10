# Workspaces and files

## Workspaces

- Use jj workspaces instead of Git worktrees:
  ```bash
  jj workspace add ../repo-task -r <rev> --name task
  jj workspace list
  jj workspace forget task
  ```
- If no `-r` is supplied, the new workspace starts from the current workspace's parent(s), not necessarily the visible bookmark the user has in mind.
- If the new workspace should include the full tree even when the current workspace is sparse, pass `--sparse-patterns full`.
- In 0.44, `jj workspace list` includes workspace roots. For scripts, use `jj workspace list -T <template>` instead of parsing the human-oriented default output.
- Do not use `git worktree` in a jj-managed repository unless the user explicitly asks for Git-level behavior.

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
- Use `jj file show`, `jj file list`, `jj file search`, and `jj file annotate` for read-only inspection instead of raw Git plumbing. In 0.44, `jj file search` prints matching lines by default; pass `--name-only` when automation needs paths and `-n` when it needs line numbers.
