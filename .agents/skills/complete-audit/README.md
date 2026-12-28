# Complete audit

Checks an audit report is settled, then squash-merges it into the `latest/main`
trunk.

Before merging, the agent verifies the pull request is out of draft, that no
review threads are left unresolved, and that the report's row is present in
`audits/INDEX.md`. It then asks you to confirm, squash-merges, and deletes the
`latest/audit/<slug>` branch upstream. The report's content is never edited —
once on `latest/main`, an audit report is an immutable snapshot.

## Interactivity

This skill is interactive, and deliberately so. It always stops to ask for
explicit confirmation before merging, and it may also ask which pull request
to land when it cannot infer the target from the checked-out branch.

Because the confirmation gate is unconditional, this skill cannot be used in
unattended, away-from-keyboard workflows. That is intentional: merging is
irreversible in practice, since reports on `latest/main` are never amended.

## How to invoke

From a `latest/audit/*` branch:

> Complete audit.

> Complete this audit.

> Merge the audit.

> This audit is complete.

Or name the target:

> Complete #42.

> Complete the most recent audit.

## Outcomes

The report lands on `latest/main` as a single squash commit, and its
`latest/audit/<slug>` branch is deleted upstream. Your local branch is kept.

If the pull request is still a draft, has unresolved review threads, or is
missing its index row, the agent reports the problem and merges nothing.
Otherwise it reports the squash commit and the state of the branch.

## Recommended models

A mid-tier model. The merge itself is mechanical, but judging whether review
feedback is genuinely settled — as opposed to merely marked resolved — takes
a little more reasoning than the other steps in this workflow.

## Suggested workflows

Run this last, after review feedback has been gathered and resolved. Do not
run it to "tidy up" a stale audit branch whose report was never finished:
an incomplete report on `latest/main` cannot be fixed later, only superseded
by a whole new audit.

```mermaid
flowchart LR
  %% Node labels and classes.
  draft["🤖<br/>draft the report"]:::agentic
  write["🧑<br/>audit architecture,<br/>write findings"]:::anthropic
  review["🤖<br/>ready for review"]:::agentic
  complete["🤖🧑<br/>land in latest/main"]:::interactive

  %% Main workflow sequence.
  draft ==> write
  write ==> review
  review ==> complete

  %% Class definitions.
  classDef agentic fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px
  classDef scripted fill:#e2e3e5,stroke:#4b5157,color:#383d41,stroke-width:1px
  classDef interactive fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px,stroke-dasharray:6 3
  classDef anthropic fill:#d4edda,stroke:#155724,color:#155724,stroke-width:2px,stroke-dasharray:6 3
```

## Related skills

- [**draft-audit**](../draft-audit/) — Runs first, creating the branch, the
  report, and the index row that this skill checks for before merging.

- [**review-audit**](../review-audit/) — Runs immediately before, taking the
  pull request out of draft. This skill refuses to merge until that has
  happened.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — Covers the audit
  workflow, including the merge conventions this skill follows.
