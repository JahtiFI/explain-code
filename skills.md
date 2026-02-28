# Claude Code Skills Reference

Claude Code skills are reusable prompt snippets that can be invoked like slash commands.

## Skill File Format

Skills are `.md` files with YAML frontmatter:

```markdown
---
name: skill-name
description: One-line description used for matching and display.
---

Instructions injected into Claude's context when the skill is invoked.
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Identifier used to invoke the skill (`/skill-name`) |
| `description` | Yes | Shown in skill list; also used for semantic matching |

## Directory Layout

Skills live under `~/.claude/skills/`:

```
~/.claude/skills/
└── <skill-name>/
    └── <skill-file>.md
```

Each subdirectory is a skill. Claude Code loads all skill files at startup.

## Invoking a Skill

- Type `/skill-name` in the Claude Code prompt
- Or describe what you want — Claude Code matches skills by description

## Writing Good Skills

- Keep the prompt body focused and action-oriented
- Use numbered steps for multi-part instructions
- Include examples or output format expectations
- Avoid overly long prompts; be concise

## This Skill: explain-code

See `exaplain-skills.md` for the full definition.
