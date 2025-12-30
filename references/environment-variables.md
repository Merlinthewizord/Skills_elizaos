# Environment Variables (docs.elizaos.ai/projects/environment-variables)

Source: https://docs.elizaos.ai/projects/environment-variables

Key server settings:
- `ELIZA_SERVER_AUTH_TOKEN` for API auth (X-API-KEY header).
- `ELIZA_UI_ENABLE` to force UI on/off.
- `NODE_ENV` affects UI defaults and security.

Guidance:
- In production, set `ELIZA_SERVER_AUTH_TOKEN` and disable UI unless needed.
- Keep sensitive values in `.env` or secrets manager.
