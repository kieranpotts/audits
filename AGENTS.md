# [Project Name] – Architecture Audits

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Project overview

A template for architecture audits — an archive of point-in-time evaluations of
a system's structural integrity.

This repository is documentation, not code. There is nothing to build, lint,
or run.

## Project structure

- **`audits/`** — One subdirectory per audit report,
  `audits/YYYY-MM-DD-<slug>/`, dated by when the audit was performed. `INDEX.md`
  is a catalog of every audit, newest first. `TEMPLATE.md` is the starting point
  for creating a new audit report.

- **`docs/`** — General guidance for humans and agents on running and
  maintaining architecture audits.

## Workflow

Audit reports are point-in-time snapshots with no lifecycle states.

1.  Choose the target codebase(s). Branch off `latest/main` as
    `latest/audit/<slug>`.

2.  Audit the target and write `audits/YYYY-MM-DD-<slug>/README.md` from the
    template, with its metadata header. Reference any supporting artifacts.

3.  Prepend a row to `audits/INDEX.md`.

4.  Commit as `create: <description>`, description all lowercase. Push and open
    a draft PR with the same title.

5.  Add the PR number to the report header, committed separately as
    `chore: add pr number to architecture audit report`.

6.  Mark the PR ready, and resolve review comments.

7.  Squash-merge as `update: <description>` and delete the branch.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Write in American English.

- Every report MUST be dated and scoped to the whole system or a named part.
  It SHOULD give the exact revision audited (`<team>/<repo>@<hash>`).

- Audit only the as-built static structure of code and data. Do not review
  design docs or drift from the intended architecture.

- Security and privacy findings MUST NOT be included. They belong in the risk
  register.

- Reports SHOULD NOT suggest fixes or designs. Do not change code or open
  PRs against code repositories.

- Every finding MUST cite specific files and lines.

- Merged reports MUST NOT be edited. Reassess with a new report.

- The issue tracker SHOULD only be used for maintenance of this repository.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## Skills

The `.agents/skills/` directory provides on-demand skills for managing the
lifecycle of architecture audits. See the `README` in that directory for
descriptions of the available skills and their triggers. It is RECOMMENDED to
use these skills to drive the audit workflow.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as needed for the task.

- [**TS-3: Design Docs**](https://kieranpotts.com/standards/003/AGENTS.md)
- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
