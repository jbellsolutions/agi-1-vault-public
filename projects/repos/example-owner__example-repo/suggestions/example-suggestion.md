---
kind: suggestion
sanitized: true
risk: caution
status: proposed
---

# Add Structured Logging Around Model Calls

## Summary

Add request IDs and timing logs around model calls so retries, rate limits, and latency are visible.

## Why It Matters

Silent retries make systems look stuck. Structured logs make failures traceable without exposing
prompt contents or secrets.

## Safe Apply Notes

- Do not log API keys.
- Do not log full prompts by default.
- Include request ID, provider, model, duration, retry count, and final status.
