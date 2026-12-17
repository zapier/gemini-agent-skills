# Zapier Plugin for Gemini Agent

Connect Gemini Agent to 10,000+ apps through [Zapier MCP](https://docs.zapier.com/mcp/home) using structured, multi-step workflow skills built for Google Workspace teams.

## Prerequisites

- A Zapier account with access to [Zapier MCP](https://mcp.zapier.com).
- OAuth connections in Zapier for the external apps you want to use (for example, Gmail, Google Sheets, Slack, Notion, HubSpot, Salesforce, Zendesk, YouTube, or LinkedIn). If an app is not yet connected, Gemini Agent will return a Zapier OAuth link so you can connect it in your browser.
- No local CLI tools, IDE extensions, or desktop installs are required. All actions execute over Zapier's HTTPS Remote MCP server (`https://mcp.zapier.com/api/v1/connect`).

## Included Workflow Skills

| Skill | Purpose | Example Prompt |
| :--- | :--- | :--- |
| `zapier-quickstart` | See which apps are connected, connect a first app, and run one action end to end | "What can Zapier do here, and which apps do I already have connected?" |
| `zapier-email-to-tasks` | Turn a Gmail or Outlook thread into tasks in Google Tasks, Notion, Asana, Jira, or Linear | "Turn this client email into tasks in our Notion project tracker." |
| `zapier-weekly-status-digest` | Summarize progress and blockers from Slack, Notion, Sheets, or a project tool and post a digest | "Summarize this week's updates in #project-atlas and post a digest to #leadership." |
| `zapier-new-lead-follow-up` | Add a new lead to the CRM, assign an owner, alert Slack, and send a first-touch message | "When someone fills out our demo form, add them to HubSpot and tell #sales." |
| `zapier-meeting-booked` | Match booked meetings to CRM contacts and deals, set next steps, and alert the owner | "Sync today's external meetings from my calendar to our HubSpot deals." |
| `zapier-call-logging` | Log meeting notes, call recaps, and follow-up tasks to the CRM | "Log these meeting notes to Acme Corp in Salesforce and set a follow-up for Friday." |
| `zapier-ticket-lookup-reply` | Find a support ticket, read the history and customer context, and draft a reply for approval | "Summarize Zendesk ticket #4821 and draft a reply." |
| `zapier-social-publishing` | Publish videos and posts to YouTube, Instagram, Facebook, LinkedIn, or Buffer after a preview | "Upload the video in our Drive marketing folder to YouTube as unlisted and draft a LinkedIn post." |

## How Safety & Confirmations Work

Every workflow skill follows a four-step execution pattern:

1. **Resolve prerequisites and IDs**: Calls `inspect_zapier_actions` to discover exact `selected_api` identifiers, action keys, `tool_name` values, and required parameter schemas.
2. **Scoped reads first**: Queries only the minimum records needed via `execute_zapier_read_action` and disambiguates partial matches before acting.
3. **Preflight confirmation before writes**: Presents the target app, destination record or channel, and full payload for explicit user approval before calling `execute_zapier_write_action`.
4. **Post-action verification**: Confirms the created or updated record ID and link, and reads back key fields when supported.

## Contributing

This repository is published from an internal Zapier source, so it does not accept direct changes:

- **Found a problem or have an idea?** Open an issue with the skill name, what you expected, and what happened. A Zapier maintainer makes the change in the internal source, and it appears here with the next publish.
- **Pull requests** are not merged. A maintainer may use one as a reference for an upstream change, and will close it.

See [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## Documentation, Legal & Support

- **Documentation**: https://docs.zapier.com/mcp/home
- **Privacy Policy**: https://zapier.com/privacy
- **Terms of Service**: https://zapier.com/legal/terms-of-service
- **Support**: https://zapier.com/app/get-help (support@zapier.com)
- **License**: MIT (see [LICENSE](./LICENSE))

Note: The MIT license does not cover Zapier's name, trademarks, or logos.
