---
name: update-github-info
description: Keep Mona's GitHub Info page current with concise, useful official GitHub updates for developers.
intent: Keep Mona's GitHub Info page useful and current with practical, source-backed GitHub updates for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
network:
  allowed:
    - github.blog
    - github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info update] "
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
    max-patch-files: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before editing. Review both official sources:

- Fetch https://github.blog/latest/
- Fetch https://github.blog/changelog/

Choose only recent, relevant updates that help developers learn GitHub faster and fit Mona's editorial angle. Add concise, practical summaries with a direct source link for every item; do not repeat material already covered, infer unsupported details, or change unrelated page content. Edit only `site/content/github-info.md`.

If neither source has a useful new item, the page already covers the relevant updates, or the evidence is insufficient, make no edits and call `noop` with a brief reason. Otherwise, use the configured `create-pull-request` safe output to open one reviewable PR against `main`. Keep the PR limited to the allowed page, summarize the additions and their sources, and address the review request to Mona. Never write directly to `main` or merge the PR.
