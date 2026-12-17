---
name: zapier-email-to-tasks
description: Turn emails into tracked tasks through Zapier MCP: read a Gmail or Outlook thread, pull out action items with owners and due dates, and create them in Google Tasks, Notion, Asana, Jira, Linear, Trello, or ClickUp after the user approves. Use when the user says "turn this email into tasks", "add these action items to Notion", "create Jira tickets from this thread", "put this on my Google Tasks list", or "every time a client emails, make a task". Don't use for logging meeting notes to a CRM (use zapier-call-logging) or for summarizing progress across projects (use zapier-weekly-status-digest).
---

# Zapier Email to Tasks

Extract concrete action items from an email thread or conversation and create well-structured, properly routed tasks or issues in the user's project tracker via Zapier MCP.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps, gets action keys and `tool_name` values for a `selected_api`, and retrieves parameter schemas and dynamic enums. |
| `discover_zapier_actions` | Read | Searches Zapier's 10,000+ apps for Asana, Jira, Linear, Trello, Monday.com, ClickUp, or Notion when not yet enabled. |
| `enable_zapier_action` | Write | Enables the project tracker's actions on the Zapier MCP server using `selected_api` and `app_display_name`. |
| `list_zapier_connections` | Read | Lists connected accounts for `selected_api` when the user specifies a particular workspace or Jira site. |
| `manage_zapier_connections` | Write | Provides an OAuth `auth_url` to connect an account or sets `default_connection_id`. |
| `execute_zapier_read_action` | Read | Reads source emails if needed, searches existing tasks to avoid duplicates, and resolves projects, teams, boards, and assignees. |
| `execute_zapier_write_action` | Write | Creates tasks/issues and optionally adds comments or labels after explicit user confirmation. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to check which task/issue tracker (and email app, if the user references an email not yet in context) is enabled.
2. If the target tracker is missing:
   - Call `discover_zapier_actions` with `app` set to the tracker name (e.g., `Jira`, `Asana`, `Linear`, `Trello`).
   - Call `enable_zapier_action` with the returned `selected_api` and `app_display_name`.
   - If `needs_auth` is `true`, share `auth_url` and wait for the user to finish connecting.
3. Call `inspect_zapier_actions` with the tracker's `selected_api` to list search and create actions.
4. Call `inspect_zapier_actions` with the exact `tool_name` for the create-task action and the search-task action.
   - Resolve required dynamic enums — such as workspace, project key, team ID, board/list ID, issue type, priority, and assignee — via `inspect_zapier_actions` with `tool_name`, `enum_property`, and parent `params`.
   - When `dynamic_properties_depends_on` is present (common in Jira for project + issue type custom fields), settle those parent values first and re-inspect with `params` to get `dynamic_properties_schema`.

### 2. Scoped Read Query

1. If the email thread is not already in the conversation, use the user's native workspace context or a scoped `execute_zapier_read_action` lookup (by subject, sender, or thread ID) to read the relevant messages.
2. Extract candidate action items from the thread:
   - Clear verb-first title, concise description with relevant context/quotes from the email, requester, suggested assignee, due date, and priority.
   - Separate true deliverables from FYI comments; do not create noisy tasks for pleasantries.
3. Run a scoped `execute_zapier_read_action` search in the target project/team for matching keywords to check whether an identical ticket already exists.
4. Resolve assignees to exact user IDs or emails. If an assignee is ambiguous or not a member of the workspace, leave it unassigned and flag it during preflight.

### 3. Preflight Validation Before Mutating

Before calling `execute_zapier_write_action`, display a compact review table for every task you propose to create:

| # | Title | Destination (Project / Team / List) | Type & Priority | Assignee | Due Date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | ... | ... | ... | ... | ... |

Also include:
- The brief description body that will be written to each task (redacting unrelated private email content).
- Any potential duplicate tickets found during Step 2.

Wait for the user to approve, edit, or trim the list before creating any tasks.

### 4. Post-Action Verification

