---
name: update-github-info
description: Refresh the GitHub Info page from the GitHub Blog and Changelog
intent: Keep the GitHub Info website practical and current with official GitHub news.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
network:
  allowed:
    - github.blog
    - blog.github.com
    - github.com
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [default]
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and follow those editorial instructions.

Fetch and review these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with a concise, practical summary of meaningful recent
GitHub news. Preserve Mona's existing editorial angle and keep the content useful for developers.
Mention the source whenever a change comes from the GitHub Blog, GitHub Changelog, or
Awesome Copilot workflows.

Only create a pull request when the fetched sources provide a meaningful update that is not
already represented in the file. Make the smallest change needed to improve
`site/content/github-info.md`, and do not modify any other file.

Use the configured `create-pull-request` safe output. Give Mona the pull request description and
title clearly, so Mona can review the proposed change. Call `noop` with a brief reason if no
meaningful update is available or there is no change to propose.
