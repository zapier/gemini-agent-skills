---
name: zapier-call-logging
description: Log meeting notes, call recaps, and follow-up tasks to the CRM through Zapier MCP. Pulls notes from Google Meet, Google Docs, or Google Drive, or from Plaud, Fathom, and Fireflies.ai recaps, and writes them as notes, call logs, or tasks in HubSpot, Salesforce, Pipedrive, Follow Up Boss, or Zoho CRM. Use when the user says "log my calls to Salesforce", "save this meeting recap to HubSpot", "attach the meeting notes to the deal", "summarize yesterday's calls", or "set a follow-up task from the call". Don't use for acting on a newly booked meeting (use zapier-meeting-booked) or for brand-new inbound leads (use zapier-new-lead-follow-up).
---

# Zapier Call Logging

Log structured meeting notes, key takeaways, and follow-up tasks directly onto the right contact, company, or deal record in the user's CRM using Zapier MCP.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps, lists actions for a `selected_api`, and fetches exact parameter schemas and dynamic enums for a `tool_name`. |
| `discover_zapier_actions` | Read | Searches Zapier's 10,000+ app catalog by `app` name when the user's CRM is not yet enabled. |
| `enable_zapier_action` | Write | Enables a CRM app's actions on the MCP server using `selected_api` and `app_display_name`. |
| `list_zapier_connections` | Read | Lists connected accounts for `selected_api` when the user specifies a particular CRM workspace or account. |
| `manage_zapier_connections` | Write | Generates an OAuth `auth_url` to connect a CRM account or sets `default_connection_id`. |
| `execute_zapier_read_action` | Read | Searches CRM contacts, companies, accounts, or deals using verified `selected_api`, `action`, `tool_name`, and `params`. |
| `execute_zapier_write_action` | Write | Creates a note/engagement, logs a call activity, updates a deal field, or creates a follow-up task after user confirmation. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to see which CRM apps are already enabled.
2. If the user's CRM (e.g., HubSpot, Salesforce, Pipedrive, Zoho CRM, Close, Attio) is not listed:
   - Call `discover_zapier_actions` with `app` set to the CRM name to get the exact `selected_api`.
   - Call `enable_zapier_action` with `selected_api` and `app_display_name`.
   - If `needs_auth` is `true`, share the returned `auth_url` and pause until the user confirms they connected their account.
3. If the user names a specific CRM account or sandbox, call `list_zapier_connections` with `selected_api` to get the exact `connection_id`.
4. Call `inspect_zapier_actions` with `selected_api` to list available search and write actions (for example, find contact/company/deal, create engagement/note, create task, update deal).
5. For each action you plan to run, call `inspect_zapier_actions` with the exact `tool_name` returned in step 4. Never guess action keys or parameter names.
   - If any field has `is_dynamic_enum: true` (such as owner, pipeline, or deal stage), call `inspect_zapier_actions` again with `tool_name`, `enum_property`, and parent `params` to resolve valid values.
   - If `dynamic_properties_depends_on` is present, resolve those parent fields first, then re-inspect with `params` to get `dynamic_properties_schema`.

### 2. Scoped Read Query

1. Extract the meeting context from the user's message or workspace document:
   - Attendee names and emails, company name, and deal or opportunity name.
   - Meeting date, summary, decisions made, risks/blockers, and concrete next steps with owners and due dates.
2. Run targeted `execute_zapier_read_action` lookups to resolve canonical CRM IDs:
   - Search by attendee email first (highest precision), then by company domain or deal name if needed.
   - Keep search queries scoped to the specific person, company, or deal rather than listing entire tables.
3. Check for ambiguity:
   - If multiple contacts or open deals match, present the candidate names, emails, stages, and IDs and ask the user which record(s) to update.
   - If no contact or deal exists, tell the user and ask whether they want to create a new record or log the note under an existing company instead.
4. Optionally check recent notes or activities on the matched record to avoid logging duplicate notes for the same meeting.

### 3. Preflight Validation Before Mutating

Before calling `execute_zapier_write_action`, present a concise confirmation summary containing:

- **Target CRM & Account**: App name (and account label if non-default).
- **Target Record(s)**: Contact, company, and/or deal name plus resolved CRM ID.
- **Note / Activity Content**: Formatted meeting date, attendees, summary bullets, decisions, and next steps.
- **Follow-up Tasks / Field Updates** (if requested): Task title, assignee, due date, and any deal stage or next-step field changes.

Wait for explicit user confirmation before executing any write action.

### 4. Post-Action Verification

