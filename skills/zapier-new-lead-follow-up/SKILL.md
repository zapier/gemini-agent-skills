---
name: zapier-new-lead-follow-up
description: Act on new leads through Zapier MCP: add a lead from Gmail, Google Forms, Google Sheets, Facebook Lead Ads, or Typeform to HubSpot, Salesforce, Pipedrive, or Follow Up Boss, assign an owner, alert the team in Slack, and send a first-touch email or text after the user approves it. Use when the user says "speed to lead", "add this inbound lead to Salesforce", "when someone fills out the form, add them to HubSpot and tell #sales", "follow up with new leads", or "who hasn't been contacted today". Don't use for logging notes on an existing deal (use zapier-call-logging) or for newly booked meetings (use zapier-meeting-booked).
---

# Zapier New Lead Follow-Up

Turn an inbound lead from Gmail, a form, a spreadsheet, or pasted text into a deduplicated CRM lead/contact and a formatted team alert in Slack or Microsoft Teams.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps, retrieves action keys and `tool_name` values for a `selected_api`, and fetches parameter schemas and dynamic enums. |
| `discover_zapier_actions` | Read | Finds the exact `selected_api` for a CRM, messaging app, or lead source app not yet enabled. |
| `enable_zapier_action` | Write | Enables required CRM and messaging actions on the Zapier MCP server using `selected_api` and `app_display_name`. |
| `list_zapier_connections` | Read | Lists connected accounts for `selected_api` if the user specifies a particular CRM or Slack workspace. |
| `manage_zapier_connections` | Write | Returns an OAuth `auth_url` or sets `default_connection_id` when an app lacks a connection. |
| `execute_zapier_read_action` | Read | Checks for existing CRM contacts/leads, looks up lead owners, and resolves Slack/Teams channels before writing. |
| `execute_zapier_write_action` | Write | Creates or updates the CRM contact/lead/deal and posts the routing alert to Slack or Teams after user approval. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to see which CRM (e.g., HubSpot, Salesforce, Pipedrive, Zoho CRM) and team messaging app (e.g., Slack, Microsoft Teams) are enabled.
2. If either app is missing:
   - Call `discover_zapier_actions` with `app` set to the app name to obtain its exact `selected_api`.
   - Call `enable_zapier_action` with `selected_api` and `app_display_name`.
   - If `needs_auth` is `true`, share the `auth_url` and pause until the user confirms authentication.
3. Call `inspect_zapier_actions` with each app's `selected_api` to list search and write actions (find contact/lead, create or update contact/lead, create deal, list channels, send channel message).
4. Call `inspect_zapier_actions` with the exact `tool_name` for every action you plan to run to inspect required fields, dynamic enums (owners, lead status, lifecycle stage, channels), and `dynamic_properties_depends_on`.
   - Resolve dynamic enums by calling `inspect_zapier_actions` with `tool_name`, `enum_property`, and `enum_search` rather than guessing channel IDs or owner IDs.

### 2. Scoped Read Query

1. Parse the lead's details from the source email, form, sheet, or prompt:
   - Full name, work email, company name, website/domain, role/title, phone (if provided), inquiry summary, lead source, and urgency/budget cues.
2. Deduplicate in the CRM using `execute_zapier_read_action`:
   - Search for an existing contact or lead by exact email address first.
   - If no email match exists, search by company name or domain to see if an account already exists and who owns it.
3. Resolve the notification destination:
   - Use `execute_zapier_read_action` or dynamic enum lookup to resolve the exact Slack channel ID (e.g., `#sales-inbound`) or Microsoft Teams channel ID.
   - If the user asks to assign the lead to a rep by first name only and multiple reps match, ask the user to disambiguate before writing.

### 3. Preflight Validation Before Mutating

Present a clear preflight plan for user confirmation before calling `execute_zapier_write_action`:

- **CRM Action**: Whether you will **create** a new contact/lead or **update** an existing record (showing the existing record ID if found).
- **CRM Fields**: Name, email, company, source, owner, status/stage, and note/inquiry summary.
- **Team Notification**: Target app (Slack/Teams), exact channel name and ID, owner mention (if any), and the exact message text to post.

Never create a CRM record or post to a shared channel without explicit user confirmation.

### 4. Post-Action Verification

1. Run the CRM write via `execute_zapier_write_action` first so you have the canonical CRM record ID and URL to include in the team alert.
2. If the CRM write succeeds, post the formatted notification to Slack or Microsoft Teams via `execute_zapier_write_action`.
3. Verify both outputs:
   - Confirm the CRM record ID/link (and run a targeted read-back if the CRM response omits the URL or owner field).
   - Confirm the Slack/Teams message timestamp or confirmation ID.
