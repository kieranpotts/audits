# Overview

An architecture audit evaluates the structure of a system at a particular
revision. Review the code and data structures for problems such as tangled
dependencies, shallow abstractions, and duplicated logic.

## What to examine

Follow dependencies across modules. Look for places where a small change
requires edits in several components. For each finding, cite the files and
lines involved and explain the cost to someone maintaining the system.

Review the implementation independently of the
[design docs](https://github.com/kieranpotts/design), which describe the
current production architecture. Checking whether those docs are up to date
is a separate task. Security and privacy findings belong in the
[risk register](https://github.com/kieranpotts/risks).

## What happens after review

Merged reports stay unchanged in the [audit index](../audits/INDEX.md).
Teams can use the findings to plan refactoring. Record any reassessment in
a new report so readers can compare findings across revisions.
