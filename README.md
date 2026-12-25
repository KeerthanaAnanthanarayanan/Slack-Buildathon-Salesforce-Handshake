# Slack Buildathon by Salesforce and Handshake

**Status: In progress** · Keerthana Ananthanarayanan · Salesforce Developer

## Selected challenge: Manage Intake Requests in Slack

### Project: Payment Reconciliation Exceptions

A fictional banking operations demonstration designed to coordinate payment mismatches using Slack. The workflow helps analysts report an exception, assign ownership, investigate it in a shared thread and record a resolution.

No real bank, payment network, Salesforce org or financial data is connected. The demo never transfers money or automatically corrects payments.

## Proposed workflow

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
  H --> I[Record outcome and resolve]
```

**Case lifecycle:** New → Assigned → Investigating → Resolved. Blocked cases remain open for manual follow-up.

## Planned Slack capabilities

| Capability | Purpose |
|---|---|
| Workflow Builder | Standardized exception intake |
| Slack Lists | Central case tracking, status and ownership if available |
| Channels and threads | Triage, investigation and collaboration |
| Forms | Required reference, payment type, exception type, date, urgency and description |
| Manual review | Verify evidence and approve case resolution |

## Current progress

- [x] Define problem, selected topic and architecture
- [x] Set up a demo Slack workspace (as reported by the project owner)
- [x] Document fictional sample data and MVP plan
- [ ] Create and configure exception List (subject to plan and permissions)
- [ ] Build and test Workflow Builder intake
- [ ] Test case assignment, investigation and resolution
- [ ] Record and publish approved demo evidence

## Project documentation

- [MVP architecture and build plan](docs/mvp-plan.md)
- [Fictional payment log](sample-data/payment-log.csv)
- [Fictional settlement report](sample-data/settlement-report.csv)

This is an independent Buildathon portfolio project in development. No official submission, final result or completed automation is claimed. All examples are fictional.
