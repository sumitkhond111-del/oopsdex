---
title: GitHub Actions token lacks permission for this action
match: 'Resource not accessible by integration'
example: 'HttpError: Resource not accessible by integration'
links: https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication
---

## Cause
The workflow's `GITHUB_TOKEN` lacks the permission required for the API call, such as
commenting on a pull request or creating a release. Workflows triggered by
`pull_request` from a fork only receive a read-only token.

## Fix
1. Grant the needed permission in your workflow file under `permissions:`:
   ```yaml
   permissions:
     contents: read
     pull-requests: write
   ```
2. If the repository uses restricted defaults, check
   **Settings > Actions > General > Workflow permissions** and grant only the scopes
   the job needs.
3. For pull requests from forks, `pull_request` runs with a read-only token by design.
   Use `pull_request_target` only if you do not check out or run untrusted fork code.
