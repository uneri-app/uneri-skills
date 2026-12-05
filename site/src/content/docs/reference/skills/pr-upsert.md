---
title: "/uneri-skills:pr-upsert"
description: "Create or update the current branch's pull request, always labelled"
---

Create or update the current branch's pull request, always labelled.
Part of: Cross-cutting. See [all skills](./).

## Usage

```text
/uneri-skills:pr-upsert <feature-name> | <bug|enabler|chore> ["<summary>"]
```

## When Claude picks it

This is the skill's own description, which Claude reads to decide when to use it:

> "Use to create-or-update the GitHub Pull Request for the current branch, always with a label saying what it is for: the `UC-{CTX}-NNN` label for a use case's spec (`{feature-name}`), or `bug` / `enabler` / `chore` for a PR no UC owns. Requires `gh` and a GitHub remote; every write waits for the user's confirmation unless `.uneri.json` sets `confirm.pr` to `false`. Triggers include \"open a PR for this feature\", \"update the PR\", \"PR upsert\". NOT for merging, requesting review, or linking Issues (that is `uneri-skills:issue-upsert`)."
