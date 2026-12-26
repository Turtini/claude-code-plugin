---
name: turtini
description: Connect Claude to the person's own Turtini account through Turtini's hosted connector (https://mcp.turtini.com/me), sign in, check the connection, and explain what it reaches. Use when the user mentions Turtini, asks how to set up or connect Turtini, wants Claude to work with their Turtini calendar, contacts, events, website or organizations, or is debugging a Turtini connection that is not working.
allowed-tools: Bash(claude mcp list), Bash(claude mcp get turtini), Read
---

# `/turtini`: connect Claude to your Turtini account

Turtini is the operating system for people and their organizations (`https://turtini.com`). This plugin adds one MCP server, `turtini`, of type `http`, at `https://mcp.turtini.com/me`. It is Turtini's hosted connector: the person signs in to Turtini in their browser with OAuth and chooses what Claude may do. There is no API key and no environment variable. **Never ask the person for a key or a password, and never ask them to paste one into chat.**

## Routing

Read what the person asked and pick one:

1. **First-time setup** ("set up Turtini", "/turtini install", or the first time they run /turtini) -> Setup
2. **Check the connection** ("is it connected", "Turtini is not working") -> Check
3. **What it can do** ("what can you do in Turtini") -> What it reaches
4. **Remove it** -> Remove

If the intent is unclear, name the four in one sentence and ask which.

## Setup

The plugin already declares the server, so do **not** run `claude mcp add`. The steps are:

1. In Claude Code, run /plugin install turtini --marketplace turtini/claude-code-plugin.
2. Run /mcp and choose turtini.
3. Sign in to Turtini and choose what Claude may do.

If the skill is running, the plugin is installed, so step 1 is done. Tell the person to run `/mcp`, choose `turtini` and authenticate. Their browser opens Turtini: they sign in, choose what Claude may do and which organizations to include, then choose **Allow**. Wait for them to say they are done, then go to Check.

In Claude on the web or the desktop app there is no /mcp: the person adds the Turtini plugin from Claude's directory and signs in to Turtini when Claude asks.

## Check

Run `claude mcp list` (or `claude mcp get turtini`) and read the result back:

- `turtini` **connected**: done. Call the `whoami` tool to confirm whose account it is and what it may do, and say it in plain words.
- `turtini` **needs authentication**: the person has not signed in yet, or the sign-in expired. Send them to `/mcp`, choose `turtini`, and authenticate again.
- `turtini` **failed**: Turtini could not be reached. Ask them to try again in a minute; if it keeps failing, send them to `https://turtini.com/docs/personal-ai-claude`.
- `turtini` not listed: the plugin is not installed or is turned off. Send them to Setup step 1.

If a tool answers that a permission is needed (for example their files, photos or mail), it includes a Turtini link. Give the person the link; they approve it in Turtini and then ask again. Never try to work around a refusal.

## What it reaches

Claude acts as the person, never as anyone else:

- **Their Personal context**: calendar, contacts, documents and shared spaces, and mail only if they allowed it. Mail is read and draft only: Claude can draft an email but never sends it; the person presses Send.
- **Each organization they belong to**, within what their role there allows in Turtini: events, their website, travel proposals, contacts and more. They can leave any organization out, and an organization's admins can limit or turn off assistants for it.
- **Their own photos, files and mail only when they allow them**, through the approval link above.

**Risky actions ask first.** Sending, charging, deleting or publishing returns a preview and a confirmation step. Show the person exactly what will happen and run it only after they say yes. Never confirm on their behalf.

When a tool returns links, end with them so the person can open what was made. When a request matches more than one record, ask which one; never guess.

Prompts to suggest:

- "How many people registered for Saturday's event?"
- "Add these photos to my page and write about my trip."
- "Create a proposal for a nine-day trip to Spain for a new client."

## Remove

- To stop Claude reaching Turtini, the person opens **Settings > Connected AI apps** in Turtini (`https://turtini.com/settings?tab=connected-ai`) and chooses **Remove**. It stops on the next request. That page also lists everything Claude did and lets them change what it may do.
- To remove the plugin from Claude Code: `claude plugin uninstall turtini`.

## For scripts and CI

A program with no person at a browser can use the separate `@turtini/mcp` package with an organization API key (`TURTINI_API_KEY`, minted in Turtini under Settings > Integrations > Partner Dev > API Keys). It reaches one organization and fewer tools. This plugin does not use it.
