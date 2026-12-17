---
name: zapier-quickstart
description: Get started with Zapier in Gemini Agent: see which apps are already connected, connect a first app such as Gmail, Google Sheets, Slack, or a CRM, and run one useful action end to end. Use when the user says "get started", "what can Zapier do here", "which apps do I have connected", "connect my CRM", or "how do I use this plugin", or when Zapier or the app they need isn't connected yet. Don't use when the user already asked for a specific workflow; use the matching zapier-* skill instead.
---

# Zapier Quickstart

Give the user a fast, accurate picture of what Zapier MCP can do in Gemini Agent, which apps are already connected on their account, and how to connect a new app in under a minute.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps with `app`, `selected_api`, and action counts, and inspects actions for any enabled app. |
| `discover_zapier_actions` | Read | Searches Zapier's catalog of 10,000+ apps by `app` name (or omits `app` to list popular apps). |
| `auto_provision_mcp` | Write | Enables actions across the user's existing Zapier app connections in one step and returns recent Zap titles (`top_zaps`). |
| `enable_zapier_action` | Write | Enables one specific app's actions using `selected_api` and `app_display_name` and returns `auth_url` if auth is needed. |
| `list_zapier_connections` | Read | Lists the user's connected accounts for a given `selected_api`. |
| `manage_zapier_connections` | Write | Returns an OAuth `auth_url` to connect a new account or sets `default_connection_id`. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to see which apps are currently enabled on the user's Zapier MCP server.
2. If the user asks about a specific app not listed in `inspect_zapier_actions`, call `discover_zapier_actions` with `app` set to that app's name to confirm Zapier supports it and retrieve its exact `selected_api`.
3. Never guess `selected_api` identifiers (for example, Gmail is `GoogleMailV2CLIAPI`, not `GmailCLIAPI`). Always read them verbatim from `inspect_zapier_actions` or `discover_zapier_actions`.

### 2. Scoped Read Query

1. If apps are already enabled, summarize them concisely by human-readable app name (not raw `selected_api` IDs) and highlight the ready-to-run workflows that match their connected stack:
   - **CRM connected** (HubSpot, Salesforce, Pipedrive, Zoho): `zapier-call-logging`, `zapier-meeting-booked`, `zapier-new-lead-follow-up`.
   - **Project tracker connected** (Asana, Jira, Linear, Trello, Notion, Google Tasks): `zapier-email-to-tasks`, `zapier-weekly-status-digest`.
   - **Help desk connected** (Zendesk, Freshdesk, Help Scout, Intercom): `zapier-ticket-lookup-reply`.
   - **Social or video channels connected** (YouTube, Instagram for Business, Facebook Pages, LinkedIn, Buffer): `zapier-social-publishing`.
   - **Only Google Workspace connected** (Gmail, Google Drive, Google Sheets, Google Calendar): start with `zapier-email-to-tasks` or `zapier-weekly-status-digest`, and offer to connect a CRM, project tool, or social channel next.
2. If no apps are enabled yet, explain that Zapier connects Gemini Agent to 10,000+ apps over OAuth and offer two quick options:
   - **Option A**: Run `auto_provision_mcp` to pull in apps they have already connected in Zapier.
   - **Option B**: Connect one specific app they name right now (using `discover_zapier_actions` + `enable_zapier_action`).

### 3. Preflight Validation Before Mutating

Before calling `auto_provision_mcp`, `enable_zapier_action`, or `manage_zapier_connections` with `default_connection_id`:

- Confirm with the user whether they want to auto-provision all existing Zapier connections or enable a single named app.
- If multiple accounts exist for an app (checked via `list_zapier_connections`), ask which account should be set as the default before calling `manage_zapier_connections`.

### 4. Post-Action Verification

1. After enabling an app or running `auto_provision_mcp`, check whether `needs_auth` is `true`.
   - If `needs_auth` is `true`, share the returned `auth_url` and invite the user to click it, finish OAuth in their browser, and reply once connected.
   - Once they confirm, call `list_zapier_connections` to verify the new connection exists, and set it as default with `manage_zapier_connections` if none is set.
2. Call `inspect_zapier_actions` to confirm the newly enabled app appears cleanly, then suggest one concrete read-only test prompt the user can try immediately.

## Error Handling & Edge Cases

- **Admin-blocked actions**: If `auto_provision_mcp` or `enable_zapier_action` reports that an admin blocked certain apps or actions, inform the user clearly rather than retrying in a loop.
- **No existing Zapier connections**: If `auto_provision_mcp` finds nothing to provision, smoothly fall back to asking which single app they want to connect first and use `discover_zapier_actions` + `enable_zapier_action`.
- **Cloud-only execution**: Never instruct the user to run local terminal commands or install CLI packages — everything runs through Zapier's remote HTTPS MCP server and browser OAuth.
