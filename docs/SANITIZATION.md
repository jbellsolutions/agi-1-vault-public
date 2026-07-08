# Sanitization Checklist

Use this checklist before making any generated vault public.

## Remove Or Redact

- API keys, tokens, secrets, cookies, and bearer strings.
- Slack, Discord, Gmail, Notion, Linear, ClickUp, CRM, or customer identifiers.
- Private repo URLs if the repo itself is not intended to be discussed.
- Client names, customer names, lead data, transcripts, emails, and phone numbers.
- Local file paths and machine names.
- Internal incident details that expose attack surface.
- Full prompts, model traces, and tool outputs that include private context.
- Generated memory that was not explicitly written for public sharing.

## Keep

- Folder structure.
- Generic note templates.
- Fictional examples.
- Sanitized operating principles.
- Public upstream project links.
- High-level architecture summaries.

## Public Repo Rule

Do not publish by deleting sensitive files from the private repo and pushing the same history.

Create a fresh public repo with a fresh history.

## Recommended Pre-Push Scan

Search for:

```text
api_key
secret
token
password
bearer
slack:
linear=
client
customer
@example.com
sk-
ghp_
github_pat_
```

Then manually review any generated notes that mention people, customers, private repos, or external
systems.
