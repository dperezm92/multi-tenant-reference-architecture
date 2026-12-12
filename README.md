# Multi-Tenant Reference Architecture

**A domain-agnostic architecture for secure, configurable and extensible SaaS platforms.**

![Architecture](https://img.shields.io/badge/Architecture-Reference%20Design-334155?style=flat-square)
![SaaS](https://img.shields.io/badge/SaaS-Multi--Tenancy-0F766E?style=flat-square)
![Domain Modeling](https://img.shields.io/badge/Engineering-Domain%20Modeling-2563EB?style=flat-square)
![Security](https://img.shields.io/badge/Security-Tenant%20Isolation-475569?style=flat-square)

## Overview

A reference design for building multi-tenant applications without coupling tenancy to a particular programming language, business domain or infrastructure provider.

The architecture separates a reusable tenancy kernel from platform services and business domains. Tenant identity, context resolution and isolation contracts provide a common foundation for independently evolving modules.

> Documentation-only engineering case study. This is a reference architecture and pattern catalog, not a deployed SaaS platform or a security certification.

## Architecture

```mermaid
flowchart TD
    A["Users, APIs and background workloads"] --> B["Trusted ingress and identity verification"]
    B --> C["Tenant context resolution"]
    C --> D["Membership and access policy"]
    D -->|Denied| X["Reject request"]
    subgraph Kernel["Multi-Tenant Kernel"]
        T["Tenant registry and lifecycle"]
        M["Membership and tenant identity"]
        R["Context and isolation contracts"]
    end
    T --> C
    M --> D
    R --> C
    D -->|Authorized| Z["Authorized tenant context"]
    Z --> P["Platform services"]
    Z --> E["Business domains"]
    P --> I["Tenant-aware infrastructure adapters"]
    E --> I
    R --> I
    I --> S["Partitioned data, cache and messaging"]
    P --> O["Audit and observability"]
    E --> O
```

| Layer | Responsibility |
| --- | --- |
| Multi-Tenant Kernel | Tenant identity, membership, lifecycle invariants and context contracts. |
| Platform services | Identity integration, policy enforcement, provisioning, configuration and audit. |
| Business domains | Domain-specific entities, operations and authorization rules. |
| Infrastructure adapters | Enforce tenant-aware storage, messaging, caching and resource placement. |

## Engineering focus

- **Tenant context:** resolve an authenticated, authorized tenant for each operation.
- **Isolation by design:** enforce separation across data, caches, queues, files and background work.
- **Domain independence:** keep tenancy concerns independent from business entities.
- **Access governance:** combine membership, roles, permissions and resource-level policies.
- **Lifecycle management:** coordinate onboarding, activation, suspension and offboarding.
- **Deployment flexibility:** support pooled, siloed and hybrid isolation strategies through explicit policies.

## Isolation strategies

| Pattern | Description | Typical trade-off |
| --- | --- | --- |
| Pool | Multiple tenants share infrastructure with enforced logical partitioning. | Efficiency versus isolation complexity. |
| Silo | Dedicated resources for each tenant. | Stronger resource separation versus cost and operational overhead. |
| Bridge | Combine pooled and dedicated resources by tenant or workload. | Flexibility versus provisioning complexity. |

Isolation is a system-wide security property, not merely a database column or deployment topology.

## Technology positioning

The architecture is language- and provider-agnostic. Relational and document databases, distributed caches, message brokers and external identity providers are implementation options. C# / .NET, Node.js and TypeScript are compatible engineering environments rather than architectural requirements.

## Example use case

An authenticated user belongs to multiple organizations and selects one workspace. The platform verifies membership, resolves the authorized tenant context and evaluates permissions. Domain operations, data access and asynchronous messages carry the resolved tenant scope. Switching workspaces requires a new authorization decision; it does not reuse an unchecked tenant identifier.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture & contracts](docs/architecture.md) | Kernel, platform boundaries, domain model and tenant context lifecycle. |
| [Patterns & design decisions](docs/design-decisions.md) | Isolation strategies, access control, provisioning and engineering trade-offs. |

## References

- [AWS SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html)
- [Microsoft Azure — Multitenant architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Related portfolio studies

[Browse the engineering knowledge base and related architecture studies](https://github.com/dperezm92/agentic-engineering-knowledge-base).

---

*Software Architecture · SaaS Engineering · Multi-Tenancy · Domain Modeling*
