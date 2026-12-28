# Agent skills

The following skills are available to support the management of architecture
audit reports via AI agents.

- **[draft-audit](./draft-audit/):** \
  Scaffolds a new, blank audit report. Cuts a `latest/audit/<slug>` branch from
  `latest/main`, prepares a fresh report from the template, and opens a pull
  request in a draft state.

- **[review-audit](./review-audit/):** \
  Checks an audit report has enough substance for review, and takes its pull
  request out of draft.

- **[complete-audit](./complete-audit/):** \
  Checks an audit report and merges it into the `latest/main` trunk.

## Workflow

```mermaid
flowchart LR
  draft["🤖<br/><b>draft-audit</b>"]:::agentic
  write["🧑<br/>audit architecture,<br/>write report"]:::anthropic
  review["🤖<br/><b>review-audit</b>"]:::agentic
  complete["🤖🧑<br/><b>complete-audit</b>"]:::interactive

  draft ==> write
  write ==> review
  review ==> complete

  classDef agentic fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px
  classDef scripted fill:#e2e3e5,stroke:#4b5157,color:#383d41,stroke-width:1px
  classDef interactive fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px,stroke-dasharray:6 3
  classDef anthropic fill:#d4edda,stroke:#155724,color:#155724,stroke-width:2px,stroke-dasharray:6 3
```

The agent skills in this project are focused on the mechanics of managing the
lifecycle of architecture audit reports. For help doing the audit itself —
evaluating the as-built system architecture and writing up the findings in a new
audit report — you may instruct agents to use the
[**audit**](https://github.com/kieranpotts/skills/tree/latest/dev/skills/audit)
skill in my global skills collection.

## Compatibility

These skills are compatible with the [Agent Skills](https://agentskills.io/)
convention. Most agent harnesses support this convention natively, but
workarounds may be required for harnesses that do not.
