# Audit index

List reports merged into `latest/main` by audit date, newest first. Use the
date of the review, even if the report was merged later. Merged reports
stay unchanged.

| Date       | Scope                                                                      | Priority findings                                       |
| ---------- | -------------------------------------------------------------------------- | ------------------------------------------------------- |
| 2026-05-22 | [acme/notification-worker@f4e5d6c](./2026-05-22-acme-notification-worker/) | Queue consumer imports template rendering directly      |
| 2026-03-10 | [acme/payments-service@a1b2c3d](./2026-03-10-acme-payments-service/)       | Retry/idempotency logic tangled into webhook controller |
