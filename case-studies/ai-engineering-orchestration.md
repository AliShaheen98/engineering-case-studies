# AI Engineering Orchestration: Human-Governed Multi-Agent Workflows

| | |
|---|---|
| **Type** | Independent project (AI Company OS) |
| **Role** | Designer and engineer |
| **Focus** | Agent roles, delegation, approvals, execution boundaries |
| **Providers** | Claude Code, Codex CLI |
| **Status** | Under active development |

## Business Context

AI coding agents can speed up software work, but output without ownership, boundaries, or review creates risk. This project explores how to organize specialized agents inside an engineering workflow that a person still controls.

## Problem

Using agents informally raises practical questions:

- Which agent is responsible for which kind of work?
- What context should each agent receive?
- Which actions need a person to approve them?
- How is one project kept separate from another?
- Who is accountable for the result?

## My Role

I design and build the system independently, including the workflow model, agent role definitions, governance rules, and provider integration.

## Proposed Solution

A workflow system built around specialized agents with defined responsibilities, where delegation is explicit and people approve at set points.

```mermaid
flowchart LR
    A[Engineer defines goal] --> B[Task breakdown]
    B --> C{Human approval}
    C -- approved --> D[Specialized agent works within boundaries]
    C -- revise --> B
    D --> E[Tests and checks]
    E --> F{Human review}
    F -- accepted --> G[Change is merged by a person]
    F -- rejected --> D
```

*Conceptual workflow. It illustrates the design intent rather than the internal implementation.*

## Technical Approach

| Area | Design focus |
|---|---|
| Agent roles | Each agent has a defined responsibility |
| Task delegation | Work is assigned explicitly |
| Context management | Agents receive the context relevant to their task |
| Human approvals | A person decides at approval gates |
| Execution boundaries | Limits on what an agent may do |
| Project isolation | Work on one project stays separate from another |
| Providers | Claude Code and Codex CLI integration |

## Current Implementation and Validation

The current workflow is human-directed: I define the task, assign it to the appropriate specialized agent, control handovers, and review the results before the next stage. I use explicit approvals rather than unsupervised execution.

The broader orchestration system is still being developed and validated. The design includes provider adapters, project isolation, context boundaries, and execution monitoring; these are engineering targets, not a claim of fully validated or autonomous production functionality.

## What Is and Is Not Claimed

- The project is under active development. The table above describes its engineering focus and should not be read as a list of finished features.
- Agents do not complete entire engineering projects without human oversight.
- A public, runnable reference implementation is **planned**, not available yet. See the [playbook roadmap](https://github.com/AliShaheen98/engineering-playbook#planned-reference-implementations).

## Engineering Lessons

- Narrow roles are easier to review than one general-purpose agent.
- Approval gates belong before actions that are hard to reverse.
- AI-generated code needs the same review standard as any other code, and a person answers for it.

---

[All case studies](../README.md) · [Architecture patterns](../architecture/README.md) · Public-safe summary: no proprietary code, client data, or production system details.
