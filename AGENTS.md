# AGENTS.md

Guidance for AI coding agents (Gemini CLI, Claude Code, Cursor, Codex, and others) working in this repository.

## The GitHub copy is generated

The public copy at `github.com/zapier/gemini-agent-skills` is published from an internal Zapier repository, with commit history and authorship kept. In the internal source, skip this section and follow "Changing a skill" below. In the public copy, each publish replaces the files, so:

- Do not edit files here to change a skill, and do not open pull requests. They are not merged. A maintainer may use one as a reference for an upstream change and will close it.
- To report a problem with a skill or suggest a change, open an issue that names the skill, what you expected, and what happened. Zapier maintainers make the change in the internal source.
- Using the plugin is unaffected. See [README.md](README.md).

## What this repository is

A plugin for Gemini Agent that connects it to the user's apps through [Zapier MCP](https://docs.zapier.com/mcp/home). It holds a plugin manifest, the remote MCP server config, and workflow skills that call Zapier MCP tools. There is no build step, no package to install, and no executable code.

## Layout

```
.gemini-plugin/plugin.json   # Plugin manifest read by Gemini Agent
.claude-plugin/plugin.json   # Same manifest in the Claude plugin format; keep it identical
.mcp.json                    # Remote MCP server: https://mcp.zapier.com/api/v1/connect
skills/
  zapier-<workflow>/
    SKILL.md                 # One workflow skill per folder
CHANGELOG.md
LICENSE                      # MIT
```

## Skill format

Each `skills/zapier-<workflow>/SKILL.md` starts with YAML frontmatter:

```markdown
---
name: zapier-<workflow>
description: What the skill does, the phrases a user says when they want it, and when to use a different zapier-* skill instead.
---
```

- The `name` matches the folder name and starts with `zapier-`.
- The body lists the Zapier MCP tools the skill calls, then the steps: resolve IDs with `inspect_zapier_actions`, read with `execute_zapier_read_action`, show a preview and get the user's approval, then write with `execute_zapier_write_action` and verify the result.
- Keep each `SKILL.md` under 500 lines.

## Changing a skill

- Add, rename, or remove a skill in both `plugin.json` files and in the skills table in `README.md`.
- Record the change in `CHANGELOG.md` under a new version, and bump `version` in both `plugin.json` files to match.
- Use only public URLs, placeholder names such as Acme Corp, and `support@zapier.com`. No customer names, real records, internal links, or credentials.

## License

MIT. See [LICENSE](LICENSE). The license does not cover Zapier's name, trademarks, or logos.
