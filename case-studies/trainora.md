# Trainora: Multi-Tenant Training Management SaaS

| | |
|---|---|
| **Type** | Independent SaaS product |
| **Role** | Sole product owner and engineer |
| **Timeline** | Approximately three months of development |
| **Stack** | React, Node.js, PostgreSQL, Anthropic API |
| **Status** | Functionally developed, in early use by two training centers. Broad commercial launch not yet completed. |

## Business Context

Trainora is a multi-tenant SaaS platform designed for training centers. Each center runs its own operation and needs its data kept separate from every other center on the platform.

## Customer or Operational Problem

A single platform has to serve many independent organizations. That makes tenant isolation, access control, and predictable behavior product requirements rather than later technical improvements.

## My Role

I handled the product independently, from definition through deployment-related engineering:

- Product definition and business analysis
- UI/UX
- Solution architecture and technical decisions
- Full-stack engineering
- AI integration
- Testing and security reviews
- Deployment-related engineering

## Technical Approach

- **Full-stack SaaS architecture:** a React client and a Node.js API over PostgreSQL.
- **Tenant isolation:** treated as a core architectural constraint.
- **Authentication and authorization:** enforced on the server.
- **AI integration:** Anthropic API capabilities integrated into the product.
- **Quality:** automated testing used alongside feature development.

A generic illustration of the tenant-scoping pattern is available in [architecture patterns](../architecture/README.md#tenant-scoped-request-flow).

## Engineering Decisions

| Decision | Reasoning | Trade-off |
|---|---|---|
| Design for multiple tenants from the start | Retrofitting isolation into a single-tenant data model is costly and error-prone | More design work before the first feature |
| Relational database | Training operations are made of strongly related records | Schema changes need deliberate migrations |
| AI through an external API | Adds AI capability without operating model infrastructure | Dependency on an external provider, its cost, and its availability |

## Security and Quality Considerations

- Tenant isolation, authentication, and authorization were explicit review areas.
- Security reviews were part of development, not a single step at the end.
- Automated tests support ongoing change by a single engineer.

## Current Status

The platform is functionally developed and has early usage by two training centers. It has not completed a broad commercial launch and is not presented here as a commercially scaled product.

## Engineering Lessons

- Owning product, design, and engineering together shortens decisions, but it needs a deliberate habit of challenging your own assumptions.
- Tenant isolation belongs in the first architecture discussion.
- Early users are most useful when the scope is still small enough to change.

---

[All case studies](../README.md) · [Architecture patterns](../architecture/README.md) · Public-safe summary: no proprietary code, client data, or production system details.