1. Execute the approved write actions via `execute_zapier_write_action`, passing dynamic fields under `params.dynamic_properties` when required by the schema.
2. Inspect each write response for the created note ID, task ID, updated deal ID, or record URL.
3. When the CRM exposes a read-by-ID or recent-activity search action, run a quick `execute_zapier_read_action` check to verify the note or task appears on the target record with the expected content.
4. Return a clear summary listing every record created or updated, its ID/link, and any follow-up items left for the user.

## Note Formatting Guidelines

Structure CRM notes so teammates scanning the timeline can read them in seconds:

```text
Meeting: <Meeting Title> (<YYYY-MM-DD>)
Attendees: <Names / Emails>

Summary:
- <Key discussion point 1>
- <Key discussion point 2>

Decisions:
- <Decision or agreement>

Next Steps:
- [<Owner>] <Action item> (Due: <YYYY-MM-DD>)
```

## Error Handling & Edge Cases

- **Stale or missing OAuth connection**: If an execute call returns `connectAuthUrl`, share the link with the user, explain which CRM needs re-authentication, and retry only after they confirm.
- **Read-only vs. required custom fields**: Some CRM instances enforce custom required fields on deal updates or tasks. Always inspect `dynamic_properties_schema` before calling `execute_zapier_write_action`. If a required field is missing from the user's notes, ask the user for it rather than inventing a placeholder.
- **Partial failure across multiple writes**: If the note succeeds but the follow-up task fails, report the exact note ID that succeeded and the specific error/hint for the failed task so the user can retry only the failed step without duplicating the note.
- **Private or sensitive details**: Exclude confidential internal commentary unless the user explicitly asks to include it in the shared CRM timeline.

## Tool Invocation Pattern (3-Step Inspect)

Always follow Zapier MCP's 3-step inspection sequence before calling any read or write action:

1. **List enabled apps**:
   - Call `inspect_zapier_actions()` with no arguments.
   - Confirm the user's CRM appears and copy its exact `selected_api` verbatim.
2. **List actions for the CRM**:
   - Call `inspect_zapier_actions({ selected_api })`.
   - Identify the exact `tool_name`, `key`, and execute tool (`execute_zapier_read_action` vs. `execute_zapier_write_action`) for:
     - Contact/company/deal search.
     - Note, call log, or engagement creation.
     - Task creation or deal update (if requested).
3. **Inspect exact parameter schema**:
   - Call `inspect_zapier_actions({ tool_name })` for each action you plan to run.
   - Copy `tool_name` verbatim; never construct it from the app name.
   - For any field marked `is_dynamic_enum: true` (such as owner ID, pipeline, or deal stage), call `inspect_zapier_actions({ tool_name, enum_property, params })`.
   - For any field listed under `dynamic_properties_depends_on`, resolve those parent fields first, then call `inspect_zapier_actions({ tool_name, params })` to fetch `dynamic_properties_schema`, and nest those fields inside `params.dynamic_properties`.

## Common CRM Nuances

- **HubSpot**:
  - Notes and calls are often separate engagement types; check whether the user wants a Note or a Call Log.
  - Associating a note with both a Contact and a Deal may require passing both resolved object IDs or a separate association parameter—verify in the inspected schema.
  - Due dates for follow-up tasks may require ISO-8601 or epoch milliseconds depending on the action.
- **Salesforce**:
  - Call notes are typically stored as `Task` records (with `Status: Completed` and `Type: Call`) or `Note` / `ContentNote` records linked via `WhoId` (Contact/Lead) and `WhatId` (Account/Opportunity).
  - Always resolve the exact 15- or 18-character Salesforce record ID via `execute_zapier_read_action` before writing.
- **Pipedrive / Zoho CRM / Attio / Close**:
  - Verify whether notes attach directly to `deal_id`/`person_id`/`org_id` and whether follow-up activities require an explicit `activity_type` dynamic enum.

## Disambiguation & Data Hygiene Rules

- **First-name-only mentions**: If the user says "log my call with Sarah", search by name/company and show every matching contact (name, email, company, open deals) before selecting a record.
- **Multiple open deals**: Never silently pick the most recently modified deal when an account has two or more active opportunities; ask the user which deal should receive the note.
- **Multiple CRM accounts**: If the user says "log this in our EMEA HubSpot" or "use sandbox Salesforce", call `list_zapier_connections({ selected_api })`, show matching connection labels, and pass the chosen `connection_id` to execute calls.
- **Idempotency**: Before creating a note, check if a note with the same meeting title and date already exists on the record so a retried prompt does not create duplicates.
