# Architecture & contracts

## Domain boundaries

The tenancy kernel provides reusable concepts and invariants. It does not own authentication protocols, billing or business-domain behavior.

| Concept | Responsibility |
| --- | --- |
| Tenant | Stable identity, lifecycle state and isolation policy |
| Principal | Reference to an authenticated human or service identity |
| Membership | Association between a principal and a tenant |
| Tenant context | Authorized tenant scope and correlation metadata for an operation |
| Isolation policy | Resource placement and partitioning requirements |
| Tenant configuration | Versioned platform and module settings |

Platform services implement identity integration, authorization, provisioning and operational governance. Business modules consume tenant context and enforce their own resource-level policies.

## Context resolution

```mermaid
sequenceDiagram
    participant C as Client
    participant I as Trusted ingress
    participant T as Tenant resolver
    participant P as Access policy
    participant D as Business domain
    participant S as Tenant-aware storage
    C->>I: Request with credentials and tenant selection
    I->>I: Verify identity
    I->>T: Resolve requested tenant
    T->>P: Check membership and tenant status
    alt Authorized context
        P-->>T: Permit
        T->>D: Authorized tenant context
        D->>D: Authorize operation and resource
        D->>S: Scoped data operation
        S-->>D: Tenant-scoped result
        D-->>C: Response
    else Denied or unresolved
        P-->>I: Reject request
        I-->>C: Access denied
    end
```

A client-supplied tenant identifier is a selection hint, not proof of authorization. Revalidate tenant membership and operation permissions at trusted boundaries. Background jobs and messages require equivalent service identity and tenant-scope checks.

## Tenant lifecycle

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Active: Resources ready
    Provisioning --> ProvisioningFailed: Provisioning failure
    ProvisioningFailed --> Provisioning: Retry
    Active --> Suspended: Access disabled
    Suspended --> Active: Reactivation
    Active --> Offboarding
    Suspended --> Offboarding
    Offboarding --> Retired: Retention obligations satisfied
    Retired --> [*]
```

Provisioning should be resumable and idempotent. Suspension blocks ordinary tenant operations according to policy; recovery and authorized administrative operations require explicit exceptions. Offboarding follows retention, deletion and contractual requirements.

## Isolation contracts

Every tenant-owned resource has an enforceable scope. Database queries, cache keys, file paths, queue messages and job execution must preserve that scope. Infrastructure adapters resolve resource placement from trusted configuration and reject missing or invalid context.

See [design decisions](design-decisions.md) for isolation and verification trade-offs.
