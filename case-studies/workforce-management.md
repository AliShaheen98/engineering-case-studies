# Workforce Management: Scheduling, Attendance, and Payroll

| | |
|---|---|
| **Type** | Independent client project (EventStaff) |
| **Role** | Customer-facing engineer, from discovery through delivery |
| **Domain** | Catering and event staffing |
| **Stack** | Custom Node.js backend, migrated from Firebase |
| **Status** | Final validation and testing before client delivery |

## Business Context

The client coordinates catering and event staff. Daily operations involve workers, supervisors, and drivers, each with their own schedules, attendance, wages, and operational rules.

## Customer or Operational Problem

The client needed a better way to manage staff scheduling, attendance, daily wages, drivers, and the rules that connect them. These areas depend on each other: a scheduling mistake becomes an attendance problem and then a payroll problem.

## Requirements Discovery

I worked directly with the client to turn day-to-day operational practice into explicit software rules, covering:

- The roles involved and what each one is responsible for
- How shifts are assigned and what counts as a conflict
- How attendance is recorded
- How daily wages are calculated

## My Role

- Direct customer communication
- Requirements discovery and business analysis
- UI/UX
- Architecture and full-stack development
- Testing and acceptance criteria

## Technical Approach

- Business rules expressed in the backend, where they can be enforced and tested
- Scheduling conflict prevention at the point of assignment
- Payroll calculation derived from attendance and wage rules
- API design supporting the client application
- Integration testing across the connected workflows

## Engineering Decisions

**Migrating from Firebase to a custom Node.js backend.** The first implementation was Firebase-based. When the project encountered Firebase service limits, I migrated the core backend scope to a custom Node.js implementation in approximately five days. This was a project-specific decision, not a general limitation of Firebase's ability to support complex business rules.

| Consideration | Firebase-based version | Custom backend |
|---|---|---|
| Speed to a first version | Strong | Slower |
| Project-specific service limits | Limits encountered in this project | Greater control over backend capacity and configuration |
| Operational responsibility | Mostly managed | Owned by the project |

## Security and Quality Considerations

- Payroll and worker information is sensitive, so none of it appears in this case study.
- Acceptance criteria were defined for operational rules, not only for screens.
- Integration testing concentrates on the path from schedule to attendance to pay.

## Current Status

The project is in final validation and testing before client delivery.

## Engineering Lessons

- In operational software, the rules are the product. The interface is how people reach them.
- A managed backend is a reasonable starting point, and moving off it is easier when the migration scope is tightly defined.
- Payroll logic needs concrete worked examples agreed with the client before implementation.

---

[All case studies](../README.md) · [Architecture patterns](../architecture/README.md) · Public-safe summary: no proprietary code, client data, or production system details.
