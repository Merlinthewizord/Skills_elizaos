# Customize an Agent (docs.elizaos.ai/guides/customize-an-agent)

Source: https://docs.elizaos.ai/guides/customize-an-agent

Workflow:
- Edit `src/character.ts` (or project character file).
- Update `name`, `system`, `bio`, `topics`, `messageExamples`, `style`.
- Add platform plugin env vars (Discord example shown in guide).
- Restart with `elizaos start` or `elizaos dev`.

Notes:
- `messageExamples` is a 2D array of conversation turns.
- Use `style.all` and `style.chat` to shape tone.
