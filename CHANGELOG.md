# Changelog

## 0.2.0

The plugin now uses Turtini's hosted connector, `https://mcp.turtini.com/me`, instead of running the `@turtini/mcp` package on your computer.

- **No API key.** You sign in to Turtini in your browser and choose what Claude may do. Remove the old `export TURTINI_API_KEY=...` line from your shell if you added one for this plugin.
- **Your whole account, within your role.** Claude acts as you in your Personal context and in each organization you include, wherever your role allows, not one organization through one key.
- **Risky actions ask first.** Sending, charging, deleting or publishing shows a preview and waits for you to confirm.
- **Works beyond Claude Code.** Add it from Claude's directory on the web or the desktop app too.
- **New setup:** in Claude Code, run `/plugin install turtini --marketplace turtini/claude-code-plugin`, then `/mcp`, choose `turtini` and sign in.
- **New icon:** the Turtini mark, the white turtle on the blue field.
- `@turtini/mcp` with an organization key stays available for scripts and CI.

## 0.1.0

First release: the `@turtini/mcp` server with an organization API key, and the `/turtini` setup skill.
