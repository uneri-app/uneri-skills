---
title: "/uneri-skills:sdd-trace"
description: "Audit use case ↔ spec ↔ requirement ↔ task consistency, and count progress"
---

Audit use case ↔ spec ↔ requirement ↔ task consistency, and count progress.
Part of: SDD: from spec to implementation. See [all skills](./).

## Usage

```text
/uneri-skills:sdd-trace
```

## When Claude picks it

This is the skill's own description, which Claude reads to decide when to use it:

> Use to audit UC↔spec↔requirement↔task consistency across the project — reports orphan specs, un-specced use cases, dangling task references, requirement/scenario coverage gaps, files that tools cannot count (requirement headings, orphaned sub-tasks) and states that contradict each other (all tasks done but not implemented), and counts progress as implemented use cases out of active ones (deprecated use cases are not counted). Given a spec name (`/uneri-skills:sdd-trace <feature>`), also reports that spec's status — phase, approvals, task progress, next action. Reports only; never writes, never blocks. Triggers include "trace check", "spec trace", "spec status", "show progress".