1. Create each approved task using `execute_zapier_write_action`, nesting any dynamic custom fields under `params.dynamic_properties`.
2. Capture each created task's key/ID (e.g., `WEB-412`, Linear identifier, Asana task GID) and URL from the response.
3. If the tracker supports a targeted lookup by ID and the response did not return the full URL or assignee, run a scoped `execute_zapier_read_action` verification.
4. Return a concise summary table of created tasks with their keys/IDs, assignees, due dates, and links.

## Task Quality Guidelines

- **Atomic scope**: One deliverable per task. Split multi-owner requests into separate tasks so each has a single owner.
- **Self-contained descriptions**: Include the "why", key details from the email, and the email subject/date so the assignee does not need to hunt through someone else's inbox.
- **Privacy**: Avoid pasting external customer personal data (phone numbers, billing info) into broadly visible engineering boards unless the user confirms it belongs there.

## Error Handling & Edge Cases

- **Missing required custom fields**: Jira and Asana projects often require custom fields (e.g., Component, Sprint, Request Type). Inspect `dynamic_properties_schema` first; if a required value is unknown, ask the user before attempting the write.
- **Batch partial failure**: When creating multiple tasks, continue only through approved items or stop on an auth/permission error; always report which tasks succeeded (with IDs) and which failed (with error + hint) so retries never create duplicates.
- **Stale connection**: If `connectAuthUrl` is returned, share it and pause until re-authenticated.

## Tool Invocation Pattern (3-Step Inspect)

Always follow Zapier MCP's 3-step inspection sequence before reading or creating tasks:

1. **List enabled apps**:
   - Call `inspect_zapier_actions()` with no arguments to confirm the user's tracker (Asana, Jira, Linear, Trello, Notion, ClickUp) is enabled.
   - If missing, call `discover_zapier_actions({ app })` and `enable_zapier_action({ selected_api, app_display_name })`.
2. **List actions for the tracker**:
   - Call `inspect_zapier_actions({ selected_api })` to find the exact search/list action and create task/issue action.
3. **Inspect exact parameter schemas**:
   - Call `inspect_zapier_actions({ tool_name })` for both the search action and the create action.
   - Resolve dynamic enums for workspace, project/team/board, list/section/status, issue type, priority, labels, and assignee using `inspect_zapier_actions({ tool_name, enum_property, params, enum_search })`.
   - For trackers with dependent custom fields (`dynamic_properties_depends_on`), settle parent values (such as `project` and `issue_type`) first, then re-inspect with `params` to retrieve `dynamic_properties_schema`, and pass those fields under `params.dynamic_properties`.

## Common Tracker Nuances

- **Jira**:
  - Requires resolving exact `project` key and `issue_type` (e.g., Task, Bug, Story) before custom fields can be inspected.
  - Assignee lookup often requires an Atlassian account ID rather than an email string—resolve via dynamic enum or user search action.
- **Linear**:
  - Requires a resolved `team_id`; priority levels are typically numeric enums (Urgent, High, Medium, Low)—always read them from the schema.
- **Asana**:
  - Requires `workspace` and `project` GIDs (and optional `section` GID); due dates usually expect `YYYY-MM-DD`.
- **Trello / Notion**:
  - Trello requires both `board` and `list` IDs; Notion requires the target `database_id` and matching property schema via `dynamic_properties_schema`.

## Disambiguation & Extraction Rules

- **Thread parsing**: Read the latest messages in the thread first so you do not create tasks for questions that were already answered or cancelled later in the same thread.
- **Due dates**: Convert relative dates in emails ("by EOD Friday", "next Tuesday") into explicit calendar dates (`YYYY-MM-DD`) based on the email's sent date and the user's time zone, and show those resolved dates in the preflight table.
- **Duplicate detection**: Search the target project/team by key noun phrases from each proposed title before preflight. If an open ticket looks like a duplicate, offer to add a comment to the existing ticket instead of creating a new one.
- **Multi-workspace accounts**: If the user belongs to multiple workspaces or Jira sites, call `list_zapier_connections({ selected_api })` when ambiguous and pass the selected `connection_id`.
