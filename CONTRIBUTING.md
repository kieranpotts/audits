# Contributing

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

Anyone with write access can run an architecture audit. Follow these steps to
review the code and submit your report. See the [audit guide](./docs/) for
advice on collecting evidence and prioritizing findings.

See also [TS-3](https://kieranpotts.com/standards/003)
for the technical standard that underpins this process.

> [!IMPORTANT]
> The terms REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD, SHOULD NOT,
> OPTIONAL, and MAY have the meanings defined in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Workflow

> [!TIP]
> [Agent skills](./.agents/skills/) are available to help automate some steps in
> this workflow.

1.  Choose the repositories, services, or directories to audit.

2.  Create a branch from `latest/main` named `latest/audit/<slug>`. Use a
    short, hyphenated description, eg. `latest/audit/payment-service`.

3.  [Review the code and data structures](./docs/best-practices.md).

4.  Write your report using the [audit template](./audits/TEMPLATE.md).

5.  Save the report at `audits/YYYY-MM-DD-<slug>/README.md`, with the metadata
    header filled in. Add supporting artifacts to the
    `audits/YYYY-MM-DD-<slug>/` directory, referenced from the `README.md`.

6.  Prepend a row to the [audit index](./audits/INDEX.md).

7.  Commit your changes, using the format `create: <description>`, where
    `<description>` is a short prose title, written in lowercase, eg.
    `create: payment service architecture review`.

8.  Push the branch and open a pull request as a draft, using the same
    `create: <description>` title.

9.  Write the new pull request number into the report's audit PR header
    field, and commit that change separately: `chore: add pr number to
    architecture audit report`. This edit carries no audit content of its
    own, so it takes `chore:` rather than `create:`.

10.  Mark the pull request ready for review.

11.  Gather feedback and resolve review comments on the pull request.

12.  Squash-merge with the message `update: <description>`. Delete the
     `latest/audit/<slug>` branch.

## Rules

- All artifacts MUST be written in American English.

- Every report MUST be dated.

- Every audit report MUST be expressly scoped to either the whole system or a
  specific part of it.

- If possible, the exact revision of the software that's audited SHOULD be
  specified, eg. `<team>/<repo>@<commit-hash>`.

- An audit report MUST be scoped exclusively to the as-built static structure of
  the system's code and data.

- Security and privacy findings MUST NOT appear in the audit. Record them
  in the [risk register](https://github.com/kieranpotts/risks).

- Auditors SHOULD NOT consult the design docs or assess whether the
  implementation matches the intended architecture.

- Reports SHOULD NOT suggest fixes or alternative designs. Leave code
  changes and pull requests against the audited repositories for follow-up.

- Every finding MUST cite specific files and lines.

- Merged reports MUST NOT be edited. Write a new report to reassess the
  architecture.

- The GitHub issue tracker SHOULD be used only for maintenance work on this
  repository itself. Issues SHOULD NOT be used as part of the audit report
  workflow.

## Tools

### Pre-commit hooks

The [pre-commit](https://pre-commit.com) framework is RECOMMENDED for
local validation. Install it once for your user account.

```bash
pipx install pre-commit
```

Run the following command in each repository where you want to enable checks.

```bash
pre-commit install
```

This installs the `pre-commit` and `commit-msg` hooks. To change which checks
run, edit [the pre-commit configuration](./.pre-commit-config.yaml).

## Contributor license agreement

<!-- Delete this for closed source projects. -->

By opening a pull request to this repository, you accept and agree to the
following terms and conditions:

- You agree that your contribution may be distributed under the terms of the
  [CC0 1.0 Universal license](./LICENSE.txt), effectively releasing it to
  the public domain.

- You certify that your contribution is either created in whole by you and
  you have the right to distribute it under the designated license, or is
  based on a previous work with a compatible license that permits distribution
  and modification under the designated license.

- You understand and agree that your contribution is public and that a record
  of it, including all personal information you submit with it, is maintained
  indefinitely and may be redistributed consistent with the designated license.
