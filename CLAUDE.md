# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A single Claude Code skill (`explain-code`) that teaches Claude to explain code using analogies, ASCII diagrams, step-by-step walkthroughs, and gotchas. It is installed as a user-level skill at `~/.claude/skills/explain-code/`.

## Skill Definition

The live skill file is `exaplain-skills.md` (note the typo in the filename — keep it, the install path matches). It has two parts:

- **Frontmatter** (`---` block): `name` and `description` metadata consumed by Claude Code at load time.
- **Body**: Prompt instructions injected into Claude's context when the skill is invoked.

To change skill behavior, edit the body of `exaplain-skills.md`. To rename or re-describe the skill, edit the frontmatter.

## Installation

```bash
cp -r . ~/.claude/skills/explain-code/
```

Claude Code picks up skills automatically on next launch — no restart needed if already running, just re-open the session.

## Skill Format Rules

- Frontmatter fields: `name` (used as `/slash-command`) and `description` (used for semantic matching).
- One skill per subdirectory under `~/.claude/skills/`.
- The `.md` filename inside the directory doesn't matter; the `name` frontmatter field determines the invocation name.
