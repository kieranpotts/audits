# Best practices

## Focus on static structure

Limit the audit to the structure of the code and data. Look for obstacles
to maintaining, extending, porting, or inspecting the system.

Use dynamic tests to evaluate runtime qualities such as performance. Handle
security and privacy separately through threat modeling and the
[risk register](https://github.com/kieranpotts/risks).

## Fresh perspectives

If possible, ask someone outside the implementation team to review the
system. A reviewer unfamiliar with the original trade-offs may notice
problems that the team has come to take for granted. If the authors are
also the reviewers, an AI tool can offer another perspective.

## Cite evidence

Every finding MUST identify specific files and lines. Explain what a reader
can verify there. For example, replace "the API layer is messy" with a
specific observation.

> `handlers/orders.go:120-180` duplicates the same three-step validation
> across five handlers.

## Explain the cost

Explain how the structure affects maintenance. In the example above, a
change to validation requires five edits, and missing one could lead to
inconsistent results. Reports SHOULD NOT prescribe a fix.

## Prioritize findings

- **Impact.** How much simpler would the system become if the team addressed
  this finding? Would it make other improvements possible?

- **Effort.** How much work would the change involve? Consider how many
  components and teams it would affect.

- **Priority.** Assign `HIGH`, `MEDIUM`, or `LOW` based on impact relative
  to effort. For equal impact, prioritize the smaller change.

List the highest priorities first.

## Themes

Look for patterns across findings. For example, several instances of
duplicate validation may point to unclear ownership of a business rule.
