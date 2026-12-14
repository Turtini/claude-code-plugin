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
| `auth_whoami` | Confirm which Turtini user / org the key belongs to |
| `me_get` | Authoritative org, active modules, user role, and key scopes in one read |
| `search` | Unified text search across all entities the key has read scope for |
| `org_context_query` | Ask a natural-language question about the connected org |
| `catalog_list` | List the command catalog enabled for the org |
| `catalog_run` | Run one platform command (read or write, with preview + confirm flow) |
| `account_list` | List CRM accounts |
| `contact_list` | List people records |
| `contact_create` | Add a new contact |
| `contact_tag` | Bulk-tag contacts matched by company name or email domain |
| `opportunity_list` | List sales opportunities |
| `quote_list` | List quotes and invoices issued by the org |
| `product_list` | List the org's product catalog |
| `note_create` | Append a note to an account, opportunity, or contact |
| `article_list` | List published / draft articles |
| `article_create` | Draft a new article |
| `article_update` | Update an article's title, body, tags, or visibility |
| `event_list` | List org calendar events |
| `event_create` | Create a new org event |
| `event_update` | Update an event's details or publish status |
| `event_ticketing_configure` | Configure ticket types, pricing, capacity, and add-ons for an event |
| `event_partner_list` | List partner ticket links on an event |
| `event_partner_upsert` | Add or update a partner's ticket link on an event |
| `event_partner_terms` | Set the partner share percent and fee-handling on an event |
| `grant_list` | List grant programs the org offers |
| `invoice_list` | List customer-facing invoices |
| `bill_list` | List vendor bills (AP) |
| `bill_create` | Record a new vendor bill with line items |
| `project_list` | List projects with status, budget, and dates |
| `project_create` | Create a new project |
| `task_list` | List work items, optionally filtered by project |
| `task_create` | Create a task, optionally linked to a project |
| `building_list` | List buildings managed by the org |
| `unit_list` | List apartments, suites, or lots inside the org's buildings |
| `device_list` | List IoT devices wired into Property Operations |
| `lease_list` | List active and historical rental leases |
| `tenant_list` | List tenants of rental units |
| `subscription_list` | List member subscriptions tied to plans |
| `runbook_list` | List step-by-step operational guides |
| `website_list` | List sites authored in Builder |
| `contract_list` | List contracts (MSAs, NDAs, SOWs) |
| `signature_request_list` | List e-signature requests |
| `employee_list` | List the workforce roster |
| `restaurant_list` | List restaurants operated by the org |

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
