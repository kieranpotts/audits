# Audit title, eg. "Payment service architecture review"

- **Auditors:** Your Name [@your-github-handle], ...
- **Audit date:** YYYY-MM-DD
- **Audit PR:** #...
- **Scope:** Repositories, subsystems, or services reviewed. Include the
  revision where possible, eg. `owner/repo@<commit>`.

## Summary

Summarize the structural health of the code and the most important findings
in one paragraph.

## Scope and method

Which repositories, services, or directories did you inspect? How did you
examine them? Mention any exclusions and explain how they limit the review.

## Findings

List findings in priority order. Use the same IDs in the table and the
detailed findings below.

| ID  | Finding     | Type                  | Priority | Location         |
| --- | ----------- | --------------------- | -------- | ---------------- |
| F01 | Short title | Shallow abstraction   | HIGH     | `path:lines`     |
| F02 | Short title | Tangled dependency    | MEDIUM   | `path:lines`     |
| F03 | Short title | Single-caller wrapper | LOW      | `path:lines`     |

### F01 — Short title

- **Type:** Shallow abstraction | Tangled dependency | Single-caller wrapper |
  Duplication | Leaky boundary | Inverted dependency | Misnamed
  abstraction | ...
- **Priority:** HIGH | MEDIUM | LOW
- **Location:** File paths and line numbers, eg. `handlers/orders.go:120-180`.

Describe what the code does and why the structure matters. Explain what
becomes harder to change, understand, or test. Leave fixes for later work.

### F02 — Short title

- **Type:** ...
- **Priority:** ...
- **Location:** ...

...

## Themes

Which findings share a cause? Cite their IDs and explain the pattern.

## Priorities

Which findings deserve attention first? Explain the likely impact of each
relative to the effort involved.
