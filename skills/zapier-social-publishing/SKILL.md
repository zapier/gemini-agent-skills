---
name: zapier-social-publishing
description: Publish and manage social and video content through Zapier MCP. Upload videos to YouTube and update titles, descriptions, playlists and thumbnails; post to Instagram for Business, Facebook Pages and LinkedIn; queue posts in Buffer; and pull media from Google Drive. Every post is shown as a preview the user approves before anything goes live. Use when the user says "upload this video to YouTube", "post this to Instagram and LinkedIn", "share this update on our Facebook page", "queue this in Buffer", "how did my last videos do", or "every time I add a video to this Drive folder, post it". Don't use for emailing or texting leads (use zapier-new-lead-follow-up) or for internal status updates to Slack or email (use zapier-weekly-status-digest).
---

# Zapier Social Publishing

Publish posts and videos to the user's social and video channels, and read back how recent posts are doing, using Zapier MCP. Nothing is published without an explicit approval of the exact post.

## Available MCP Tools

| Tool Name | Mode | Purpose & Required Inputs |
| :--- | :--- | :--- |
| `inspect_zapier_actions` | Read | Lists enabled apps, lists actions for a `selected_api`, and fetches exact parameter schemas and dynamic enums for a `tool_name`. |
| `discover_zapier_actions` | Read | Searches Zapier's 10,000+ app catalog by `app` name when a channel (YouTube, Instagram for Business, Facebook Pages, LinkedIn, Buffer) or Google Drive is not yet enabled. |
| `enable_zapier_action` | Write | Enables a channel's actions on the MCP server using `selected_api` and `app_display_name`. |
| `list_zapier_connections` | Read | Lists connected accounts for `selected_api`. Critical when the user manages more than one channel, page or brand. |
| `manage_zapier_connections` | Write | Generates an OAuth `auth_url` to connect a channel or sets `default_connection_id`. |
| `execute_zapier_read_action` | Read | Finds a channel, page, video or file (for example YouTube find channel or video, Google Drive find a file) and reads reports or recent posts. |
| `execute_zapier_write_action` | Write | Uploads a video, publishes a photo or post, updates a video's details or thumbnail, adds a video to a playlist, or adds a post to a Buffer queue, only after the user approves the preview. |

## Standard Execution Workflow

### 1. Prerequisite & ID Resolution

1. Call `inspect_zapier_actions` with no arguments to see which channels and storage apps are already enabled.
2. If a channel or Google Drive is missing:
   - Call `discover_zapier_actions` with `app` set to the app name to get the exact `selected_api`.
   - Call `enable_zapier_action` with `selected_api` and `app_display_name`.
   - If `needs_auth` is `true`, share the returned `auth_url` and pause until the user confirms they connected the account.
3. Call `list_zapier_connections` for each channel. If there is more than one account, page or brand, ask which one to post to and use its `connection_id`.
4. Call `inspect_zapier_actions` with each `selected_api`, then with each exact `tool_name` you plan to run. Never guess action keys or parameter names.
   - Resolve fields with `is_dynamic_enum: true` (channel, page, playlist, Buffer profile, privacy status) with `enum_property` and parent `params`.
   - If `dynamic_properties_depends_on` is present, resolve those parent fields first, then re-inspect to get `dynamic_properties_schema`.

### 2. Scoped Read Query

1. Collect the post: the text or caption per channel, links, hashtags, the media file and, for YouTube, title, description, tags, playlist, privacy status and thumbnail.
2. If the media lives in Google Drive, find the exact file with `execute_zapier_read_action` (search by file name within the named folder). If several files match, show names, folders and modified dates and ask which one.
3. Confirm the destination: find the YouTube channel, Facebook Page or Instagram account the user means and show its name so they can confirm it's the right one.
4. For "how did my posts do" requests, read only the reports or recent posts for the named channel and period, and summarize them. Don't write anything.

### 3. Preflight Validation Before Publishing

Before calling `execute_zapier_write_action`, show a preview per channel:

- **Channel & Account**: App, account or page name.
- **Content**: The exact caption or post text, links and hashtags, adapted to each channel's limits.
- **Media**: File name and source (for example the Google Drive file), plus thumbnail for YouTube.
- **Visibility & Timing**: Public, unlisted, private or scheduled, and the time with its time zone. Default YouTube uploads to private or unlisted unless the user says public.

Wait for explicit approval of each channel's post. Approval for one channel is not approval for another.

### 4. Post-Action Verification

1. Run the approved writes one channel at a time via `execute_zapier_write_action`, nesting dynamic fields under `params.dynamic_properties` when the schema requires it.
2. Capture each post or video ID and URL from the response.
3. When a read-by-ID or find action exists (for example YouTube find video), read the item back to confirm title, visibility and playlist.
4. Return a list of every post with its channel, link and status, and anything that failed with the exact error.

## Recurring Publishing

If the user wants this to happen every time (for example "every time I add a video to this Drive folder, post it to YouTube"), explain that Zapier can run it as an automation on a trigger such as Google Drive new file in folder or YouTube new video in channel. Confirm the trigger, the channels, the caption template and whether posts should go live or wait as drafts, then follow the same preview and approval steps for the setup.

## Error Handling & Edge Cases

- **Stale or missing OAuth connection**: If an execute call returns `connectAuthUrl`, share the link, name the channel that needs reconnecting, and retry only after the user confirms.
- **Media limits**: Large video uploads can time out or exceed channel limits. Report the limit from the error and suggest a smaller file or a Buffer or scheduled post instead of retrying the same upload.
- **Instagram for Business**: Publishing needs a Business or Creator account linked to a Facebook Page, and the media must be reachable by URL. If the account type is wrong, say so rather than retrying.
- **Partial success across channels**: If one channel posts and another fails, report the successful links and retry only the failed channel, so nothing is posted twice.
- **No duplicates**: Before re-posting after an error, check the channel's recent posts for the same content.
- **Brand and rights**: Don't add claims, hashtags, mentions or music the user didn't provide or approve.

## Tool Invocation Pattern (3-Step Inspect)

1. `inspect_zapier_actions()`: confirm each channel appears and copy its `selected_api` verbatim.
2. `inspect_zapier_actions({ selected_api })`: find the exact `tool_name` for find, upload, publish, update and report actions, and whether each runs through `execute_zapier_read_action` or `execute_zapier_write_action`.
3. `inspect_zapier_actions({ tool_name })`: fetch the parameter schema, resolve dynamic enums, and nest dependent fields under `params.dynamic_properties`.
