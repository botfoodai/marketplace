# Botfood Marketplace

The official [Bot Food](https://botfood.ai) plugin marketplace — a single catalog that lets **Claude Code** and **Codex** discover and install our plugins.

This one repository serves both ecosystems:

| Ecosystem | Catalog file | Add command |
|---|---|---|
| Claude Code | [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json) | `/plugin marketplace add botfoodai/marketplace` |
| Codex | [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json) | `codex plugin marketplace add botfoodai/marketplace --ref main` |

## Plugins

| Plugin | Description | Source |
|---|---|---|
| **ralhf** | Personal context engineer — assembles relevant context from your RaLHF wiki, memory, files, and connected apps before every task | [`botfoodai/RaLHF`](https://github.com/botfoodai/RaLHF) |

## Install

### Claude Code

```
/plugin marketplace add botfoodai/marketplace
/plugin install ralhf
```

### Codex

```bash
codex plugin marketplace add botfoodai/marketplace --ref main
codex plugin marketplace upgrade ralhf
codex plugin add ralhf@botfood
```

Or use our one-line installer:

```bash
curl -fsSL install.ralhf.ai | bash
```

## How this works

This repository is a marketplace **catalog only** — it does not vendor a copy of any plugin. Each catalog file points the respective client at the plugin's own repository as a Git-backed source. When you add the marketplace, the client clones this repo, reads the catalog, and fetches each plugin from its own repo on demand.

The RaLHF plugin source lives in [`botfoodai/RaLHF`](https://github.com/botfoodai/RaLHF). Do not add marketplace metadata to that repo — it stays the plugin source; this repo owns catalog listings.

## Adding a plugin

1. Publish the plugin in its own public repo (e.g. `botfoodai/<plugin-name>`).
2. Add an entry to **both** catalog files:
   - `.claude-plugin/marketplace.json` (Claude Code schema)
   - `.agents/plugins/marketplace.json` (Codex schema)
3. Commit and push to `main`. Users running `/plugin marketplace update` (Claude Code) or `codex plugin marketplace upgrade` (Codex) will see the new plugin.

## License

Marketplace catalog: [Apache License, Version 2.0](./LICENSE).

Each plugin in the marketplace is independently licensed — see the plugin's own `LICENSE` file.

| Plugin | License |
|---|---|
| ralhf | Apache-2.0 |

## Trademark

"RaLHF" and "Bot Food" are trademarks of Bot Food Corporation. The Apache 2.0 license does not grant rights to use these marks. See [the trademark policy in the RaLHF repo](https://github.com/botfoodai/RaLHF/blob/main/TRADEMARK.md).

## Author

Built by [Bot Food Corporation](https://botfood.ai). Questions or issues — open an issue here or reach out at [ralhf.ai](https://ralhf.ai).
