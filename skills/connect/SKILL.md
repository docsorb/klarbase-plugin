---
name: connect
description: Connect Claude to a klarbase workspace, or fix the connection. Use when the user wants to set up klarbase, when a klarbase task comes up but no klarbase tools such as search_decisions are available, or when klarbase reports a sign-in or permission problem.
---

# Connect klarbase

Every klarbase workspace has its own address, so the user has to supply theirs once.

## Find the address

It is the workspace address followed by `/mcp`, for example `https://acme.klarbase.app/mcp`. In klarbase it is shown under **Connect**. Self-hosted workspaces use their own domain. If the user has no workspace yet, they can create one at https://klarbase.app.

Don't guess the address from a company name. Ask for it.

## Connect

**Claude on the web, desktop and mobile, including Cowork**

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Enter the address, then connect and sign in to klarbase in the browser tab that opens.

On Team and Enterprise plans an Owner adds the connector for the organization first. Members then connect with their own klarbase account.

**Claude Code**

A klarbase connector added on claude.ai may already be available here; `/mcp` shows it. Otherwise:

1. Give the user this command with their own address, to run in a terminal:

   ```bash
   claude mcp add --transport http klarbase https://acme.klarbase.app/mcp
   ```

2. In a new session, run `/mcp`, choose klarbase and sign in.

## Check that it works

Call `list_collections`. If it returns collections, the connection works.

| Problem | What to do |
| - | - |
| No klarbase tools | The connector isn't added, or is turned off for this conversation. |
| Asked to sign in again | Reconnect it under Connectors, or with `/mcp` in Claude Code. |
| One tool is missing or refused | An admin limits what each person can do through AI apps. Use the klarbase web app or ask an admin. |

Signing in happens in the browser. Never ask the user to paste a password or token into the conversation.
