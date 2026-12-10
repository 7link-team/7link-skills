# High-Impact Failure Patterns

At checklist time, record applicability, reason, minimum check, and evidence for A1–A8. Test applicable irreversible risks individually. Where verification is blocked, record the impact on acceptance. Use the project's actual contract.

| Signal | Minimum observation |
| --- | --- |
| `A1` Draft, offline work, or staged submission | Reconcile records after submission. Verify persistence and cleanup ordering, interruption, recovery, concurrent changes, and the absence of loss or duplication |
| `A2` Uploads, rich content, or batch operations | Use realistically sized fixtures for per-item and aggregate limits, feedback, interrupted transfer, partial success, and retry. Confirm persisted rows or files |
| `A3` Approval or multistep state machine | Exit and reenter from key steps. Check displayed and stored state, repeated actions, refused illegal transitions, rollback, concurrent changes, and final state |
| `A4` Role or data isolation | Review service-side protections across primary and secondary paths and verify state after permitted denial or identity switching. [API and defensive security](api-security.md) |
| `A5` Money, allocation, tax, discounts, exchange rates, refunds, or unit conversion | Verify precision, rounding order and direction, remainders, rate timing, and cumulative limits using independent totals and reconciliation |
| `A6` Retryable writes, messages, or callbacks | Repeat the same business action and retry after an ambiguous result. Check key scope and lifetime, contract responses, and side-effect counts. Include duplicate delivery and job reruns where relevant |
| `A7` Older records, changed schemas or rules, or mixed versions | Create records in the old format and check reading, editing, deletion, and export. Include missing fields, old and new enums, older clients, and writes during rollout |
| `A8` Schedules, queues, jobs, or multiple workers | Verify partial failure, restarts, duplicate or late work, dependency ordering, backlog and throttling, timing boundaries, failure alerts, and recovery |

Recoverable scenarios include returning to or cancelling a form, defaults, layout and localization, account lifecycle, list filtering and paging, import feedback, field selection, and redaction. Raise the review scope when the flow can lose substantial work, disclose data, or corrupt stored records.
