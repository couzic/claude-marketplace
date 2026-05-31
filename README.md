# couzic — Claude Code plugin marketplace

A personal [Claude Code](https://code.claude.com) plugin marketplace listing the
plugins maintained by [@couzic](https://github.com/couzic).

## Install

```bash
/plugin marketplace add couzic/claude-marketplace
/plugin install verdux@couzic
```

`couzic/claude-marketplace` is this repo; `@couzic` is the marketplace name (the
`name` field in `.claude-plugin/marketplace.json`).

## Plugins

| Plugin | Source | Description |
|---|---|---|
| `verdux` | [`couzic/verdux`](https://github.com/couzic/verdux) → `claude-code-plugin/` | React-focused skills for the verdux state-management library |

## Updating

After new plugins are added or existing ones change, users refresh with:

```bash
/plugin marketplace update couzic
```
