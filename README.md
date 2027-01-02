# 🔍 Architecture Audits

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for capturing audits of a system's architecture** under
version control.

An architecture audit examines the code and data structures of [Project Name]
at a specific revision. Each report identifies structural problems, cites the
relevant files and lines, and ranks findings by priority.

It is recommended to review the implementation independently of the
[design docs](https://github.com/kieranpotts/design). This helps reviewers
spot problems that earlier design discussions may have overlooked. Leave
proposed fixes for follow-up work and record security and privacy concerns
in the [risk register](https://github.com/kieranpotts/risks).

Once a report is merged into `latest/main`, it stays unchanged. To reassess
the system, write a new report.

> [!NOTE]
> See also [TS-3](https://kieranpotts.com/standards/003),
> a technical standard covering design docs, RFCs, and architecture audits.
> This repository is its reference implementation for architecture audits.

## Contents

- [**Audits**](./audits/) — Every audit report, one directory per audit.

  - The [`INDEX`](./audits/INDEX.md) lists every audit merged
    into `latest/main`, newest first.

  - The [`TEMPLATE`](./audits/TEMPLATE.md) is the starting
    point for a new audit.

- [**Contributing**](./CONTRIBUTING.md) — Step-by-step instructions for
  running an audit and merging its report.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) — Guidance and
  reusable workflows for coding agents.

- [**Documentation**](./docs/) — General guidance on how to get the most out
  of an architecture audit – what to record, how to prioritize, and how audits
  fit into the wider software design process.

## Ecosystem

Use these eight repositories to answer different questions about the same
system.

- [**💡 Product Ideas**](https://github.com/kieranpotts/ideas) — What should we
  build next, and why?

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs)
  — What does the system do today? What changes have been proposed?

- [**📐 Design Docs**](https://github.com/kieranpotts/design) —
  How is the production system structured, and how do its parts interact?

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) —
  Which tasks depend on each other, and what will ship next?

- [**🔬 Research Reports**](https://github.com/kieranpotts/research) —
  What does the outside evidence say, and how sure are we?

- [**💬 Requests for Comments (RFCs)**](https://github.com/kieranpotts/rfc) —
  Which technical options did the team consider, and why did it choose one?

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) (this
  repository) — What structural problems did reviewers find in the code and
  data?

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) —
  Which security and privacy risks remain, and how are they being managed?

The [**✨ Agent Skills**](https://github.com/kieranpotts/skills) collection
helps automate workflows across these repositories.

Separate repositories are useful when several teams or codebases share the
same documentation. For a standalone project, such as a small library, you
can keep the documentation alongside the code.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
