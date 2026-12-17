---
name: zapier-meeting-booked
description: Act on booked meetings through Zapier MCP: match Google Calendar, Calendly, or Chili Piper bookings to CRM contacts and deals in HubSpot, Salesforce, or Pipedrive, create or update the deal, set the next-step date, alert Slack, and prep the owner with account context. Use when the user says "meeting booked", "new Calendly event", "create a deal when they book", "sync today's external meetings to HubSpot", or "Slack alert for new demos". Don't use for logging notes after the meeting (use zapier-call-logging) or for inbound leads without a booking (use zapier-new-lead-follow-up).
---

# Zapier Meeting Booked

Bridge Google Calendar and the user's CRM by matching external calendar events to existing contacts, companies, and deals, then logging meeting activities or updating next-step dates after confirmation.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps, gets exact action keys and `tool_name` values for a `selected_api`, and fetches parameter schemas and dynamic enums. |
| `discover_zapier_actions` | Read | Searches Zapier's 10,000+ apps for Google Calendar or the user's CRM if not yet enabled. |
| `enable_zapier_action` | Write | Enables Google Calendar and CRM actions on the MCP server using `selected_api` and `app_display_name`. |
| `list_zapier_connections` | Read | Lists connected accounts for `selected_api` when the user specifies a work calendar or specific CRM workspace. |
| `manage_zapier_connections` | Write | Generates an OAuth `auth_url` or sets `default_connection_id` for an unconnected app. |
| `execute_zapier_read_action` | Read | Reads calendar events in a bounded time window and searches matching CRM contacts, deals, and existing logged meetings. |
| `execute_zapier_write_action` | Write | Logs meeting activities or updates deal next-step fields in the CRM after user approval. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to see whether Google Calendar (if not already available via native workspace context) and the user's CRM (HubSpot, Salesforce, Pipedrive, Zoho CRM) are enabled.
2. If either app is missing:
   - Call `discover_zapier_actions` with `app` set to the app name to retrieve `selected_api`.
   - Call `enable_zapier_action` with `selected_api` and `app_display_name`.
   - If `needs_auth` is `true`, share `auth_url` and pause until connected.
3. Call `inspect_zapier_actions` with each `selected_api` to list event search actions, CRM search actions, and meeting/activity creation or deal update actions.
4. Call `inspect_zapier_actions` with each exact `tool_name` to inspect required parameters, date/timestamp formats (ISO-8601 vs. epoch milliseconds), and dynamic enums (activity type, owner, deal stage).

### 2. Scoped Read Query

1. Define a bounded calendar window (for example, today, this week, or a specific date range in the user's time zone).
2. Fetch calendar events for that window using native Google Calendar context or `execute_zapier_read_action` with explicit start/end timestamps.
3. Filter out internal-only meetings (where all attendees share the user's own company domain), solo focus blocks, and declined events unless the user explicitly asks to include them.
4. For each external meeting, run scoped `execute_zapier_read_action` lookups in the CRM:
   - Match external attendee emails to CRM contacts first, then check associated companies and open deals.
   - Check recent CRM activities/meetings on matched records to skip events that were already logged.
5. Group findings cleanly into:
   - **Matched & Ready to Sync** (with exact contact/deal IDs).
   - **Unmatched External Attendees** (not found in CRM — ask whether to skip or create contacts).
   - **Already Synced / Skipped** (duplicates or internal-only meetings).

### 3. Preflight Validation Before Mutating

Present a compact sync plan table before calling `execute_zapier_write_action`:

| Event & Time | External Attendees | Matched CRM Record (ID) | Proposed CRM Action |
| :--- | :--- | :--- | :--- |
| ... | ... | ... | Log meeting activity / Update next-step date |

Explicitly note:
- Which meetings will be skipped (internal or already synced).
- Any unmatched attendees that will not be touched unless the user opts in.

Wait for the user's approval before writing anything to the CRM.

### 4. Post-Action Verification

1. Execute each approved CRM write via `execute_zapier_write_action`, ensuring timestamps match the exact format from the inspected schema.
2. Record the created activity ID or updated deal ID from each response.
3. Run a targeted `execute_zapier_read_action` spot-check when supported to verify the logged meeting appears on the expected contact or deal.
4. Summarize synced meetings, skipped items, and any errors with record IDs/links.

## Error Handling & Edge Cases

- **Time zone & timestamp formats**: CRMs vary between ISO-8601 strings and Unix timestamps in milliseconds. Always follow the format specified by `inspect_zapier_actions`.
- **Multiple open deals per company**: If an attendee's company has multiple open deals, ask the user which deal should receive the logged meeting rather than guessing.
- **Partial batch failure**: If 3 of 4 meetings sync and 1 fails, report the 3 succeeded IDs clearly and surface the error/hint for the 1 failure so retries never duplicate the first 3.
- **Stale OAuth connection**: Share `connectAuthUrl` if returned and resume after re-authentication.

## Tool Invocation Pattern (3-Step Inspect)

Follow Zapier MCP's 3-step inspection sequence for both Google Calendar (when accessed via Zapier) and the CRM:

1. **List enabled apps**:
   - Call `inspect_zapier_actions()` with no arguments to check whether Google Calendar and the user's CRM are enabled.
   - If either is missing, call `discover_zapier_actions({ app })` and `enable_zapier_action({ selected_api, app_display_name })`.
2. **List actions per app**:
   - Call `inspect_zapier_actions({ selected_api })` for Google Calendar to locate the event search/list action (if not reading from native workspace context).
   - Call `inspect_zapier_actions({ selected_api })` for the CRM to locate contact/company/deal search actions, meeting/activity creation actions, and deal update actions.
3. **Inspect exact parameter schemas**:
   - Call `inspect_zapier_actions({ tool_name })` for each action.
   - Verify required timestamp formats (ISO-8601 with offset vs. Unix epoch milliseconds), duration units (minutes vs. milliseconds), and dynamic enums for meeting outcome, activity type, or owner ID.
   - Resolve any `dynamic_properties_depends_on` fields before calling `execute_zapier_write_action`.

## Common CRM & Calendar Nuances

- **Google Calendar**:
  - Always bound queries to an explicit `start_time` and `end_time` window (e.g., today or the last 7 days) so you do not pull months of recurring events.
  - Exclude all-day OOO blocks, cancelled events, declined invites, and purely internal meetings unless requested.
- **HubSpot**:
  - Meeting engagements often require `start_time`, `end_time`, `title`, and explicit association IDs for Contact, Company, and Deal.
- **Salesforce**:
  - Calendar meetings generally map to `Event` records (with `StartDateTime`, `EndDateTime`, `WhoId`, `WhatId`). Confirm exact field names via `inspect_zapier_actions`.
- **Pipedrive / Zoho CRM**:
  - Check whether completed meetings require a `done` boolean flag and an explicit `activity_type` enum value.

## Matching & Deduplication Rules

- **Domain filtering**: Identify the user's own email domain from their calendar organizer/account and treat attendees on that domain as internal.
- **Attendee matching priority**:
  1. Exact external attendee email match against CRM contacts.
  2. Company domain match (excluding free webmail domains like `gmail.com`) to surface likely accounts/deals.
- **Duplicate prevention**: Before proposing a sync write, check existing CRM meetings/events on the matched contact or deal for the same date and start time. Mark already-logged events as "Already Synced" and skip them.
- **Next-step dates**: Only update a deal's close date or next-step date when the user explicitly asks to update deal fields, and show old vs. new values in the preflight table.