4. Report the completed routing summary to the user with direct links or IDs for both the CRM record and the channel post.

## Alert Message Template

Keep the Slack or Teams routing alert scannable:

```text
New Inbound Lead: <Name> (<Company>)
• Email: <Email>
• Source: <Source, e.g. Inbound Email / Web Form>
• Owner: <Assigned Rep or Unassigned>
• Summary: <1-2 sentence summary of what they need>
• CRM Record: <CRM Link or Record ID>
```

## First-Touch Follow-Up (Optional)

If the user wants the lead contacted, draft a short first-touch email (Gmail or Outlook) or text (through the CRM or a connected phone app such as Quo, Twilio, or RingCentral) using only details from the lead record. Show the recipient and exact message and send only after the user approves. Then create a follow-up task for the owner in the CRM so the lead isn't dropped. For "every new lead" requests, explain that Zapier can run this as an automation on the form, sheet, or CRM trigger, and confirm the trigger, owner rule, and message template before setting it up.

## Error Handling & Edge Cases

- **Duplicate lead found**: Do not blindly create a second contact. Offer to update the existing record with the new inquiry note and notify the existing account owner instead.
- **Missing email address**: Most CRMs use email as the primary deduplication key. If the source lacks an email address, ask the user whether to proceed without one or supply it first.
- **CRM succeeds, Slack/Teams fails**: Report that the CRM record was already created (with its ID) and surface the messaging error or `connectAuthUrl` so the user can retry only the channel notification.
- **Channel not found or private channel access**: If the target Slack channel does not appear in lookups, tell the user the connected Slack account or Zapier app may need to be invited to that private channel.

## Tool Invocation Pattern (3-Step Inspect)

Follow Zapier MCP's 3-step inspection sequence for both the CRM and the messaging app:

1. **List enabled apps**:
   - Call `inspect_zapier_actions()` with no arguments to verify whether both the CRM and Slack/Microsoft Teams are enabled.
   - If either is missing, call `discover_zapier_actions({ app })` and then `enable_zapier_action({ selected_api, app_display_name })`.
2. **List actions per app**:
   - Call `inspect_zapier_actions({ selected_api })` for the CRM to locate contact/lead search, create/update contact/lead, and optional deal creation actions.
   - Call `inspect_zapier_actions({ selected_api })` for Slack or Microsoft Teams to locate channel search/list and channel message actions.
3. **Inspect exact parameter schemas**:
   - Call `inspect_zapier_actions({ tool_name })` for each action.
   - Resolve dynamic enums (`owner_id`, `lead_status`, `lifecycle_stage`, `channel`) using `inspect_zapier_actions({ tool_name, enum_property, enum_search })`.
   - Resolve `dynamic_properties_depends_on` fields before calling `execute_zapier_write_action`, nesting dynamic fields under `params.dynamic_properties`.

## Common CRM & Channel Nuances

- **HubSpot**:
  - Prefer a find-or-create / upsert contact flow after checking by exact email so duplicate contacts are never created.
  - Check whether `lifecyclestage` and `hs_lead_status` are dynamic enums in the inspected schema.
- **Salesforce**:
  - Determine whether the user's team routes net-new inbound inquiries as `Lead` records or as `Contact` + `Account` records.
  - If an `Account` already exists for the lead's email domain, flag the existing Account Owner during preflight so the rep does not accidentally orphan a lead outside an active account.
- **Pipedrive / Zoho CRM**:
  - Creating a Person first and then linking a Deal or Lead may take two writes; confirm both in the preflight summary.
- **Slack vs. Microsoft Teams**:
  - Always resolve the channel ID rather than passing a raw channel name string unless the schema explicitly accepts names.
  - When mentioning a rep in Slack, resolve their Slack user ID via `execute_zapier_read_action` (find user by email) rather than guessing `@handle`.

## Disambiguation & Data Hygiene Rules

- **Lead source attribution**: Preserve the exact source (e.g., "Inbound Email", "Website Contact Form", "Partner Referral") in the CRM lead source field or initial note.
- **Free email domains**: Do not match `gmail.com`, `yahoo.com`, or `outlook.com` domains against existing company accounts; match only by exact email address.
- **Sensitive fields**: Do not echo sensitive personal data (such as phone numbers, home addresses, or payment info) into broad public Slack channels unless the user explicitly asks to include them.
- **Strict ordering**: Always complete and verify the CRM write before posting the Slack/Teams alert so the alert carries the verified CRM record link and ID.
