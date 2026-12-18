# SmallRun for Claude

SmallRun runs small server apps that an agent writes, each at its own
address, `https://<app>.smallrun.org`. Ask Claude for an app, and it deploys
the app to SmallRun from its files. SmallRun builds it, keeps its data across
restarts, and signs visitors in, so the app needs no login code.

This plugin gives Claude:

- the SmallRun MCP server, `https://api.smallrun.app/mcp`: deploy an app,
  read its status and logs, roll it back, list and restore backups, change
  its size, make it public or private, and invite people to it;
- the `smallrun` skill: how to write an app for SmallRun and deploy it.

## Install

In Claude Code:

```
/plugin install smallrun --marketplace smallrun-app/claude-plugins
```

On older versions, add the marketplace first:

```
/plugin marketplace add smallrun-app/claude-plugins
/plugin install smallrun@smallrun
```

In claude.ai and Claude Desktop, add the SmallRun connector instead:
Settings, Connectors, with the server URL `https://api.smallrun.app/mcp`.

## Connect

The first SmallRun tool call asks you to connect your SmallRun account: you
sign in at auth.smallrun.app in the browser and approve the connection. A new
account is opened at that step. The connection appears as an access token in
the SmallRun console under Account, where you revoke it.

## Links

- Documentation: https://www.smallrun.app/docs/agents/
- Support: https://www.smallrun.app/contact/
- Privacy policy: https://www.smallrun.app/privacy/
- Terms of service: https://www.smallrun.app/terms/
