# Advanced workflows

## Formatting and generated fixes

- Use `jj fix <fileset>` only when repo config defines deterministic fix tools.
- Before `jj fix`, inspect the target revset and files. Afterward review with `jj op show -p` and `jj diff --git`.
- For stack-wide formatting, prefer an explicit source revset such as `jj fix -s 'reachable(@, mutable())' <fileset>`.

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
  - `merge_point(<set>)` for the common descendant where multiple lines converge (0.44+).
- Reuse `builtin_log()` when customizing `revsets.log` instead of copying jj's built-in default expression.
- Use `jj --no-pager log -r '<revset>'` to preview a revset before destructive operations.

## Lower-frequency flows

- Use `jj bisect run` for regression search only with a deterministic command and explicit good/bad bounds from `jj help bisect run`.
- Use `jj tag set`, `jj tag delete`, `jj tag track`, and `jj tag untrack` for release-tag lifecycle; inspect tracked remote state before fetch or push. Use `jj sign`/`jj unsign` only when repo signing policy is known. `jj sign` can re-sign revisions and may touch hardware-backed keys.
- Use `jj gerrit` only in repositories that already use Gerrit; check `jj help gerrit` and repo policy first.
- Avoid interactive graph tools such as `jj arrange` unless the user explicitly asks for an interactive session.
- Use `jj workspace rename` for the current workspace, `jj workspace update-stale` after another workspace rewrites shared history, and `jj workspace root` when scripts need that workspace's path.
- Before unfamiliar or low-frequency commands, use `jj help <command>` rather than extrapolating from Git or an older jj release.
