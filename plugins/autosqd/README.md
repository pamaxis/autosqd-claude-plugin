# Auto[SQD] for Claude

Your garage, connected. Read your Auto[SQD] vehicle ownership history and project context, and keep jobs, service records, maintenance schedules, guides, parts and tools up to date from Claude.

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

## What's included

- **Auto[SQD] connector**: the hosted Auto[SQD] MCP server at `https://autosqd.com/api/mcp`. Sign-in uses OAuth with your Auto[SQD] account the first time a tool is used.
- **autosqd-garage skill**: tells Claude how to find the right vehicle or project, and requires explicit confirmation before every write.

## What the tools can do

Auto[SQD]'s tools read and change data in the signed-in user's own garage. In plain words:

- **Read:** vehicle ownership history, projects, jobs, guides, maintenance schedules, technical data, parts, tools, purchases, photos, documents and comments, plus public community projects for comparison.
- **Create and edit:** vehicle-history entries, projects, jobs, events, goals, comments, time logs, references, parts, tools, purchases, maintenance schedules, guides, technical data and odometer readings.
- **Upload:** job photos and private receipt or invoice evidence (original files the user provides).
- **Delete or remove:** archive jobs; remove parts and tools from a job; void purchases; detach evidence; unlink photos and jobs from events. Archived jobs and earlier guide versions can be restored, and detaching evidence never deletes the original file.
- **Publish and share:** create a project as PUBLIC when the user explicitly asks and confirms; editing an already-public project, or adding photos to it, changes public content and can notify that project's followers. Create share links to the user's projects (a link never changes a project's visibility).
- **Not possible:** sending email or messages, making payments or purchases, changing account access or permissions, and reading other users' private data.

Every create, edit, delete, upload or publish is summarized and needs the user's explicit confirmation before it runs.

## Safety

- Every change is summarized and needs your confirmation before it is saved.
- New projects are private by default. A public project is created only when you ask and confirm it.
- Edits to an existing public project can change its public content.
- Private documents and evidence stay scoped to your account.
- Auto[SQD] does not read your email or make purchases through this integration.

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
