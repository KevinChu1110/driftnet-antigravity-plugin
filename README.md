# driftnet for Antigravity

Search, read, and save to your [driftnet](https://driftnetapp.com) collection of
saved links — the articles and posts you collected from group chats and the
web — without leaving Antigravity.

## What it does

This plugin bundles:

- **MCP server** `driftnet` — hosted remote Streamable HTTP endpoint
  `https://driftnet-pro.vercel.app/mcp`, OAuth 2.1 with dynamic client
  registration (no API key to paste; sign in in your browser).
- **Skill** `driftnet` — tells the agent when to search your collection
  instead of the public web, and how to present results with title + URL.

Tools: `search_collection`, `get_item`, `list_recent`, `save_link`
(read-mostly; `save_link` is the only write, and only on explicit request).

## Requirements — please read before installing

- **Paid subscription:** remote MCP access requires a driftnet **Lite or
  above** subscription (Lite US$1.99/month). **Subscriptions are not open
  yet** — driftnet is in development and the paid app has not launched, so
  sign-in will not grant access until launch. This listing is prepared ahead
  of launch.
- **AI access is opt-in:** nothing in your collection is readable by AI
  clients until you enable AI access in driftnet; it can be revoked at any
  time. Your private notes are never uploaded or exposed.
- Free-tier accounts are refused with an upgrade prompt.

## Example prompts

- "Find that article I saved about MCP servers"
- "What links did I save this week?"
- "Save this link to my driftnet collection"

## Privacy

Only the opt-in AI-access index/summary snippets needed for search and
reading leave your device; the collection itself stays end-to-end encrypted.
See https://driftnetapp.com for details.
