---
kind: directive
sanitized: true
status: draft
---

# Example Directive: Add Health Checks To Agent Services

## Proposal

Every long-running agent service should expose a health endpoint and a short readiness check.

## Acceptance Criteria

- `GET /health` returns a simple OK response.
- Readiness checks validate required environment variables.
- Logs identify missing configuration without printing secret values.

## Rollout

Start with one service, verify, then apply to the rest of the fleet.
