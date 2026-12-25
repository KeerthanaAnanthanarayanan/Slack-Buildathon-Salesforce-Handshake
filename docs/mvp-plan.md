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

## Build sequence

1. Compare the mock payment and settlement tables manually.
2. Configure a Slack List called Exceptions if available in the demo workspace.
3. Use Workflow Builder with a link-triggered intake form and required fields.
4. If supported, create the List item from workflow answers and post a channel summary. Otherwise create a case manually from the message and document this limitation.
5. Test required-field validation and a synthetic T-101 submission; check duplicates and correct status.
6. Assign an owner, investigate in a thread, record findings and review the resolution. Leave blocked cases open.
7. Demo the full workflow, explicitly distinguishing automated and manual steps.

## Test checklist

- Empty required fields rejected.
- T-101 intake creates one New case or a manual fallback record.
- Duplicate references are checked before logging another case.
- Owner and status can be updated.
- Investigation and outcome are recorded.
- A resolved case retains the documented outcome.
- No money moves, real data is collected, or external financial system is called.

## Fallback

If Lists are unavailable, track owner, status and outcome in the channel thread. If item creation is unavailable, manually create the case from the intake message. Verify workspace plan and permissions; do not claim automation that is unavailable.
