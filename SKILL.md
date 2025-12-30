---
name: elizaos
description: Build, customize, and operate ElizaOS agents, projects, and plugins using official docs (docs.elizaos.ai). Use for creating agents/characters, configuring plugins, wiring runtime/models, CLI workflows, env configuration, and testing/deploying ElizaOS projects.
---

# ElizaOS Agent Builder

Follow this skill when a user asks to build or modify an ElizaOS agent, project, or plugin.
Keep responses practical and tied to ElizaOS conventions.

## Workflow

1) Identify scope
- Agent/character changes only, or full project setup, or plugin development.
- Ask for the target repo path and desired behavior if unclear.

2) Use the docs references
- All docs pages are mirrored under `references/docs/`.
- Find the exact file via `references/docs/index.txt` (maps URL -> filename).
- When possible, load only the specific page(s) you need.
- The short curated refs remain in `references/*.md` for quick access.

3) Apply ElizaOS patterns
- Characters are config objects; agents are runtime instances.
- Keep plugins ordered: core first, providers next, platforms, data, bootstrap last.
- Load plugins conditionally based on env vars.
- Use `.env` for secrets; never hardcode keys.

4) Deliver edits
- Prefer TypeScript character files when available.
- Add new plugins via `plugins` array and ensure they are registered in project code.
- Provide testing guidance: `elizaos dev` for local, `elizaos test` for suites.

## When you need more detail
Open the specific reference file above instead of browsing broadly.

## Common tasks
- Create or update `src/character.ts` / `*.character.ts`.
- Add a plugin: create action/provider/service in plugin module and register in project.
- Configure model providers and platform integrations through `.env` and conditional plugin loading.
- Start agent with `elizaos dev` or `elizaos start`.
