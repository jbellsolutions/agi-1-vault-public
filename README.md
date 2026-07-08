# AGI-1 Vault Public

Sanitized public template for an Obsidian-backed agent memory vault.

The private `agi-1-vault` repo is a live operational memory system. It contains internal heartbeat
events, repo activity, Slack action records, Linear issue references, council outputs, and generated
notes. This public repo is the safe shareable version: the structure, conventions, and setup path
without private operating data.

## What This Is

AGI-1 Vault is a git-synced knowledge base for an autonomous software-review and improvement loop.
It is designed to make agent activity inspectable, searchable, and durable.

The pattern is simple:

- A heartbeat service observes repo events.
- A council or reviewer process turns those events into suggestions, lessons, and directives.
- The results are written as linked Markdown.
- The Markdown vault syncs to Git.
- Obsidian becomes the human-readable memory interface.

## What This Public Repo Includes

- A safe Obsidian vault structure.
- Example note formats with fictional placeholder data.
- A sanitization checklist.
- A sync contract for any service that writes notes into the vault.
- A suggested folder layout for heartbeats, repo briefs, suggestions, directives, lessons, and conversations.

## What Was Not Published

- Real heartbeat logs.
- Private repo activity.
- Slack user IDs or messages.
- Linear issue IDs.
- Client, customer, or internal operator context.
- Council transcripts from private systems.
- Any live machine-written memory.

## Open In Obsidian

```bash
git clone https://github.com/jbellsolutions/agi-1-vault-public ~/Obsidian/agi-1-vault-public
```

Then in Obsidian:

1. Choose **Open folder as vault**.
2. Select `~/Obsidian/agi-1-vault-public`.
3. Start at [Home.md](Home.md).

## Recommended Sync Rules

- Let the machine write append-only notes.
- Pull with rebase before pushing.
- Never force-push generated memory.
- Keep private runtime output in a private repo.
- Publish only templates, examples, and sanitized summaries.

## Layout

| Path | Purpose |
|---|---|
| `heartbeats/` | Daily event logs from repo, product, or ops activity |
| `projects/repos/<owner__repo>/` | Per-repo briefs, suggestions, and deliberations |
| `genome/lessons/<YYYY-MM>/` | Lessons distilled from updates |
| `genome/directives/<id>/` | Fleet-wide improvement proposals and status |
| `genome/activity/` | Append-only audit log of agent actions |
| `conversations/agi1/` | Human-agent conversations |
| `docs/` | Setup, sync contract, and sanitization rules |

## Build Your Own

Use [docs/SYNC-CONTRACT.md](docs/SYNC-CONTRACT.md) as the contract for a heartbeat service that writes
Markdown files into this vault.

Use [docs/SANITIZATION.md](docs/SANITIZATION.md) before publishing any generated memory publicly.

## License

MIT.
