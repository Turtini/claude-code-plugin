# Turtini for Claude Code

A Claude Code plugin that wires the [Turtini MCP server](https://www.npmjs.com/package/@turtini/mcp) into Claude Code, so the IDE agent can read and write your Turtini org's data while it builds against it.

Install once. Mint a key. Then ask Claude things like *"create a contact for Ada at ada@example.com"* or *"list the last five articles"* — the agent uses the MCP tools directly.

## Install

```bash
claude plugin install github.com/Turtini/claude-code-plugin
```

That registers the plugin and the bundled `turtini` MCP server entry. The server starts automatically once the `TURTINI_API_KEY` environment variable is set.

## Set up

Run `/turtini` in any Claude Code session and it will walk you through:

1. **Mint an API key** at https://turtini.com/settings?tab=integrations → Partner Dev → API Keys (pick the scopes you want the agent to have).
2. **Set the env var** in your shell rc:
   ```bash
   echo 'export TURTINI_API_KEY=turtini_xxx' >> ~/.zshrc && source ~/.zshrc
   ```
3. **Restart Claude Code** so the MCP server picks up the env var.
4. **Verify** with `claude mcp list` — `turtini` should show **connected**.

## What you get

| Tool | Purpose |
|------|---------|
| `auth_whoami` | Confirm which Turtini org the key belongs to |
| `me_get` | Org, active modules, role and key scopes in one read |
| `search` | Free-text search across every entity the key can read |
| `org_context_query` | Ask a natural-language question about your org |
| `catalog_list` | List the platform commands enabled for your org |
| `catalog_run` | Run a platform command (writes preview first, then confirm) |
| `account_list` | List CRM accounts |
| `contact_list` | List people records |
| `contact_create` | Add a new contact |
| `contact_tag` | Bulk-tag contacts by company or email domain |
| `note_create` | Add a note to an account, opportunity or contact |
| `opportunity_list` | List sales opportunities |
| `quote_list` | List quotes |
| `invoice_list` | List customer invoices |
| `bill_list` | List vendor bills |
| `bill_create` | Record a vendor bill |
| `product_list` | List the product catalog |
| `article_list` | List published / draft articles |
| `article_create` | Draft a new article |
| `article_update` | Update a draft article |
| `event_list` | List events |
| `event_create` | Create a new event |
| `event_update` | Update an event |
| `event_ticketing_configure` | Set up ticket types, add-ons and capacity |
| `event_partner_upsert` | Add or update a partner ticket link |
| `event_partner_list` | List an event's partner ticket links |
| `event_partner_terms` | Set partner revenue share and fee handling |
| `grant_list` | List grant programs |
| `restaurant_list` | List restaurants |
| `project_list` | List projects |
| `project_create` | Create a project |
| `task_list` | List tasks |
| `task_create` | Create a task |
| `building_list` | List buildings |
| `unit_list` | List units |
| `device_list` | List property IoT devices |
| `lease_list` | List leases |
| `tenant_list` | List tenants |
| `subscription_list` | List member subscriptions |
| `runbook_list` | List runbooks |
| `website_list` | List Builder sites |
| `contract_list` | List contracts |
| `signature_request_list` | List e-signature requests |
| `employee_list` | List employees |

The toolset grows with `@turtini/mcp` releases. Run `npx -y @turtini/mcp --list-tools` for a live snapshot.

## Slash command

- `/turtini` — guided setup, key minting, verification, troubleshooting.

The skill auto-routes based on what you say (`/turtini install`, `/turtini verify`, `/turtini key`, `/turtini help`).

## Security

- Your API key never leaves your machine. The MCP server runs as a local subprocess of Claude Code; the key is read from your environment, not bundled in this plugin or sent to Turtini outside the standard API calls Claude Code makes on your behalf.
- Scope your key to the minimum the agent needs (`contacts:read`, `articles:write`, etc.). The Turtini Settings page lists every available scope.
- To revoke: delete the key in Turtini Settings; the agent loses access within seconds.

## Uninstall

```bash
claude plugin uninstall turtini
```

Then optionally remove the `export TURTINI_API_KEY=...` line from your shell rc.

## Links

- Turtini: https://turtini.com
- `@turtini/mcp` package: https://www.npmjs.com/package/@turtini/mcp
- Claude Code plugins docs: https://code.claude.com/docs/en/plugins.md
- Issues / feedback: https://github.com/Turtini/claude-code-plugin/issues

---

MIT License.
