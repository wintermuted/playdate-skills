# playdate-skills

> Agent skills for Playdate SDK development — VS Code Copilot and Smithery compatible.

A curated collection of `SKILL.md` files that give AI coding assistants accurate, up-to-date knowledge of the Playdate SDK, Lua conventions, and Playdate game development workflows. No equivalent exists in the Playdate ecosystem.

## What's a skill?

Skills are domain knowledge bundles for AI agents. Each skill packages:

- A `SKILL.md` with structured instructions (YAML frontmatter + Markdown)
- Optional `references/` — curated extracts from the official Playdate SDK docs

Skills are triggered automatically when you ask Copilot (or Claude via Smithery) Playdate-related questions.

## Available Skills

| Skill | Covers |
|-------|--------|
| [`playdate-sdk-core`](./playdate-sdk-core/) | Global module pattern, `import`, Lua 5.4 runtime, `pdxinfo` |
| [`playdate-build-workflow`](./playdate-build-workflow/) | `pdc` compiler, `PLAYDATE_SDK_PATH`, simulator, desktop testing |
| [`playdate-game-architecture`](./playdate-game-architecture/) | Push-down state machine, screen lifecycle, module separation, 30 FPS budget |

## Installation

### Via Smithery

```bash
npx smithery skill add wintermuted/playdate-sdk-core
npx smithery skill add wintermuted/playdate-build-workflow
npx smithery skill add wintermuted/playdate-game-architecture
```

### Manual (VS Code)

Copy the skill directory into your project's `.github/` folder and VS Code Copilot will pick it up automatically.

## Contributing

PRs welcome. Each skill lives in its own directory with a `SKILL.md`. See `.github/copilot-instructions.md` for the format and conventions.

Significant decisions about how the repository is organized are recorded in [`docs/adr/`](docs/adr/README.md).

## Related

- [playdate-mcp](https://github.com/wintermuted/playdate-mcp) — MCP server for live Playdate tooling (build, simulate, test)

## License

MIT
