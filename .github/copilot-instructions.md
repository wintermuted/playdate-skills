# Copilot Instructions — playdate-skills

Agent skill library for Playdate SDK development. VS Code Copilot + Smithery compatible SKILL.md files.

## Structure

One directory per skill, each containing:

- `SKILL.md` — YAML frontmatter + Markdown instructions
- `references/` (optional) — curated docs extracted from the official Playdate SDK

## SKILL.md Format

```yaml
---
name: skill-name
description: >
  Trigger description. Should clearly identify when this skill applies.
  Start with the main topic (e.g. "Playdate SDK...").
---

# Skill Title

## Section
...
```

## Conventions

- `name` must match the directory name (kebab-case)
- `description` is the primary trigger — write it to be unambiguous about scope
- Reference docs in `references/` are manually curated extracts — not live-scraped
- Keep skills focused — one topic per skill
- Test each skill by asking a Playdate-related question in VS Code Copilot

## Adding a New Skill

1. Create `skill-name/` directory
2. Add `skill-name/SKILL.md` with frontmatter and content
3. Optionally add `skill-name/references/` with extracted SDK docs
4. Update `README.md` skills table
