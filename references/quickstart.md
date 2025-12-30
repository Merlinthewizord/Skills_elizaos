# Quickstart (docs.elizaos.ai/quickstart)

Source: https://docs.elizaos.ai/quickstart

Key flow:
- Create project: `elizaos create`
- Pick database (pglite) and model provider.
- `cd <project>` then run `elizaos start`.
- UI at `http://localhost:3000`.

Troubleshooting notes:
- Ensure `OPENAI_API_KEY` is set in `.env`.
- PGLite path via `PGLITE_DATA_DIR`.
- Restart server if UI not reachable.
