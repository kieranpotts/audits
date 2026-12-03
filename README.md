# 🔍 Architecture Audits

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for capturing audits of a system's architecture** under
version control.

This repository is the home of architecture audits for [Project Name]. It is a
permanent archive of standalone, point-in-time evaluations of the as-built
system's structural integrity.

An audit evaluates a system's architecture on its own terms, without
cross-referencing the _intended_ architecture captured in the
[design docs](https://github.com/kieranpotts/design). Auditors may have
no prior knowledge of the trade-offs already considered. The objective is to
surface genuinely fresh insights.

An audit report captures prioritized findings on the structural integrity of
the system. It logs code smells and anti-patterns discovered in the code, such
as shallow abstractions, tangled dependencies, single-caller wrappers, leaky
boundaries, and repeated patterns.

Each audit report is a snapshot in time, and so immutable once merged into the
`latest/main` trunk. By comparison, [design docs](https://github.com/kieranpotts/design)
evolve in lock-step with the production system.

An architectural audit is evaluation only. It is not the role of audit reports
to suggest fixes or alternative designs. And security and privacy review is
out-of-scope — that is the subject of the
[risk register](https://github.com/kieranpotts/risks).

> [!NOTE]
> See also [TS-3](https://kieranpotts.com/standards/003),
> a technical standard covering design docs, RFCs, and architecture audits.
> This repository is its reference implementation for architecture audits.

## Ecosystem

This repository is one of six that form a coherent, version-controlled
documentation ecosystem. Each answers a different question about a software
system.

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs) \
  Captures what the system does today, plus proposals being discussed to change
  the requirements.

- [**📐 Design Docs**](https://github.com/kieranpotts/design) \
  Architectural views representing the as-is production system, plus proposals
  to evolve the architecture to meet new requirements.

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) \
  Roadmaps, milestones, and the decomposition of work into independently
  shippable increments.

- [**💬 Requests for Comments (RFC)**](https://github.com/kieranpotts/rfc) \
  An historical record of key design and technical decisions, plus active
  proposals and their discussion threads.

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) (this repository) \
  Point-in-time evaluations of the structural integrity of the code and data,
  which drive refactoring work.

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) \
  Security and privacy risks inherent in the system, and the implementation
  status of mitigation strategies. Plus an archive of past threat modeling
  workshop reports.

In addition, the [**✨ Agent Skills**](https://github.com/kieranpotts/skills)
collection offers composable agentic workflows that operate across all six
repositories.

This separation into dedicated repositories is intended for application software
that spans multiple code repositories, and potentially multiple teams, where the
requirements, decisions, designs, plans, audits, and risks are shared concerns
that sit above any single codebase.

For a standalone code repository – a small utility library, say – it may be
better to fold all documentation into the same repository.

## Contents

- [**Audits**](./audits/) \
  Every audit report, one directory per audit.

  - The [`INDEX`](./audits/INDEX.md) lists every audit merged
    into `latest/main`, newest first.

  - The [`TEMPLATE`](./audits/TEMPLATE.md) is the starting
    point for a new audit.

- [**Contributing**](./CONTRIBUTING.md) \
  Step-by-step instructions for running an audit and landing its report.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) \
  Instructions for agents to run and land audits with a high degree of autonomy.

- [**Documentation**](./docs/) \
  General guidance on how to get the most out of an architecture audit – what
  to record, how to prioritize, and how audits fit into the wider software
  design process.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
