# klarbase Decisions

klarbase is a shared decision log for teams working with AI. This plugin lets Claude check what your team already decided before it starts work, point out conflicts, and record new decisions with the reasoning behind them, once you approve them.

It is for teams that already use klarbase and have their workspace connected to Claude. The plugin contains skills only. It doesn't include or add a server.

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
| `check-connection` | Explains what is missing when the klarbase tools aren't available |

## The klarbase tools the skills use

These tools come from your klarbase workspace, not from this plugin. DocsOrb, the publisher of this plugin, runs klarbase Cloud. Self-hosted workspaces are run by your own organization.

| Tools | What they do |
| - | - |
| `search_decisions`, `list_decisions`, `get_decision`, `get_decision_history` | Read decisions, their reasoning and their earlier versions |
| `list_collections`, `list_pending_reviews`, `discussions` | Read collections, changes waiting for approval, and objections, proposals and questions |
| `log_decisions`, `supersede_decision`, `update_decision` | Save new decisions, replace one, or edit one as a new version |

klarbase also offers tools to restore a version, take part in discussions and manage collections, including deleting an empty one. The skills mention discussions only for when you ask; they don't use the others.

## Data and permissions

- The plugin contains only text instructions. It has no scripts or hooks, connects to nothing by itself, installs nothing and stores no decisions.
- Claude sends search words, and the decisions, edits and discussion texts you approve, to the klarbase workspace you connected and nowhere else. klarbase stores them in your workspace, along with the name of the AI app and, if Claude gives it, the model.
- You sign in through your browser with OAuth. The plugin never asks for a password or token.
- Claude sees only what your klarbase account can see. A workspace admin can limit what you can do through AI apps.
- The skills tell Claude to get your approval before it saves anything. Approving a decision under your team's approval rules happens only in the klarbase web app.

See the [privacy policy](https://klarbase.app/legal/privacy) for how long klarbase Cloud keeps data. If you self-host, your data stays on your own server.

## Support

Write to support@klarbase.app.

## License

This plugin is under the [MIT License](LICENSE). The klarbase service and server software have their own terms.
