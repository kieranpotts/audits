Briefly describe the audit — the target codebase(s) reviewed and the scope of
the report (the whole system or a specific part of it).

- Audit report: `audits/YYYY-MM-DD-<slug>/README.md` (REQUIRED)
- Target codebase revision, eg. `<team>/<repo>@<commit-hash>`: (RECOMMENDED)

> [!IMPORTANT]
> Use the PR comments for review feedback. The GitHub issue tracker is not
> part of the audit workflow — keep discussion here on the pull request.

----

## Checklist

### Open a draft PR

- [ ] The branch is named `latest/audit/<slug>`.
- [ ] The report is saved at `audits/YYYY-MM-DD-<slug>/README.md`, with the
      metadata header filled in.
- [ ] Supporting artifacts live under `audits/YYYY-MM-DD-<slug>/` and are
      referenced from the report's `README.md`.
- [ ] The new row in `audits/INDEX.md` lists the top findings.
- [ ] The report is written in American English.
- [ ] The report is dated and expressly scoped to the whole system or a
      specific part of it.
- [ ] Every finding cites specific files and lines. Vague findings like
      "the API schema is inconsistent" are removed.
- [ ] Findings are limited to the as-built static structure of the code and
      data. The report excludes security and privacy findings and
      comparisons with the intended design.
- [ ] The report is evaluation only — no suggested fixes, alternative
      designs, or code/PR changes against the audited repositories.

### Prepare for review

- [ ] The report header includes the PR number.
- [ ] No generic template text or unfilled placeholders remain.
- [ ] The PR title follows `create: <description>` — a short prose title,
      written in lowercase, eg. `create: payment service architecture review`.

### Merge the PR

- [ ] Review feedback is resolved.
- [ ] The PR is set to squash-merge with the commit message `update: <description>`.

### After merging

- Delete the `latest/audit/*` branch.

> [!IMPORTANT]
> Audit reports on `latest/main` are immutable snapshots in time, not living
> documentation. Do NOT edit a merged report — file a new audit instead.
