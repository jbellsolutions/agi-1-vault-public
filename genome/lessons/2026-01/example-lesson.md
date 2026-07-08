---
kind: lesson
sanitized: true
---

# Retries Need Observability

## Micro Lesson

When adding retries around model or API calls, also add structured logging for retry count, duration,
and final outcome.

## Macro Lesson

Reliability work is incomplete if the operator cannot see what the system recovered from.
