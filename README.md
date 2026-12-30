# klarbase Decisions

klarbase is a shared decision log for teams working with AI. This plugin lets Claude check what your team already decided before it starts work, point out conflicts, and record new decisions with the reasoning behind them, once you approve them.

You need a klarbase workspace, either on [klarbase Cloud](https://klarbase.app/pricing) (paid) or self-hosted.

## What you can ask

- "What did we decide about session storage, and why?"
- "Plan the billing rewrite, and stick to what we've already decided."
- "Log this decision."
- "What was decided while I was away last week?"

## What's inside

| Skill | What it does |
| - | - |
| `check-decisions` | Searches the log before work starts and flags requests that contradict an active decision |
| `log-decisions` | Drafts decisions from the conversation, asks for your approval, then saves, replaces or edits them |
| `catch-up` | Briefs you on recent decisions and on reviews waiting for you |
| `connect` | Helps you connect your workspace and fix connection problems |

The skills work with the tools of your own klarbase workspace, which you connect once as described below. The plugin doesn't include a server entry, because every workspace has its own address.

## Connect your workspace

Your address looks like `https://acme.klarbase.app/mcp`. You find it in klarbase under **Connect**.

- **Claude on the web, desktop, mobile and Cowork:** go to **Settings → Connectors → Add custom connector**, enter the address and sign in. On Team and Enterprise plans, an Owner adds the connector first.
- **Claude Code:** run this command with your own address, then run `/mcp` in a new session and sign in.

  ```bash
  claude mcp add --transport http klarbase https://acme.klarbase.app/mcp
  ```

## Data and permissions

- The plugin contains only text instructions. It has no scripts or hooks, connects to nothing by itself, installs nothing and stores no decisions.
- Claude sends search words, and the decisions, edits and discussion texts you approve, to the klarbase workspace you connected and nowhere else. klarbase stores them in your workspace, along with the name of the AI app and, if Claude gives it, the model.
- You sign in through your browser with OAuth. The plugin never asks for a password or token.
- Claude sees only what your klarbase account can see. A workspace admin can limit what you can do through AI apps.
- The skills tell Claude to get your approval before it saves anything. Approving a decision under your team's approval rules happens only in the klarbase web app.

See the [privacy policy](https://klarbase.app/legal/privacy) for how long klarbase Cloud keeps data. If you self-host, your data stays on your own server.

## Support

Write to support@klarbase.app. Setup guide: [klarbase with Claude](https://klarbase.app/integrations/claude).

## License

This plugin is under the [MIT License](LICENSE). The klarbase service and server software have their own terms.
