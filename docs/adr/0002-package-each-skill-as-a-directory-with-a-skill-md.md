# 0002: Package each skill as a directory with a SKILL.md

- Status: Accepted
- Date: 2026-12-21
- Supersedes: None
- Superseded by: None

## Context

playdate-skills gives coding agents knowledge of the Playdate SDK, its Lua conventions and Playdate game development workflows. The [README](../../README.md) describes it as "VS Code Copilot and Smithery compatible" and documents two ways to install a skill: through Smithery, or by copying the skill's directory into a project.

The initial scaffold, [`2f85daf`](https://github.com/wintermuted/playdate-skills/commit/2f85daf367ade1e5308de2a63a0fa8a4d4b2a2d7) (2026-05-02), added three skills, each as a top-level directory with a `SKILL.md`: `playdate-sdk-core`, `playdate-build-workflow` and `playdate-game-architecture`. The same commit wrote down the format in [the agent instructions](../../.github/copilot-instructions.md#skillmd-format), including "`name` must match the directory name", "`description` is the primary trigger", "Keep skills focused — one topic per skill" and "Reference docs in `references/` are manually curated extracts — not live-scraped".

The reasons for this layout are not recorded beyond the compatibility claim. Reconstructed: VS Code Copilot and Smithery both work with skills as folders whose `SKILL.md` front matter names the skill and says when to use it, so this layout lets either tool install one skill on its own.

## Decision

We will package each skill as its own top-level directory, with no build step.

- The directory name is the skill's kebab-case name.
- The directory contains `SKILL.md`: YAML front matter with `name`, equal to the directory name, and `description`, which says when the skill applies, followed by the instructions in Markdown.
- A skill may add a `references/` directory with extracts from the official Playdate SDK documentation, chosen and updated by hand rather than scraped.
- Each skill covers one topic.
- The README's "Available Skills" table lists every skill.
- The repository is what users install from. It has no package manifest, build output or generated files.

## Alternatives considered

- Reconstructed: one skill covering all of Playdate development. Its description would match almost any Playdate question, so an agent would load all of it every time.
- Reconstructed: generating `references/` from the SDK documentation automatically. The agent instructions rule out live scraping; why is not recorded.

## Consequences

- A skill can be installed alone, by copying its directory or through Smithery, and changes take effect without a release.
- A skill's directory name is part of how people install it. The README's Smithery commands use it, so renaming a skill breaks existing install instructions.
- `description` decides when an agent loads a skill, so each one has to name its scope precisely. Skills whose descriptions overlap may be loaded together or instead of each other.
- Top-level directories without a `SKILL.md`, such as `docs/`, are not skills.
- Nothing checks the format. No CI verifies that `name` matches the directory or that the README lists every skill. The agent instructions ask for each skill to be tried by asking a Playdate question in VS Code Copilot.
- Hand-curated references have to be updated by hand when the Playdate SDK changes. At the time of writing, no skill has a `references/` directory.
