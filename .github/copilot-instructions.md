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

<!-- Begin ADR instruction snippet -->

## Architecture Decision Records

This repository records significant architecture decisions as ADRs in `docs/adr/`, following the [wintermuted ADR standard](https://github.com/wintermuted/corpo/blob/main/adr/STANDARD.md).

- Before making an architectural change, read `docs/adr/README.md` and the relevant ADRs. Follow decisions with status `Accepted`. If a change would contradict an accepted ADR, say so and propose a superseding ADR instead of silently diverging.
- Propose a new ADR, in the same pull request as the change, when the change:
  - introduces a new runtime, infrastructure or hosting choice;
  - changes the data ownership or persistence model;
  - changes authentication, authorization or trust boundaries;
  - changes package or module boundaries;
  - adopts or removes a significant dependency or framework;
  - is otherwise expensive to reverse.
- Routine refactors, bug fixes, dependency version bumps and per-feature plans do not need an ADR.
- To write an ADR, copy `docs/adr/template.md` if this repository has one, otherwise the [corpo ADR template](https://github.com/wintermuted/corpo/blob/main/adr/template.md), to `docs/adr/NNNN-kebab-case-title.md` using the next unused four-digit number, and add it to the index in `docs/adr/README.md`. Set `Status: Proposed` unless the repository owner has already made the decision, in which case use `Accepted`. Proposed ADRs are not in force.
- Use the four statuses only (`Proposed`, `Accepted`, `Superseded`, `Deprecated`); put extra detail such as partial implementation in an optional `Status note:` bullet. `Status note` and repository-specific metadata bullets may be updated on accepted ADRs without changing `Date`.
- Link to ADR files or headings, not line anchors such as `#L13`.
- Do not rewrite accepted ADRs. To change direction, add a new ADR that supersedes the old one, and update the old ADR's `Status`, `Date` and `Superseded by` metadata and the index.
- Exception: when conforming existing ADRs to the standard during adoption, you may change their location, file name, title format, metadata and section order, but never the decision text, and keep their original `Date`. See [Conforming existing ADRs](https://github.com/wintermuted/corpo/blob/main/adr/STANDARD.md#conforming-existing-adrs).

<!-- End ADR instruction snippet -->
