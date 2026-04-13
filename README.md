# agent-mesh-contracts

Shared **versioned** event and API contracts for the Agent Mesh platform.

Consumers: `agent-mesh-pipeline`, `agent-mesh-execution`, `agent-mesh-dashboard`, `agent-mesh-infra` (validation).

## Versioning

- Bump `schema_version` in payloads when making breaking changes.
- Prefer additive fields; deprecate with docs before removal.

## Layout

| Path | Description |
|------|-------------|
| `schemas/` | JSON Schema drafts for Redis/Postgres payloads |
| `openapi/` | Optional HTTP APIs (webhooks, health) |

## Events (summary)

- **MarketSnapshot** — normalized tick/bar + features (feed → Redis/DB).
- **Signal** — model/rules output (signal worker → queue).
- **ApprovedIntent** — post-risk instruction (risk → execution queue).
- **ExecutionResult** — broker response + idempotency key (execution → DB).

## License

MIT
