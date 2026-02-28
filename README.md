# explain-code — Claude Code Skill

A [Claude Code](https://claude.ai/claude-code) skill that explains code with visual diagrams and analogies.

## What it does

When invoked, this skill instructs Claude to explain any code or codebase using:

1. **An analogy** — compares the code to something from everyday life
2. **An ASCII diagram** — shows flow, structure, or relationships visually
3. **A step-by-step walkthrough** — explains what happens in plain language
4. **A gotcha** — highlights a common mistake or misconception

## Usage

Invoke the skill in Claude Code by typing `/explain-code` or when asking "how does this work?"

## Installation

Copy `exaplain-skills.md` to `~/.claude/skills/explain-code/` on your machine.

## File Structure

```
explain-code/
├── exaplain-skills.md   # Skill definition (frontmatter + prompt)
├── CLAUDE.md            # Claude Code instructions for this project
├── README.md            # This file
└── skills.md            # Claude Code skills system reference
```
