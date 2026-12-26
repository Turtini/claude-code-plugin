# Turtini for Claude

The Turtini plugin connects Claude to your own Turtini account through Turtini's hosted connector, `https://mcp.turtini.com/me`. There is no API key to copy and nothing to run on your computer: you sign in to Turtini in your browser and choose what Claude may do.

Then ask in your own words: *"how many people registered for Saturday's event?"*, *"add these photos to my page and write about my trip"*, *"create a proposal for a nine-day trip to Spain for a new client"*.

## Install

In Claude on the web or the desktop app, open Claude's directory, search Turtini and add the Turtini plugin, then sign in to Turtini when Claude asks.

In Claude Code:

1. In Claude Code, run /plugin install turtini --marketplace turtini/claude-code-plugin.
2. Run /mcp and choose turtini.
3. Sign in to Turtini and choose what Claude may do.

Run `/turtini` any time for guided setup or to check the connection.

## What it reaches

Claude acts as you, never as anyone else:

- **Your Personal context**: your calendar, contacts, documents and shared spaces, and your mail if you allow it (Claude can draft email but never sends it; you press Send).
- **Each organization you belong to**, within what your role there allows in Turtini: events, your website, travel proposals, contacts and more. You can leave any organization out when you sign in, and an organization's admins can limit or turn off assistants for it.
- **Your own photos, files and mail only when you allow them.** The first time Claude needs one, Turtini sends you a link to approve that permission.

**Risky actions ask first.** Before Claude sends, charges, deletes or publishes anything, Turtini shows what will happen and Claude asks you to confirm. Reads and drafts do not ask.

Everything Claude does is recorded. To see it, change what Claude may do, or remove Claude entirely, open **Settings > Connected AI apps** in Turtini (`https://turtini.com/settings?tab=connected-ai`). Removing it stops Claude on its next request.

## What the plugin contains

- `.claude-plugin/plugin.json`: one MCP server entry, `turtini`, of type `http`, pointing at `https://mcp.turtini.com/me`. No key, no environment variable, no command that runs on your computer.
- `.claude-plugin/marketplace.json`: lists this plugin so Claude Code can install it from this repository.
- `skills/turtini/SKILL.md`: the `/turtini` skill for setup and checking the connection.
- `assets/icon.png`: the Turtini mark.

The plugin sends nothing anywhere itself. Claude talks to Turtini's connector over HTTPS, signed in as you with OAuth.

## For scripts and CI

A program that runs with no person at a browser can use the `@turtini/mcp` package instead, with an organization API key minted in Turtini under **Settings > Integrations > Partner Dev > API Keys** and set as `TURTINI_API_KEY`. It reaches one organization and a smaller set of tools. Keep the key out of shared files and repositories.

## Uninstall

In Claude Code:

```bash
claude plugin uninstall turtini
```

Then remove the connection in **Settings > Connected AI apps** in Turtini.

## Links

- Connect your AI: https://turtini.com/connect
- Help: https://turtini.com/docs/personal-ai-claude
- Privacy: https://turtini.com/privacy
- Issues and feedback: https://github.com/turtini/claude-code-plugin/issues

---

MIT License.
