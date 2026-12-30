---
name: log-decisions
description: Record decisions in the team's klarbase decision log, with the user's approval. Use when the user says "log this", "record that decision" or "write an ADR", when a conversation settles a real choice between options, when an earlier decision is changed or replaced, or at the end of a working session to capture what was decided.
---

# Log decisions

Capture the choice and the reasoning, so someone picking up this work later doesn't have to ask.

If no klarbase tools are available, use the `check-connection` skill from this plugin.

## What is worth logging

Log a choice between options, made for a reason, that someone continuing this work would otherwise ask about. Leave out tasks, status updates, plain facts and ideas nobody agreed to. If the session holds no such choice, say so instead of inventing one.

## Steps

1. **Look for an existing decision** on each topic with `search_decisions`, using a few short searches of one to three words, then pick the right tool:

   | Situation | Tool |
   | - | - |
   | Nothing on this yet | `log_decisions` |
   | The actual choice changed | `supersede_decision` |
   | Same choice, clearer wording or reasoning | `update_decision`, with the `base_version` you read using `get_decision` |

2. **Show the user a draft**: a title and one line for each decision, plus the context, reasons, alternatives and links you would save with it, kept brief. Don't invent IDs; klarbase assigns them. For a replacement, show what replaces what. For an edit, show what changes.
3. **Wait for a clear yes to the draft.** "Log this" is a request for the draft, not approval of it. The user can confirm, edit or drop items. A general "sounds good" about the work itself is not approval to log. Never save anything without approval.
4. **Save** the approved items, several new ones in a single `log_decisions` call. Pick the collection from `list_collections`; leave it out to use General.
5. **Report the IDs** you got back. If a result says a change is pending approval, say who approves it.

## Writing a good entry

- **Title**: the choice itself, at most 80 characters. "Sessions live in Postgres, not Redis", not "Session storage".
- **Summary**: one or two sentences on what was decided.
- **Context**: the situation that forced the choice.
- **Rationale**: why this option won. Use the reasons the user gave. If they gave none, ask; don't make one up.
- **Alternatives**: each option that was really considered, and why it lost.
- **Consequences**: what this implies or rules out, if known.
- **Links**: `depends_on` and `relates_to` with IDs found by searching.

Write in the workspace's language, which klarbase states when it connects. Leave out passwords, keys and personal details that the decision doesn't need.

## Limits

- Approving, rejecting and overriding happen only in the klarbase web app. You can't do them.
- An admin decides what each person may do through AI apps. If a tool is missing or refused, tell the user to use the web app or ask an admin.
- Raise, answer or close a discussion only when the user asks, after showing them the text.
