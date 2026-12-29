# Slack Buildathon by Salesforce and Handshake

**Status: In progress** · Keerthana Ananthanarayanan · Salesforce Developer

## Selected challenge: Manage Intake Requests in Slack

### Project: Payment Reconciliation Exceptions

A fictional banking operations demonstration designed to coordinate payment mismatches using Slack. The workflow helps analysts report an exception, assign ownership, investigate it in a shared thread and record a resolution.

No real bank, payment network, Salesforce org or financial data is connected. The demo never transfers money or automatically corrects payments.

## Architecture (sandbox build)

```mermaid
flowchart LR
  A[Mock payment log] --> C[Analyst compares records]
  B[Mock settlement report] --> C
  C --> D[Workflow intake form]
  D --> E[Slack List case]
  D --> F[Channel summary]
  E --> G[Triage assigns owner]
  F --> H[Investigate in thread]
  G --> H
  H --> O[Attempt closure]
  O --> P{Owner, outcome, evidence and review present?}
  P -->|Yes| I[Retain resolved case]
  P -->|No| Q[Reopen to Investigating; uncheck Completed]
  Q --> H
  E --> J[Weekday overdue-case scan]
  J --> K{Overdue, unresolved, not escalated?}
  K -->|Yes| L[Manager review alert in reconciliation channel]
  L --> M[Mark case Escalated]
  M --> H
  K -->|No| N[Skip]
```

**Case lifecycle:** New → Assigned → Investigating → Resolved. Blocked cases remain open for manual follow-up.

## Planned Slack capabilities

| Capability | Purpose |
|---|---|
| Workflow Builder | Standardized exception intake |
| Slack Lists | Central case tracking, status and ownership if available |
| Channels and threads | Triage, investigation and collaboration |
| Forms | Required reference, payment type, exception type, date, urgency and description |
| Scheduled Workflow Builder + List filters | Escalate overdue, unresolved cases once to the reconciliation channel; human manager reviews |
| Mandatory Closure Validation (AI decision + native list update) | Reopen incomplete closure attempts; require assignee, outcome, supporting evidence link and checked closure review |
| Manual review | Verify evidence and approve case resolution |

## Current progress

- [x] Define problem, selected topic and architecture
- [x] Set up a demo Slack workspace (as reported by the project owner)
- [x] Document fictional sample data and MVP plan
- [x] Create and configure Exceptions List in the developer sandbox
- [x] Build and test Workflow Builder intake
- [x] Test case assignment, investigation and resolution
- [x] Publish the automatic difference calculation and validate a synthetic ₹900 − ₹870 = ₹30 example
- [x] Publish Automatic Manager Escalation (native list filters and per-item actions)
- [x] Verify scheduled manager escalation: one qualifying synthetic case alerted and marked Escalated; resolved and previously escalated cases skipped
- [x] Publish and test Mandatory Closure Validation: missing outcome, evidence, or review rejected; complete case retained as Resolved
- [ ] Final end-to-end regression
- [ ] Record and publish approved demo evidence

## Project documentation

- [MVP architecture and build plan](docs/mvp-plan.md)
- [Fictional payment log](sample-data/payment-log.csv)
- [Fictional settlement report](sample-data/settlement-report.csv)

This is an independent Buildathon portfolio project in development. No official submission or final result is claimed. Implemented automation is described with its verification status. All examples are fictional.
