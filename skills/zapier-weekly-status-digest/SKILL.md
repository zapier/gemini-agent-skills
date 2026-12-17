---
name: zapier-weekly-status-digest
description: Compile a status digest through Zapier MCP: read recent progress, blockers, and updates from Slack channels, Notion, Google Sheets, Asana, Jira, or Linear, and post a short digest to Slack or send it with Gmail, once or on a schedule. Use when the user says "weekly status update", "summarize what the team shipped this week", "post a digest to #eng-updates", "what's blocked", or "every Friday, send me a project summary". Don't use for turning one email into tasks (use zapier-email-to-tasks) or for working a single support ticket (use zapier-ticket-lookup-reply).
---

# Zapier Weekly Status Digest

Gather recent progress, upcoming milestones, and open blockers from one or more project trackers and deliver a clean, executive-ready weekly digest to Slack, Microsoft Teams, or Gmail via Zapier MCP.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps, gets exact action keys and `tool_name` values for a `selected_api`, and fetches parameter schemas and dynamic enums. |
| `discover_zapier_actions` | Read | Searches Zapier's 10,000+ apps for project trackers or delivery channels not yet enabled. |
| `enable_zapier_action` | Write | Enables needed project tracker and messaging/email actions using `selected_api` and `app_display_name`. |
| `list_zapier_connections` | Read | Lists connected accounts for `selected_api` when the user wants a specific workspace or email account. |
| `manage_zapier_connections` | Write | Returns an OAuth `auth_url` or sets `default_connection_id` for an unconnected app. |
| `execute_zapier_read_action` | Read | Queries recently completed, in-progress, and blocked items from project trackers and resolves target Slack channels. |
| `execute_zapier_write_action` | Write | Posts the approved digest to Slack/Teams or creates/sends the Gmail draft/message after user confirmation. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to see which project tracker(s) (Asana, Jira, Linear, Trello, Notion, ClickUp) and delivery app (Slack, Gmail, Microsoft Teams) are enabled.
2. If any required app is not enabled:
   - Call `discover_zapier_actions` with `app` set to the app name to get `selected_api`.
   - Call `enable_zapier_action` with `selected_api` and `app_display_name`.
   - If `needs_auth` is `true`, share `auth_url` and pause until connected.
3. Call `inspect_zapier_actions` with each `selected_api` to find the right read actions (search/list issues or tasks) and write actions (send channel message, create email draft, or send email).
4. Call `inspect_zapier_actions` with the exact `tool_name` for each action to verify filter parameters, page size limits, and dynamic enums (project ID, team ID, board ID, Slack channel ID).
   - Resolve human-readable project or channel names to canonical IDs via dynamic enum lookup or a scoped read action. Never guess IDs.

### 2. Scoped Read Query

