# Character Interface (docs.elizaos.ai/agents/character-interface)

Source: https://docs.elizaos.ai/agents/character-interface

Essentials:
- Character is config; Agent is runtime instance.
- Core fields: `name`, `bio`, `system`, `topics`, `messageExamples`, `style`, `plugins`, `settings`.
- `plugins` can be loaded conditionally with env vars.
- Use `settings.secrets` for sensitive values.
- Validate with `validateCharacter` where available.

Minimal example:
- `name`, `bio`, `system`, `plugins`, `style`.
