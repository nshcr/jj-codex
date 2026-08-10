<p align="center">
  <img src="plugins/jj-codex/assets/jj-logo.svg" alt="jj logo" width="160">
</p>

<h1 align="center">JJ Codex</h1>

<p align="center"><strong>Practical Jujutsu version control guidance for Codex and Claude Code.</strong></p>

JJ Codex packages the `jj-vcs` skill for coding agents that work with [Jujutsu (`jj`)](https://jj-vcs.github.io/jj/latest/). It treats `jj` as the source of truth in jj-managed repositories and gives operational guidance for everyday changes, stacked work, bookmarks, tracked tags, workspaces, Git interoperability, conflicts, automation, and operation-log recovery.

**中文摘要：** JJ Codex 为 Codex 与 Claude Code 提供同一套 `jj-vcs` skill，帮助 coding agent 正确使用 Jujutsu 的 working-copy commit、change、bookmark、tracked tag 与 workspace 模型。

## What it covers

- Daily change workflows without importing Git's staging model into jj.
- Stacked changes, bookmarks, tracked tags, workspaces, revsets, and safe history editing.
- Git interoperability with clear boundaries between `jj` and raw `git` commands.
- Conflict handling, sparse workspaces, configuration, and operation-log recovery.
- Guardrails for destructive or externally visible operations such as rewrites and pushes.

## Requirements

- Codex with plugin support, or Claude Code with plugin support.
- Jujutsu installed and available as `jj` when working with a repository.

The plugin provides agent guidance only; it does not install Jujutsu or change repository configuration.

## Install

### Codex

```bash
codex plugin marketplace add nshcr/jj-codex
codex plugin add jj-codex@jj-codex
```

Use `$jj-vcs`, or let it activate automatically for Jujutsu-related work. Verify with `codex plugin marketplace list` and `codex plugin list`.

### Claude Code

```bash
claude plugin marketplace add nshcr/jj-codex
claude plugin install jj-codex@jj-codex
```

Invoke `/jj-codex:jj-vcs` or ask Claude Code to use the `jj-vcs` skill. Verify with `claude plugin list`.

## Local development

```bash
git clone https://github.com/nshcr/jj-codex.git
cd jj-codex
codex plugin marketplace add .
codex plugin add jj-codex@jj-codex
```

For Claude Code, add `.` as a marketplace and install `jj-codex@jj-codex` from the repository root.

## Architecture

```text
./.agents/plugins/marketplace.json
./.claude-plugin/marketplace.json
./plugins/jj-codex/
  assets/jj-logo.svg
  .codex-plugin/plugin.json
  .claude-plugin/plugin.json
  skills/jj-vcs/
    SKILL.md
    agents/openai.yaml
```

`SKILL.md` is the behavioral source of truth. Both host manifests package that same skill. The repository has no runtime hooks, MCP servers, LSP servers, or subagents.

## Compatibility

The skill is currently verified against `jj 0.43.0`. Installed `jj help` output remains authoritative when another release differs.

## License

The plugin is released under the [MIT License](LICENSE). The upstream jj logo in `plugins/jj-codex/assets/jj-logo.svg` remains subject to its upstream terms.
