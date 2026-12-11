---
title: The spec files contract
description: The parts of actors.md, domain-model.md and the spec files that tools read, and how progress is counted from them.
---

The `uneri-skills` skills write these files, and tools read them: `sdd-trace`, dashboards that show progress, and CI checks.
This page fixes the parts that tools read, so the same files give the same counts in every project and every language.
The use cases themselves are in [the use-cases.md contract](../use-cases-contract/), and the `phase` field in
[the spec.json phase contract](../spec-json-phase/). Normative keywords (MUST, MUST NOT, SHOULD) apply.

**Canonical tokens stay English in every language:** IDs (`UC-`, `EVT-`, `AGG-`), keys, `Requirement`, `User Story`,
`Acceptance Criteria`, and the checkbox syntax. Prose, display names and other headings follow the project language (`lang` in `.uneri.json`).

The spec files keep the shape Kiro uses for `requirements.md` and `tasks.md`, so a spec written with `uneri-skills` can
also be worked on in Kiro.

## 1. `actors.md`

```markdown
## Actor catalog

### ClinicStaff

**Clinic staff** (human) | Main UCs: 001–007
```

- An actor MUST be declared as a level-3 heading `### <Identifier>`. **Every level-3 heading in the file is read as an
  actor**, whatever section it is in (section names can be in any language); use level-4 headings for anything else.
  Level-2 headings, level-4 headings and below, and lines inside fenced code blocks are not actors.
- The identifier MUST be PascalCase: `^[A-Z][A-Za-z0-9]*$` (`ClinicStaff`; not `clinic_staff` or `clinic staff`). The
  localized label goes in the body.
- A table or a list of actors declares nothing a tool can read.
- The `actor:` line of a use case uses these identifiers, several joined by `/` (`Owner / PM`).

## 2. `domain-model.md`

- Events and aggregates are found by their IDs, `EVT-<CTX>-NNN` and `AGG-<CTX>-NNN`, anywhere in the file (in a heading,
  a table cell or a sentence).
- A use case's `realizes` and `aggregates` refer to these IDs.

## 3. A spec and its use case

- Each spec lives in `.kiro/specs/<NNN>-<slug>/`. One use case has one spec.
- **`spec.json` `traces_uc` is the link** from the spec to its use case. The `<NNN>` in the directory name is a
  convenience: when it differs from the use case's number, `traces_uc` wins and `sdd-trace` reports the difference.
- `spec.json` `phase` and `approvals` follow [the spec.json phase contract](../spec-json-phase/).

## 4. `requirements.md`

```markdown
### Requirement 1: Book a visit

**User Story:** As clinic staff, I want to book a visit for a pet, so that the appointment is on record

#### Acceptance Criteria

1. When clinic staff submit a valid date and description, the application shall save the visit.
2. If the date is in the past, then the application shall refuse the visit.
```

- A requirement MUST start with a heading whose text is `Requirement <N>` (`<N>` a whole number), written
  `### Requirement <N>: <title>`. A reader also accepts `##`, no colon, or a full-width colon. A localized heading such
  as `### 要件 1` is not a requirement to a tool.
- It SHOULD have a `**User Story:**` line. (Files written before 0.9.0 have `**Objective:**`; rename it.)
- Its acceptance criteria are the numbered list under it (`1.`, `2.`, …), until the next level-2 or level-3 heading.
  A requirement without one is reported.
- Acceptance criterion `M` of requirement `N` is referred to as `N.M`. **These numbers are never reused or renumbered**:
  tasks, tests and verification steps refer to them.

## 5. `tasks.md`: which lines are tasks, and which count

- A task is a checkbox line at any indentation: `- [ ] <text>`. `[x]` or `[X]` is done; `[-]` (in progress), `[~]` (queued)
  and `[ ]` are not done. `- [ ]*` marks an optional task.
- **Headings are never tasks.** Group tasks under any headings you like; the counts do not change.
- Parent and child:
  - When any task in the file is numbered (its text starts with `1`, `1.1` or `2.`), a task `N.M` is a child of task `N`,
    whatever the indentation. A numbered task whose parent number does not exist is an **orphaned sub-task** (reported).
  - When no task is numbered, an indented checkbox is a child of the task above it.
  - **Do not mix the two.** In a file with numbered tasks, an unnumbered checkbox is a task of its own even when it is
    indented below a numbered task, and that numbered task stays a task too (reported as mixed numbering). Likewise, a
    task text that starts with a number is read as a task number (`3 retries` is task 3): reword it (`Retry 3 times`).
- **Only leaf tasks count** (tasks without children). A parent's state follows its children; counting it would count the
  same work twice. Optional tasks are counted apart.

`uneri-skills:sdd-tasks` writes a group as a numbered parent (`- [ ] 1 <group>`) with its tasks as `- [ ] 1.1 <task>`, and
`uneri-skills:sdd-impl` checks the parent off when all its children are done. Both shapes below count three tasks:

```markdown
- [ ] 1 Order creation
- [ ] 1.1 Create the order
- [ ] 1.2 Refuse an empty cart
- [ ] 2 Cancellation
- [ ] 2.1 Cancel an unshipped order
```

```markdown
## Order creation

- [ ] Create the order
- [ ] Refuse an empty cart

## Cancellation

- [ ] Cancel an unshipped order
```

## 6. Counting progress

- **Use cases:** implemented / active, as in [section 6 of the use-cases.md contract](../use-cases-contract/#6-counting-use-cases).
  A use case is implemented only when its spec's `phase` is `"implemented"` (a GO from `sdd-validate-impl`).
  **Done tasks alone never make a use case implemented.**
- **Tasks:** done leaves / all leaves, per spec (section 5). This is how far the work has gone, not whether it is done.

When the files contradict each other, a tool reports the contradiction instead of choosing a side:

| What the files say                                              | What it means                                                                   |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Every task is done, `phase` is not `implemented`                | Not validated yet: run `sdd-validate-impl`                                      |
| `phase` is `implemented`, some task is open                     | The spec changed after the GO                                                   |
| Tasks are checked off, `approvals.tasks.approved` is not `true` | Re-approve the tasks after a reopen; otherwise the work started before approval |

`uneri-skills:udd-validate` (actors) and `uneri-skills:sdd-trace` (spec files and states) report every rule on this page
that a file breaks.
