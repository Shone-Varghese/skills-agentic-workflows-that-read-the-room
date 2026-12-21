---
name: update-github-info
description: Refresh Mona's GitHub information page from the official GitHub Blog and Changelog.
intent: Keep Mona's GitHub information page current with concise, practical updates from official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    draft: false
    base-branch: main
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Review the current GitHub information page and update it with useful, recent information for Mona.

1. Read `notes/mona-notes.md` and follow its editorial guidance.
2. Read `site/content/github-info.md` to understand the existing page.
3. Web fetch `https://github.blog/latest/`, `https://github.blog/changelog/`, and `https://awesome-copilot.github.com/workflows/` (Awesome Copilot workflows).
4. Identify only concise, practical updates that help developers learn GitHub faster.
5. Update `site/content/github-info.md` with the selected updates. Mention the source whenever information comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.
6. Use the configured `create-pull-request` safe output to open a pull request for Mona to review. Do not write directly to `main`.

Keep the update short and focused. If the fetched sources contain no meaningful update, call `noop` with a brief reason instead of creating a pull request.
