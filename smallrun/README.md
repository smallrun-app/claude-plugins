# SmallRun for Claude

SmallRun runs small server apps that an agent writes, each at its own web
address. Ask Claude for an app, and it deploys the app to SmallRun from its
files. SmallRun builds it, keeps its data across restarts, and signs
visitors in, so the app needs no login code.

This plugin gives Claude:

- the SmallRun MCP server: deploy an app, read its status and logs, roll it
  back, list and restore backups, change its size, make it public or
  private, and invite people to it;
- the `smallrun` skill: how to write an app for SmallRun and deploy it.

## Connect

The first SmallRun tool call asks you to connect your SmallRun account: you
sign in to SmallRun in the browser and approve the connection. A new account
is opened at that step. The connection appears as an access token in the
SmallRun console under Account, where you revoke it.

The documentation, support, privacy policy and terms of service are linked
from the plugin's listing.
