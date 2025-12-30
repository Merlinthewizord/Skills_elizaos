# Runtime Models (docs.elizaos.ai/runtime/models)

Source: https://docs.elizaos.ai/runtime/models

ModelType highlights:
- TEXT_SMALL / TEXT_MEDIUM / TEXT_LARGE
- TEXT_EMBEDDING
- IMAGE_GENERATION / IMAGE_ANALYSIS
- SPEECH_TO_TEXT / TEXT_TO_SPEECH

Usage:
- `runtime.useModel(ModelType.TEXT_LARGE, { prompt, temperature, maxTokens })`
- Pass a provider name to force one.

Notes:
- Providers are chosen by priority; fallback if one fails.
