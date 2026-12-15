# bounty-scout

A read-only GitHub Actions workflow that polls for fresh open-source bounty
issues every 15 minutes and uploads the candidates as a workflow artifact.

- Searches GitHub for recent bounty issues (title, Algora, Opire signals).
- Applies a shallow signal pass: a candidate needs both a dollar amount and a
  named payout mechanism in the issue text. Everything else is marked as
  failing or unknown — this is triage, not a verdict.
- Dedupes against `seen-urls.json`.
- Never clones, builds, posts, comments, or claims anything.
  `permissions: contents: read`, default `GITHUB_TOKEN` only, no secrets.
- Kill switch: set the `SCOUT_KILL` repository variable to `1`.
- Run on demand from the Actions tab (`workflow_dispatch`).
