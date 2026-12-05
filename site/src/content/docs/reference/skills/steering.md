---
title: "/uneri-skills:steering"
description: "Project-wide steering docs (product, tech, structure)"
---

Project-wide steering docs (product, tech, structure).
Part of: Cross-cutting. See [all skills](./).

## Usage

```text
/uneri-skills:steering
```

## When Claude picks it

This is the skill's own description, which Claude reads to decide when to use it:

> Use when a project needs steering docs (product / tech / structure) for spec-driven development — bootstraps `.kiro/steering/` from the codebase and the project's product documents (PRD, strategy, ADRs), or syncs it when the code or those documents have drifted. The UC-layer domain docs (`domain-model.md` / `actors.md` / `glossary.md` under `.kiro/uneri/`) are referenced as domain steering, never duplicated. Triggers include "set up steering", "create product/tech/structure docs". Takes `[--lang {code}]`.
