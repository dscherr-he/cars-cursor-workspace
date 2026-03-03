# BugBot Rules: cars-cursor-workspace

This repo contains shared Cursor workspace configuration (rules, skills, agents, AGENTS.md).
Engineers are expected to keep Cursor updated. PRs here should be reviewed against the **latest
Cursor documentation** at https://cursor.com/docs to catch outdated patterns before they ship.

## Check against current Cursor docs

When reviewing any change to `.cursor/` config files, fetch the relevant Cursor documentation
page and flag anything that does not match the current supported format or API.

Specifically check:

- **`.cursor/rules/*.mdc`** — verify frontmatter fields (`description`, `globs`, `alwaysApply`)
  match the current schema at https://cursor.com/docs/context/rules
- **`.cursor/skills/*/SKILL.md`** — verify the frontmatter (`name`, `description`) and structure
  match the current skill format
- **`.cursor/agents/*.md`** — verify the agent format matches current Cursor agent documentation
- **`AGENTS.md`** — verify the format and section names are consistent with current Cursor
  conventions for agent instruction files
- **`.cursor/BUGBOT.md`** — verify the rules format matches https://cursor.com/docs/bugbot#rules
- **`*.code-workspace`** — verify folder path syntax and settings keys are still valid

## Flag deprecated patterns

Flag any use of deprecated or removed Cursor config patterns. Examples of things to watch for:

- Frontmatter fields that no longer exist or have been renamed
- Rule scoping syntax that has changed between versions
- MCP server config shapes that have changed in `mcp.json`
- Skill or agent invocation patterns that are no longer supported

## Validate internal consistency

- Every skill listed in the README skills table should have a corresponding `SKILL.md` file, and vice versa
- Every rule listed in the README rules table should have a corresponding `.mdc` file, and vice versa
- Channel IDs and other hardcoded values in rules should be verified as still correct if context suggests they may have changed
