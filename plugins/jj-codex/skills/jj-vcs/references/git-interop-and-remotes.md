# Git interop and remotes

## JJ/Git boundary

- In a jj repo, use `jj` as the source of truth for commits, changes, working-copy state, history rewriting, bookmarks, workspaces, sparse checkout, conflict resolution, fetch, and push.
- Use raw `git` only for read-only compatibility checks, such as inspecting `.git`, reading remote URLs, or running third-party tools that only understand Git object data.
- Safe raw Git reads include `git status --short`, `git remote -v`, `git log --oneline --decorate -n <n>`, `git show <rev>`, `git cat-file`, and tooling that only reads repository data.
- Do not use raw Git mutating commands in a jj-managed repo: `git add`, `git commit`, `git checkout`, `git switch`, `git reset`, `git rebase`, `git merge`, `git cherry-pick`, `git worktree`, `git branch -f`, `git tag`, `git fetch`, or `git push`.
- Use `jj git clone`, `jj git init`, `jj git remote`, `jj git fetch`, and `jj git push` instead of the matching Git network/setup commands.
- In colocated workspaces, `.git/` exists and regular Git tools can operate on the repo, but jj automatically imports/exports with the underlying Git repo. In 0.44, explicit `jj git import` and `jj git export` are no-ops there by default; only force them with global `--ignore-working-copy` during a deliberate sync diagnosis.
- In non-colocated workspaces, Git data is hidden under `.jj/`; use `jj git root` to find it and prefer `jj git ...` commands over raw Git.
- Before changing colocation, run `jj git colocation status`. Treat `jj git colocation enable/disable` as a repo-layout change requiring explicit user intent.
- If an external tool mutates Git refs or commits behind jj's back, let normal colocated snapshotting import the state, then inspect with `jj st`, `jj --no-pager log`, and `jj op log` before doing any other mutation. Use explicit `jj git import` only for a non-colocated or deliberately forced sync diagnosis.

## Remote review

- Use `jj git fetch` and `jj git push` for remote Git synchronization. In 0.44, fetch includes tags, fetched tags are tracked by default, and default or `--all` pushes can include tags.
- Inspect both `jj bookmark list` and `jj tag list` before remote operations. Use `jj tag track <tag>@<remote>` or `jj tag untrack <tag>@<remote>` to change remote-tag tracking deliberately.
- Use clone/fetch `--tag <pattern>` and `remotes.<name>.fetch-tags`; do not suggest the removed `jj git clone --fetch-tags=...` option. Set `remotes.<name>.fetch-tags = '~*'` only when tag fetching should be disabled.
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
- Preview and push an explicit tag with `jj git push --dry-run --remote origin --tag <name>` followed by the same command without `--dry-run`.
- jj does not derive the push remote from tracked remote bookmarks. Pass `--remote` when the target is not obvious.
- For ad-hoc review heads, prefer `jj git push --dry-run --remote origin --change <rev>` or `--named <name>=<rev>` before the real push.
- Use `--allow-private` or `--allow-empty-description` only after confirming repo policy. Use `--allow-conflicts` only with explicit intent after listing and reporting every conflict in the pushed range.
- Do not use raw `git push` from a colocated jj repo unless the user explicitly asks and you have checked the consequences.
