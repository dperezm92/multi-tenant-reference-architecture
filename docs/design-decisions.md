# Patterns & design decisions

## Architectural choices

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| Domain-independent tenancy kernel | Reusable invariants across business modules | Requires explicit platform integration contracts |
| Trusted context resolution | Prevents arbitrary tenant selection | Adds authorization checks |
| Tenant-scoped resource access | Enforces logical isolation consistently | Requires disciplined infrastructure adapters |
| Configurable resource placement | Supports pool, silo and bridge deployments | Increases provisioning complexity |
| Separate platform and domain policies | Preserves domain ownership | Requires coordinated policy enforcement |

## Isolation and access

Pooled resources require mandatory tenant filters or equivalent enforcement, tenant-aware uniqueness constraints and cross-tenant negative tests. Dedicated resources reduce some shared-resource risks but still require identity, routing and authorization controls.

RBAC can express tenant-level roles; resource-level permissions and contextual policies refine access. Administrative cross-tenant operations must be explicitly authorized, scoped and audited. Never treat a global administrator role as an implicit bypass of all isolation controls.

## Operational patterns

- Use tenant-aware cache namespaces and enforce ownership on cache misses and hits.
- Carry tenant scope and correlation metadata in asynchronous work; authenticate producers and authorize consumers.
- Define quotas, rate limits and workload isolation to mitigate noisy-neighbor effects.
- Keep secrets in protected configuration; avoid exposing them in tenant records or diagnostics.
- Audit lifecycle changes, membership mutations, policy decisions and privileged operations.
- Define tenant-specific export, retention, backup and recovery policies.

## Verification

Recommended checks include cross-tenant access denial, tenant context propagation, membership revocation, suspension, cache isolation, message authorization, provisioning retries and deletion workflows. Validate the selected storage and deployment strategy against the application's threat model.

These are proposed design and verification patterns, not claims of achieved security certification or production scale.

## References

- [AWS SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html)
- [Azure multitenant architecture guidance](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
