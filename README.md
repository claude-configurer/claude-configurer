# claude-configurer

> Deterministic, cross-platform configuration manager for Claude Code.

`claude-configurer` lets you declare your Claude Code setup — global prompt, settings, plugins, MCP servers, hooks, and standalone skill bundles — in a single `claude.yaml` file, and reconcile any machine's state to match. One file. One command. The user-facing CLI is `claude-config`.

## Status

**Pre-alpha — not yet implemented.** Design is complete; see [`docs/superpowers/plans/2026-05-17-claude-configurer-mvp.md`](docs/superpowers/plans/2026-05-17-claude-configurer-mvp.md) for the full implementation plan (54 tasks across 14 phases).

## Vision

```bash
npx claude-config init                # scaffold claude.yaml
claude-config apply                   # reconcile this machine
claude-config apply --dry-run         # preview changes
claude-config apply --prune           # uninstall orphans (destructive)
claude-config export-state            # snapshot live state to YAML
```

A single declarative `claude.yaml` covers:

- The global `CLAUDE.md` system prompt
- `settings.json` (hooks, permissions, enabled plugins, marketplaces)
- MCP servers (local stdio + HTTP)
- Custom hooks
- Skill bundles (standalone tools like gstack, gsd, …)

Pluggable transport layer means it works with **chezmoi**, **home-manager**, **stow**, or **plain files** — your choice. Pluggable source layer means a `skill_bundle` can come from git, npm, http, a custom script, or community-authored sources like brew.

## Architecture

TypeScript monorepo with three plugin kinds:

| Kind | Purpose | MVP built-ins |
| --- | --- | --- |
| **transport** | Where `claude.yaml` lives | `transport-plain` |
| **source** | How a skill bundle installs | `source-git`, `source-script` |
| **resource** | What the engine manages | `marketplace`, `plugin`, `mcp`, `settings`, `claude-md`, `bundle` |

Built-in plugins are auto-loaded. Optional plugins are declared explicitly in `claude.yaml`.

Full design rationale is in [Linear NER-128](https://linear.app/nerd4rent/issue/NER-128).

## License

MIT
