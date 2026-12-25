# Architecture Patterns

Generic patterns that relate to the case studies in this repository. The diagrams are illustrative. They do not show the internal architecture of any client, employer, or production system.

## Contents

- [Tenant-scoped request flow](#tenant-scoped-request-flow)
- [Rules in the service layer](#rules-in-the-service-layer)
- [Human approval gate for AI-assisted work](#human-approval-gate-for-ai-assisted-work)
- [Mobile client with a stable API contract](#mobile-client-with-a-stable-api-contract)

---

## Tenant-Scoped Request Flow

```mermaid
flowchart LR
    U[User] --> A[Authenticate]
    A --> T[Resolve tenant from identity]
    T --> P[Check permission]
    P --> Q[Query with tenant scope]
    Q --> D[(Shared database)]
```

**Use when** several organizations share one platform and must not see each other's data.

| Practice | Why |
|---|---|
| Resolve the tenant from the authenticated identity | A tenant ID sent by the client can be changed by the client |
| Apply the tenant filter in one shared place | A filter written by hand in every query will eventually be forgotten |
| Test access across tenants explicitly | Isolation failures are silent without a dedicated test |

**Related:** [Trainora](../case-studies/trainora.md)

---

## Rules in the Service Layer

```mermaid
flowchart TB
    W[Web client] --> API[API]
    M[Mobile client] --> API
    API --> S[Service layer: business rules]
    S --> R[Data access]
    R --> D[(Database)]
```

**Use when** rules such as scheduling conflicts or pay calculation must behave the same way everywhere.

| Practice | Why |
|---|---|
| Keep rules out of controllers and screens | One rule, one implementation, one set of tests |
| Validate in the client for convenience and in the service for correctness | Client checks can be bypassed |
| Write rule tests from examples agreed with the customer | The examples become shared acceptance criteria |

**Related:** [Workforce management](../case-studies/workforce-management.md)

---

## Human Approval Gate for AI-Assisted Work

```mermaid
sequenceDiagram
    participant E as Engineer
    participant O as Orchestrator
    participant A as Agent
    E->>O: Goal and constraints
    O->>E: Proposed plan
    E->>O: Approve or revise
    O->>A: Scoped task and context
    A->>O: Proposed change
    O->>E: Change with test results
    E->>O: Accept or reject
```

**Use when** AI agents contribute to work that reaches a shared codebase.

| Practice | Why |
|---|---|
| Approve the plan before execution | Correcting direction is cheaper than correcting output |
| Give agents scoped context and permissions | Limits the effect of a mistake |
| Keep the merge decision with a person | Accountability cannot be delegated to a tool |

**Related:** [AI engineering orchestration](../case-studies/ai-engineering-orchestration.md)

---

## Mobile Client with a Stable API Contract

```mermaid
flowchart LR
    UI[UI] --> ST[State management]
    ST --> UC[Use cases]
    UC --> RI[Repository interface]
    RI --> API[Remote API]
    RI --> C[(Local cache)]
```

**Use when** a mobile team and a backend team deliver in parallel.

| Practice | Why |
|---|---|
| Agree on the API contract before implementation | Both teams can work without waiting |
| Hide data sources behind a repository interface | The UI does not change when an endpoint does |
| Model failure states deliberately | Mobile networks fail often and users notice |

**Related:** [Enterprise telecommunications](../case-studies/telecommunications.md)

---

[Back to case studies](../README.md)
