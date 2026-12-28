# Architecture and MVP plan

## Goal

Coordinate payment reconciliation exceptions inside Slack. A mismatch becomes an intake case that can be assigned, investigated and resolved with an audit-friendly thread and case outcome.

## Sample data

The two CSV files contain fictional references only. T-100 appears in both reports with matching amounts. T-101 appears only in the mock payment log, creating a missing-settlement exception for manual investigation.

## Exception List schema

| Field | Use |
|---|---|
| Reference | Unique fictional transaction reference |
| Exception type | Mismatch classification |
| Payment type | Fictional payment category |
| Date | Transaction date |
| Urgency | Triage priority |
| Reporter | Intake reporter |
| Description | Observed mismatch |
| Owner | Assigned investigator |
| Status | New, Assigned, Investigating, Resolved |
| Outcome | Findings and next action |
| Due Date | SLA target date for escalation (calendar date) |
| Escalation status | Not required, Review required, or Escalated |

## Build sequence

1. Compare the mock payment and settlement tables manually.
2. Configure a Slack List called Exceptions if available in the demo workspace.
3. Use Workflow Builder with a link-triggered intake form and required fields.
4. If supported, create the List item from workflow answers and post a channel summary. Otherwise create a case manually from the message and document this limitation.
5. Test required-field validation and a synthetic T-101 submission; check duplicates and correct status.
6. Assign an owner, investigate in a thread, record findings and review the resolution. Leave blocked cases open.
7. Demo the full workflow, explicitly distinguishing automated and manual steps.

## Optional enhancement: automatic manager escalation

A separate **Automatic Manager Escalation** workflow is published in the fictional developer sandbox. It does not modify the existing intake/routing workflow or resolve cases automatically.

```mermaid
flowchart TD
  A[Weekday schedule] --> B[Select matching Exceptions rows]
  B --> C{Due date before today AND status not Resolved AND escalation status not Escalated}
  C -->|No| D[Skip]
  C -->|Yes| E[Repeat for each eligible row]
  E --> F[Post manager-review alert to reconciliation channel]
  F --> G[Update current row: Escalation status = Escalated]
  G --> H[Manager reviews with owner; record next action]
  H --> I[Human verifies evidence before closure]
```

- Schedule: Monday–Friday, 11:37 UTC (17:07 IST); due dates strictly earlier than today, not due-today items. Missing dates are excluded by the date filter.
- Eligibility: status does not contain Resolved; escalation status does not contain Escalated. The approved destination is `#all-payment-reconciliation`.
- Alert contains the fictional case reference, assignee, urgency, due date, and link to the case. The per-item write-back targets the selected record ID and changes only Escalation status.
- The Escalated marker suppresses repeats on later scans. Notification and write-back are separate steps: if posting succeeds but write-back fails, a later run may duplicate the alert. Review workflow activity for failures. The native selection step caps each scan at 50 matching items.
- A manager must review and document next actions; the automation neither reassigns ownership nor transfers/corrects payments.
- Acceptance test, 28 Dec 2026: before the run, the native filter preview returned 1 of 24 rows. The scheduled execution at 11:37 UTC posted exactly one alert for fictional `ESC-QA-001` (overdue, Investigating, Review required) and updated it to Escalated while retaining its Investigating status. `ESC-QA-002` (Resolved) and `ESC-QA-003` (already Escalated) remained unchanged and received no new alerts. The repeat iteration shows Completed with no errors; a post-run filter preview returned zero matching rows, verifying the duplicate guard without waiting for another scheduled execution.

## Test checklist

- Empty required fields rejected.
- T-101 intake creates one New case or a manual fallback record.
- Duplicate references are checked before logging another case.
- Owner and status can be updated.
- Investigation and outcome are recorded.
- A resolved case retains the documented outcome.
- Manager escalation posts one alert for an overdue, unresolved, not-yet-escalated case and marks it Escalated.
- Resolved, already Escalated, due-today, future-date and missing-due-date cases are not alerted.
- Repeated scans skip already Escalated records; human review remains required.
- No money moves, real data is collected, or external financial system is called.

## Fallback

If Lists are unavailable, track owner, status and outcome in the channel thread. If item creation is unavailable, manually create the case from the intake message. Verify workspace plan and permissions; do not claim automation that is unavailable.
