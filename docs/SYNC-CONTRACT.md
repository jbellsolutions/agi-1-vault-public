# Sync Contract

Use this contract for any heartbeat or agent service that writes into the vault.

## Writer Rules

- Write Markdown files only.
- Keep writes deterministic and idempotent when possible.
- Pull with rebase before push.
- Never force-push machine-generated memory.
- Use append-only logs for daily heartbeat and activity notes.
- Keep one stable path per artifact.

## Recommended Artifact Types

```text
heartbeats/YYYY-MM-DD.md
projects/repos/<owner__repo>/brief.md
projects/repos/<owner__repo>/suggestions/<suggestion-id>.md
projects/repos/<owner__repo>/deliberations/<deliberation-id>.md
genome/lessons/YYYY-MM/<lesson-id>.md
genome/directives/<directive-id>/README.md
genome/activity/YYYY-MM-DD.md
conversations/agi1/YYYY-MM-DD.md
```

## Frontmatter

Every generated note should include frontmatter.

```yaml
---
kind: suggestion
created_at: 2026-01-01T12:00:00Z
source: heartbeat
risk: caution
status: proposed
sanitized: false
---
```

## Link Format

Use Obsidian-compatible wiki links for local graph traversal.

```text
[[projects/repos/example-owner__example-repo/brief|example-owner/example-repo]]
```

## Privacy Boundary

Default generated vaults should be private.

Publish a separate public repo only after sanitization.
