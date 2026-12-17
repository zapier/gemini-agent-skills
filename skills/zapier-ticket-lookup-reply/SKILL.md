---
name: zapier-ticket-lookup-reply
description: Find tickets and conversations in Zendesk, Freshdesk, Help Scout, Intercom, or Front through Zapier MCP, read the history and customer context, say where things stand, and draft a reply or internal note for agent approval. Use when the user gives a ticket number, or says "the customer is waiting", "summarize this ticket", "draft a reply", "find tickets from this customer", or "add an internal note". Don't use for turning an email thread into tasks (use zapier-email-to-tasks).
---

# Zapier Ticket Lookup & Reply

Retrieve a customer support ticket, enrich it with CRM or account context when available, draft a clear reply or internal note, and update the ticket only after explicit user confirmation.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps, gets exact action keys and `tool_name` values for a `selected_api`, and fetches parameter schemas and dynamic enums. |
| `discover_zapier_actions` | Read | Finds `selected_api` for help desk apps (Zendesk, Freshdesk, Help Scout, Intercom) or CRMs not yet enabled. |
| `enable_zapier_action` | Write | Enables help desk (and optional CRM) actions using `selected_api` and `app_display_name`. |
| `list_zapier_connections` | Read | Lists connected accounts for `selected_api` when the user works across multiple support portals. |
| `manage_zapier_connections` | Write | Returns an OAuth `auth_url` or sets `default_connection_id` if the help desk is not connected. |
| `execute_zapier_read_action` | Read | Fetches the target ticket, recent customer tickets, and optional CRM account/plan details. |
| `execute_zapier_write_action` | Write | Posts an approved public reply or internal note and updates ticket status, priority, or tags. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to check which help desk app (Zendesk, Freshdesk, Help Scout, Intercom) and CRM (optional) are enabled.
2. If the user's help desk is not enabled:
   - Call `discover_zapier_actions` with `app` set to the help desk name to get `selected_api`.
   - Call `enable_zapier_action` with `selected_api` and `app_display_name`.
   - If `needs_auth` is `true`, share `auth_url` and pause until connected.
3. Call `inspect_zapier_actions` with the help desk's `selected_api` to list search/get ticket actions and reply/comment/update actions.
4. Call `inspect_zapier_actions` with the exact `tool_name` for each action you plan to call:
   - Verify how the help desk distinguishes **public replies** from **private/internal notes** (for example, a boolean `public` flag vs. a separate internal-note action). Never assume the default visibility.
   - Resolve dynamic enums for ticket status, group/queue, assignee, or priority via `inspect_zapier_actions`.

### 2. Scoped Read Query

1. Locate the exact ticket via `execute_zapier_read_action`:
   - If the user provided a ticket ID, fetch that exact ticket.
   - If they provided a customer email, name, or subject keyword, run a scoped search and present matching open tickets if more than one matches.
2. Read the ticket's full context: subject, requester email, status, priority, tags, assignee, and recent conversation turns.
3. If a CRM is enabled and the user wants account context (plan tier, renewal status, account owner), run a single scoped `execute_zapier_read_action` lookup by requester email or company domain.
4. Summarize the ticket situation clearly before proposing a response.

### 3. Preflight Validation Before Mutating

Customer-facing ticket replies are externally visible and irreversible once sent. Before calling `execute_zapier_write_action`, always present:

- **Target Ticket**: Help desk app, ticket ID, subject, and requester name/email.
- **Action Visibility**: Explicitly state whether this will post a **PUBLIC customer reply** or a **PRIVATE internal note**.
- **Exact Message Text**: Full draft text for the user to review or edit.
- **Metadata Changes** (if any): Status change (e.g., `Pending`, `Solved`), assignee, priority, or tags.

Wait for explicit user confirmation before executing the write action. If the user only wanted a draft, stop after presenting the draft.

### 4. Post-Action Verification

1. Call `execute_zapier_write_action` with the approved visibility flag, message text, and status fields.
2. Inspect the response for the updated ticket status and comment/reply ID.
3. Run a scoped `execute_zapier_read_action` lookup on the ticket ID when supported to confirm the reply/note is attached with the intended visibility and updated status.
4. Report the verified ticket ID, new status, visibility (public vs. internal), and direct ticket link if available.

## Reply Drafting Guidelines

- **Acknowledge and answer directly**: Open with a clear answer or next step rather than generic filler.
- **No unverified promises**: Never invent refund policies, SLA timelines, or product release dates not present in the ticket or user instructions.
- **Default to internal note on uncertainty**: If the user says "leave a note" or the visibility is ambiguous, default to a **private internal note** and ask before making it public.

## Error Handling & Edge Cases

- **Ambiguous visibility parameter**: If the inspected schema does not clearly confirm whether a comment action is public or private, warn the user before sending.
- **Closed or merged ticket**: Many help desks reject updates to closed tickets. Report the error/hint cleanly and offer to create a follow-up ticket instead.
- **Stale OAuth connection**: If `connectAuthUrl` is returned, share it and pause until reconnected.

## Tool Invocation Pattern (3-Step Inspect)

Always follow Zapier MCP's 3-step inspection sequence before reading or updating tickets:

1. **List enabled apps**:
   - Call `inspect_zapier_actions()` with no arguments to see which help desk app (Zendesk, Freshdesk, Help Scout, Intercom) and optional CRM are enabled.
   - If missing, call `discover_zapier_actions({ app })` and `enable_zapier_action({ selected_api, app_display_name })`.
2. **List actions for the help desk**:
   - Call `inspect_zapier_actions({ selected_api })` to identify:
     - Find/get ticket action.
     - Find user/organization action (if needed).
     - Add public reply vs. add private/internal note vs. update ticket action.
3. **Inspect exact parameter schemas**:
   - Call `inspect_zapier_actions({ tool_name })` for each action.
   - Carefully inspect every visibility parameter (e.g., `public`, `private`, `internal`, `comment_type`) and status enum (`open`, `pending`, `solved`, `closed`).
   - Resolve dynamic enums for assignee, group/queue, or custom ticket fields via `inspect_zapier_actions({ tool_name, enum_property, params })`.

## Common Help Desk Nuances

- **Zendesk**:
  - Ticket comments typically distinguish public replies from internal notes via a `public` boolean flag—verify the exact field name and default value from the inspected schema.
  - Updating status to `pending` is standard when waiting on a customer reply; only set `solved` when the issue is confirmed resolved.
- **Freshdesk**:
  - Reply and internal note are often separate actions (e.g., reply to ticket vs. add note to ticket, with a `private` flag). Always inspect both actions so an internal note is never accidentally emailed to the customer.
- **Help Scout / Intercom**:
  - Confirm whether the action sends an outbound email/message immediately or saves a draft, and disclose that explicitly during preflight.

## Context & Safety Rules

- **Verify the requester**: Confirm the requester's email and ticket ID match what the user asked for before drafting; if a customer has multiple open tickets, list their IDs, subjects, and updated dates and ask which one to handle.
- **Internal vs. external separation**: Never include internal Slack commentary, engineering blame, or internal pricing notes in a public customer reply.
- **Escalation boundary**: If the ticket requires filing an engineering bug in Jira or Linear, hand off task creation to `zapier-email-to-tasks` (or ask the user if they want to create the engineering issue separately) and keep customer-identifying details out of public engineering boards unless approved.
- **Strict preflight**: Never call `execute_zapier_write_action` on a support ticket without explicit user approval of both the exact text and the public/private visibility setting.
