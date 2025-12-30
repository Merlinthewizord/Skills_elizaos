# Plugins Reference (docs.elizaos.ai/plugins/reference)

Source: https://docs.elizaos.ai/plugins/reference

Plugin components:
- `actions`, `providers`, `evaluators`, `services`.
- Optional: `models`, `events`, `routes`, `tests`, `schema`, `dependencies`.

Action essentials:
- `name`, `description`, `validate`, `handler`, `examples`.

Provider essentials:
- `name`, `description`, `get()` returning `{ text, values, data }`.

Service:
- `Service` subclass with `serviceType`, `capabilityDescription`, `start`, `stop`.
