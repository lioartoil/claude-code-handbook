# CLAUDE.md

A personal engineering handbook of Claude Code commands, skills, hooks, rules and templates, extracted from real engineering sessions. It is reference documentation, not an application: there is no build system, test suite or application code.

## Authoring Conventions

- Commands and rules are self-contained single files. Skills are directories: `skills/<name>/SKILL.md` with an optional `references/` subdirectory.
- Commands carry YAML frontmatter with `name` and a `description` that starts "Use when".
- Private commands (`daily-log`, `weekly-review`, `quarterly-review`, `sprint-status`) set `disable-model-invocation: true`, so only the user can start them.
- Language-specific rules use `paths:` frontmatter so they load only for matching files.
- Hook scripts must be executable (`chmod +x`). Exit 0 allows; exit 2 blocks, with the reason on stderr.
- A plugin install registers hooks from `hooks/hooks.json`; a manual install registers them in `~/.claude/settings.json`.
- Use placeholder values (`your-org`, `your-app`, `your-core-lib`, `PROJ-123`, `your-company.atlassian.net`) for org-specific references. Users replace these during setup.

## Validating Changes

No build or test commands exist. To validate:

- Markdown: check that it renders and that any YAML frontmatter parses.
- Integration: copy or symlink the file into `~/.claude/` and invoke it in a Claude Code session.
- Hooks: `echo '{"tool_name":"Bash","tool_input":{"command":"test"}}' | ./hooks/your-hook.sh`

## Compact Instructions

When compacting, preserve decisions about skill frontmatter, hook configuration and rule scoping, and the active issues (number and title).
