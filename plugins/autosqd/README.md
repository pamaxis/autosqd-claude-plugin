# AutoSQD for Claude

Your garage, connected. Read your AutoSQD vehicle ownership history and project context, and keep jobs, service records, maintenance schedules, guides, parts and tools up to date from Claude.

## Install

In Claude Code:

```
/plugin install autosqd --marketplace pamaxis/autosqd-claude-plugin
```

On older Claude Code versions:

```
/plugin marketplace add pamaxis/autosqd-claude-plugin
/plugin install autosqd@autosqd
```

## What's included

- **AutoSQD connector**: the hosted AutoSQD MCP server at `https://autosqd.com/api/mcp`. Sign-in uses OAuth with your AutoSQD account the first time a tool is used.
- **autosqd-garage skill**: tells Claude how to find the right vehicle or project, and requires explicit confirmation before every write.

## Safety

- Every change is summarized and needs your confirmation before it is saved.
- New projects are private by default. A public project is created only when you ask and confirm it.
- Edits to an existing public project can change its public content.
- Private documents and evidence stay scoped to your account.
- AutoSQD does not read your email or make purchases through this integration.

## Try it

- "Show my vehicle ownership history."
- "Summarize the jobs and maintenance for my project."
- "Help me record a service-history entry."

## Links

- Website: https://autosqd.com
- Support: https://autosqd.com/support
- Privacy policy: https://autosqd.com/privacy-policy
- Terms: https://autosqd.com/terms

Publisher: Pawel Szarlat
