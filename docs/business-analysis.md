# Client onboarding: business analysis

## Problem and stakeholders

Incomplete visibility of onboarding tasks can delay action and make it difficult for Customer Success (CS) leads to identify exceptions. OnboardOps is a local prototype for tracking task status and due dates, calculating progress and summarising a workload. It does not measure revenue, customer outcomes or the effect of onboarding on retention.

| Stakeholder | Need | Current support / gap |
|---|---|---|
| Sales | Transfer customer commitments and context to CS. | Proposed handover only; no CRM, deal or handover record. |
| CS specialist | Track steps and deadlines per client. | Client tasks, statuses, due dates and progress; no assignee field. |
| CS / operations lead | Identify backlog and overdue work. | Summary and client overdue views; no historical trend or automated escalation proven. |
| Client | Predictable onboarding and clear next steps. | Indirect benefit is a hypothesis; no client portal or notification. |

## AS-IS: illustrative manual process

This baseline is a proposed scenario for analysis, not an observation of a real company.

```mermaid
flowchart LR
 A[Sales closes deal] --> B[Handover by messages or documents]
 B --> C[CS manually tracks milestones]
 C --> D[Lead requests status updates]
 D --> E[Manual review of overdue work]
```

## TO-BE: proposed process with prototype support

```mermaid
flowchart LR
 A[Sales shares handover - proposed] --> B[CS verifies context - proposed]
 B --> C[Create onboarding tasks - implemented]
 C --> D[Update status and review due dates - implemented]
 D --> E[Review progress and overdue summary - implemented]
 E --> F[Assign follow-up and contact client - proposed]
 E -.-> G[n8n daily report configuration - unverified live]
```

The prototype starts with manual task creation; it does not receive handovers or store owner, deal, handover completeness or escalation information. n8n is an inactive configuration, not a verified live integration.

## Business and functional requirements

| ID | Requirement | Status and evidence |
|---|---|---|
| BR1 | Make client onboarding work visible to CS. | Implemented locally: task and client views; [API](../api.py). |
| BR2 | Surface operational exceptions and workload for review. | Implemented locally: overdue and summary endpoints; [storage logic](../storage.py). |
| BR3 | Give Sales and CS a consistent handover with an owner and commitments. | Proposed; no corresponding data model or integration. |
| FR1 | Create client tasks with title, supported status and optional due date; reject duplicate client/title. | Implemented: `POST /tasks`, [schema](../schemas.py), [tests](../test_api.py). |
| FR2 | Initialise standard tasks without overwriting existing task statuses. | Implemented: `POST /clients/{client}/onboarding`; [tests](../test_api.py). |
| FR3 | View client tasks and progress, change status and delete tasks. | Implemented: client, progress, PATCH and DELETE routes; [tests](../test_api.py), [progress](../onboarding.py). |
| FR4 | Report counts, completion rate and overdue tasks using consistent definitions. | Implemented: summary and overdue routes; [tests](../test_api.py). |
| FR5 | Capture handover owner, commitments and acceptance and alert an assignee. | Proposed, not implemented or tested. |

## User stories and acceptance criteria

1. **As a CS specialist, I want to record a milestone so that work is visible.** Given a new client/title, when I submit a valid task, the API returns 201 and the task appears in the client list; a duplicate returns 409. (FR1)
2. **As a CS specialist, I want a standard onboarding checklist so that I can start consistently.** When I initialise a client, three standard tasks are present; repeating the action preserves an existing completed status. (FR2)
3. **As a CS specialist, I want to update and review progress so that I can see remaining work.** Given three tasks with one completed, the progress endpoint returns 33.33%; updating a missing task returns 404. (FR3)
4. **As an operations lead, I want to see overdue work so that I can prioritise follow-up.** An incomplete task due before today is counted; a completed task or one due today is not. (FR4)
5. **As a CS specialist, I want a complete Sales handover so that I can start with the agreed context.** Proposed acceptance: a handover records client, accountable owner, commitments and acceptance timestamp; CS can review it before onboarding starts. No implementation or test exists. (BR3/FR5)

## KPI definitions and interpretation

The [README](../README.md#operational-metrics) defines all seven implemented measures. The API uses the machine's local date for overdue calculations, not a configurable business timezone. A due date equal to today is not overdue, missing dates are excluded, and completed tasks are excluded regardless of their date. Client progress is completed tasks / client tasks × 100, rounded to two decimals, with 0% for no tasks. The overall completion rate is task-weighted, not an average of client rates. Client counts include only names represented by tasks, and deletion of a client's last task removes it from the client list. A missing date is not proof of an overdue item. No time-to-onboard, SLA, owner, churn or revenue KPI is implemented.

## Example management report — synthetic snapshot

As of 11 December 2026, six invented tasks for two invented clients were loaded into a disposable SQLite database through the existing storage functions. The actual summary and client progress/overdue functions returned the values below. Dates 2020-01-01 and 2099-01-01 intentionally make the fixture stable around the snapshot date; this is an illustration, not customer performance. No baseline or causal conclusion can be inferred.

| Client | Task | Status | Due date |
|---|---|---|---|
| Demo A | Account | completed | 2020-01-01 |
| Demo A | Integration | in_progress | 2020-01-01 |
| Demo A | Review | pending | 2099-01-01 |
| Demo B | Account | completed | — |
| Demo B | Integration | pending | 2020-01-01 |
| Demo B | Review | pending | — |

| Measure | Snapshot |
|---|---:|
| Clients / tasks | 2 / 6 |
| Completed / pending / in progress | 2 / 3 / 1 |
| Completion rate | 33.33% (2 / 6) |
| Overdue incomplete tasks | 2 (one per client) |
| Progress | Demo A 33.33%; Demo B 33.33% |
| Tasks without due date | 2 (manually counted; not an API summary KPI) |

**Exceptions and next actions:** Both integration tasks are overdue; a CS lead could ask the responsible team to investigate their blockers and agree new dates. Two tasks lack deadlines; review whether dates should be assigned. The app itself stores no owner or blocker, so these actions require an external process. The completed Demo A task has a past date but is correctly excluded from overdue.

**Hypotheses to test:** Integration work may need earlier technical input; missing dates may reduce visibility. Neither is established by this small invented snapshot. Collect handover quality, owner, blocker and milestone timestamps before comparing cohorts or proposing an SLA. Proposed actions and measurement are not implemented features.