1. Confirm the reporting window (default: the last 7 days, explicitly stating start and end dates in the user's time zone).
2. Run scoped `execute_zapier_read_action` queries filtered by the target project, team, or label and the reporting window:
   - **Shipped / Completed**: Items moved to Done/Completed within the window.
   - **In Progress / Up Next**: High-priority active items due in the next 7–14 days.
   - **Blockers / At Risk**: Items marked Blocked, overdue, or flagged high-priority with no recent movement.
3. Respect pagination and limits: fetch only relevant pages using `paging_token` if needed, and stop once the reporting window is covered. Do not dump raw JSON or hundreds of minor subtasks into the summary.
4. Synthesize into a concise, scannable digest grouped by outcome rather than raw ticket dumps.

### 3. Preflight Validation Before Mutating

If the user only asked to generate the digest in chat, deliver it directly with no write action.

If the user asked to **post** to Slack/Teams or **send/draft** via Gmail, show the exact preflight preview first:

- **Destination**: App name, exact channel name + ID (or email To/CC recipients and subject line), and whether it is a **draft** or **live send**.
- **Exact Digest Text**: Full formatted message the recipients will see.
- **Data Coverage Note**: Reporting date range and source project(s) queried.

Wait for explicit user confirmation before calling `execute_zapier_write_action`. For email, prefer creating a draft unless the user explicitly asks to send immediately.

### 4. Post-Action Verification

1. Execute the approved delivery action with `execute_zapier_write_action`.
2. Check the response for the Slack message timestamp/channel confirmation or Gmail draft/message ID.
3. Report back to the user with confirmation of where the digest was posted or saved, the timestamp/ID, and how many items were summarized across each source.

## Recommended Digest Format

```text
Weekly Status Digest — <Project / Team Name> (<Start Date> – <End Date>)

Overall Status: <On Track / At Risk / Blocked> — <1-sentence takeaway>

Shipped This Week (<count>):
• <Key deliverable> (<Ticket ID / Link>)
• <Key deliverable> (<Ticket ID / Link>)

In Progress & Up Next:
• <Active priority> — Owner: <Name>, Target: <Date>

Blockers & Decisions Needed:
• <Blocker description> — Needs: <Person / Team>
```

## Workspace and Chat Sources

Many teams track status outside a project tool. When the user points at a Slack channel, a Notion page or database, or a Google Sheet tracker, read only the named channel, page, or sheet range for the requested period (for example Slack find message in #project-x since Monday, Notion get page and children, Google Sheets get data range) and summarize it with the same digest format. Don't read channels or documents the user didn't name.

## Error Handling & Edge Cases

- **No items returned in window**: Verify the project filter and date format against the inspected schema before concluding nothing shipped; tell the user clearly if the query returned zero results.
- **Cross-app digest**: When combining multiple trackers (e.g., Jira + Asana), keep each source clearly attributed and flag if one source failed to load rather than silently omitting it.
- **Large item counts**: If more than 25 items completed, group related tickets under thematic bullets and cite total counts plus top highlights.
- **Stale OAuth token**: If `connectAuthUrl` is returned, share the URL and resume after the user reconnects.

## Tool Invocation Pattern (3-Step Inspect)

Follow Zapier MCP's 3-step inspection sequence for every project tracker and delivery app:

1. **List enabled apps**:
   - Call `inspect_zapier_actions()` with no arguments to confirm which project tracker(s) and delivery channel (Slack, Gmail, Microsoft Teams) are enabled.
   - If an app is missing, call `discover_zapier_actions({ app })` and `enable_zapier_action({ selected_api, app_display_name })`.
2. **List actions per app**:
   - Call `inspect_zapier_actions({ selected_api })` for each tracker to locate search/list tasks or issues actions.
   - Call `inspect_zapier_actions({ selected_api })` for Slack, Teams, or Gmail to locate channel lookup, send channel message, create email draft, or send email actions.
3. **Inspect exact parameter schemas**:
   - Call `inspect_zapier_actions({ tool_name })` for every read and write action.
   - Resolve dynamic enums for `project`, `team`, `board`, `status`, and `channel` via `inspect_zapier_actions({ tool_name, enum_property, params, enum_search })`.
   - Never guess query syntax or field names—check the inspected schema for date filter formats and pagination fields (`paging_token`).

## Common Source & Delivery Nuances

- **Jira**:
  - Check whether the search action accepts JQL or structured filter fields; scope queries to a specific project key and updated/resolved date window (e.g., last 7 days).
- **Linear**:
  - Scope by team ID and state category (Completed, Started, Blocked/Priority) rather than pulling all historical issues.
- **Asana / Trello / Notion**:
  - Filter by project/board/database ID and completion or modified date so completed work from months ago is excluded.
- **Slack vs. Gmail delivery**:
  - For **Slack**, confirm the exact channel name and resolved channel ID; avoid `@channel` or `@here` mentions unless the user explicitly asks for them.
  - For **Gmail**, prefer creating a **draft** (`create_draft`) by default so the user can review recipients and formatting before sending, unless they explicitly instruct you to send immediately.

## Synthesis & Quality Rules

- **Outcome over noise**: Group minor subtasks under their parent milestone; highlight decisions needed and explicit owners for every blocker.
- **Explicit date window**: Always display the exact start and end dates covered by the digest so readers know what is included.
- **Honest status signal**: Base the overall status (`On Track`, `At Risk`, `Blocked`) strictly on observed overdue/blocked items, never on guesswork.
- **Read-only option**: If the user only asks to "draft" or "summarize" the weekly update without naming a destination channel or recipient, present the digest directly in chat and do not call `execute_zapier_write_action`.
