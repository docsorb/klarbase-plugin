---
name: check-connection
description: Find out why klarbase isn't working in this conversation. Use when a klarbase task comes up but no klarbase tools such as search_decisions are available, or when klarbase reports a sign-in or permission problem.
---

# Check the klarbase connection

The other skills in this plugin use the tools of the user's own klarbase workspace. This plugin doesn't add that connection. Work out what is missing and tell the user, only for the app they are using.

## No klarbase tools

Say that you couldn't look anything up, so nobody takes silence for "nothing was decided". Then:

1. Ask the user to check that klarbase is turned on for this conversation. It may be connected but switched off.
2. If their team uses klarbase but it isn't connected to Claude, point them to the **Connect** page in their klarbase workspace or to their workspace admin.
3. If they don't use klarbase, say these skills need it, and help with the question from whatever notes they can share.

Don't suggest or guess a server address, and don't add a server yourself.

## Other problems

| Problem | What to do |
| - | - |
| Asked to sign in again | The user signs in again from Claude's connector settings, or with `/mcp` in Claude Code. |
| One tool is missing or refused | An admin limits what each person can do through AI apps. Use the klarbase web app or ask an admin. |

Signing in happens in the browser. Never ask the user to paste a password or token into the conversation.

Once `list_collections` returns something, the connection works. Go back to what the user first asked.
