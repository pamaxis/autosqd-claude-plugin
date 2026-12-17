# Auto[SQD] for Claude

Your garage, connected. This repository hosts the Auto[SQD] plugin for Claude: the Auto[SQD] connector (`https://autosqd.com/api/mcp`) plus the `autosqd-garage` skill.

## Install

### Claude (web, desktop and mobile)

Auto[SQD] is listed in Claude's directory, both as a plugin and as a connector.

- **Connector:** in Claude, open **Settings → Connectors → Browse connectors**, search for **Auto[SQD]**, select **Connect**, and sign in with your Auto[SQD] account.
- **Plugin** (connector plus the `autosqd-garage` skill): open **Plugins** in Claude, search for **Auto[SQD]**, and select **Add**.

### Claude Code


```
/plugin install autosqd --marketplace pamaxis/autosqd-claude-plugin
```

On older Claude Code versions:

```
/plugin marketplace add pamaxis/autosqd-claude-plugin
/plugin install autosqd@autosqd
```

Sign in with your Auto[SQD] account (OAuth) the first time a tool is used.

## Contents

- `plugins/autosqd/` – the plugin ([details](plugins/autosqd/README.md))
- `.claude-plugin/marketplace.json` – marketplace listing so the plugin can be installed from this repository

## Links

- Website: https://autosqd.com
- Support: https://autosqd.com/support
- Privacy policy: https://autosqd.com/privacy-policy
- Terms: https://autosqd.com/terms
