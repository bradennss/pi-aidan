# Architecture review

Use this checklist as a risk-based review, not as a requirement to add every listed mechanism. Read the whole file, then apply the sections that affect the system.

## Contents

- Requirements and simplicity
- Boundaries and interfaces
- Data and consistency
- Capacity and performance
- Reliability and recovery
- Security and privacy
- Operations and delivery
- Cost and sustainability
- Migration and evolution
- Final challenge

## Requirements and simplicity

- The design names the users, business outcomes, critical journeys, scope, and non-goals.
- Architecturally significant requirements are prioritized rather than treated as equally important.
- Quality targets are measurable or clearly labeled as unresolved.
- Estimates state their inputs, arithmetic, expected growth, uncertainty, and source.
- Constraints from the organization, codebase, platform, regulation, schedule, and budget are explicit.
- The architecture has no element, dependency, or abstraction without a requirement that needs it.
- The design explains why one deployable system is insufficient before introducing distributed services.
- Managed capabilities are preferred when they meet requirements and reduce operational work.
- The design remains understandable to the team that will build and operate it.

## Boundaries and interfaces

- The system boundary, external actors, dependencies, trust boundaries, and ownership are visible.
- Boundaries align with business capabilities and independent reasons to change.
- Each element has one clear responsibility and a small interface.
- Communication paths identify protocol, direction, authentication, and important data.
- Synchronous dependencies have explicit deadlines, timeouts, cancellation, and failure behavior.
- Asynchronous flows define delivery semantics, retries, duplicate handling, ordering, poison messages, backpressure, and replay.
- Commands, queries, and events have clear meanings and owners.
- Interfaces define compatibility, versioning, deprecation, and consumer migration.
- Cross-boundary transactions are avoided or have explicit consistency and compensation rules.
- Critical flows do not rely on hidden shared state or undocumented side effects.

## Data and consistency

- Every important dataset has one authoritative owner.
- Storage choices follow access patterns, consistency needs, scale, lifecycle, and operational constraints.
- Schemas, keys, indexes, partitioning, and expected query shapes support critical paths.
- Transaction boundaries and invariants are explicit.
- Replication, caching, derived views, and search indexes define staleness and reconciliation behavior.
- Concurrent writes, lost updates, duplicates, out-of-order events, and partial failure have defined outcomes.
- Retention, archival, deletion, legal hold, residency, and classification requirements are addressed.
- Backups have restore procedures and restore testing.
- Recovery point targets match the backup and replication design.
- Data migrations support validation, restart, rollback, and mixed-version operation where needed.

## Capacity and performance

- The design estimates peak and average traffic, concurrency, payload size, data volume, growth, and background work.
- The workload model distinguishes reads, writes, interactive work, batch work, and burst behavior.
- Latency budgets cover network hops, queues, storage, dependencies, and client-visible percentiles.
- Throughput estimates identify the constrained resources and likely saturation points.
- Scaling units and limits are explicit for compute, storage, partitions, connections, queues, and external services.
- The design includes headroom for failures, deployments, organic growth, and known demand events.
- Caches state their purpose, keys, invalidation, eviction, stampede protection, and behavior when unavailable.
- Quotas, rate limits, admission control, load shedding, and backpressure protect critical work where needed.
- Load tests and benchmarks validate the risky assumptions instead of confirming only nominal behavior.
- Performance mechanisms remain observable in production.

## Reliability and recovery

- User-relevant service-level indicators and objectives exist for critical journeys when reliability drives the design.
- Availability, durability, recovery time, and recovery point targets are internally consistent.
- Every critical dependency has a documented failure mode and user-visible consequence.
- The design handles timeout, overload, dependency failure, network partition, instance loss, zone loss, corrupt data, and operator error as applicable.
- Retries use bounded attempts, backoff, jitter, deadlines, and idempotent operations.
- Circuit breaking, bulkheads, queues, fallbacks, and graceful degradation are used only where they reduce a named risk.
- Redundancy does not share the same hidden failure domain.
- Health checks distinguish process health, readiness, dependency health, and user-visible service health.
- Recovery procedures state who acts, what they observe, and how service and data are verified afterward.
- Failover, restore, and disaster recovery mechanisms are exercised at a frequency justified by risk.
- The architecture supports small, reversible changes and limits blast radius.

## Security and privacy

- Assets, actors, entry points, trust boundaries, sensitive flows, and realistic attacker goals are identified.
- Authentication establishes identity at each boundary where it is required.
- Authorization is deny-by-default, least-privilege, and enforced by the owner of the protected resource.
- Service identities, human identities, tenant boundaries, and administrative access are distinct.
- Secrets have defined creation, storage, access, rotation, and revocation paths.
- Encryption protects sensitive data in transit and at rest, with explicit key ownership when relevant.
- Inputs, uploaded content, outbound requests, and deserialized data are treated as untrusted.
- Abuse controls address enumeration, scraping, fraud, resource exhaustion, and privilege escalation when applicable.
- Audit records cover security-relevant actions and resist unauthorized alteration.
- Logs, traces, analytics, and backups avoid unnecessary sensitive data.
- Supply-chain risk, dependency provenance, artifact integrity, and deployment authorization are addressed.
- Each significant threat has a mitigation, accepted residual risk, or explicit reason it is out of scope.

## Operations and delivery

- Ownership is clear for services, data, infrastructure, alerts, incidents, and cost.
- Build, test, deployment, configuration, and infrastructure changes are automated and reproducible.
- Releases support progressive exposure, health evaluation, pause, and rollback where failure impact warrants it.
- Database and interface changes support the required mixed-version window.
- Metrics, logs, traces, and events answer whether users are succeeding and where failures occur.
- Alerts are actionable, tied to user impact or exhausted safety margins, and have an owner.
- Dashboards cover demand, errors, latency, saturation, dependencies, queues, data freshness, and rollout health as relevant.
- Runbooks cover common failures, recovery, escalation, and verification.
- Maintenance tasks, certificate renewal, key rotation, capacity changes, and dependency upgrades have owners and automation.
- Operational access is controlled, audited, and usable during incidents.
- The design accounts for regional, provider, and third-party service limits.

## Cost and sustainability

- The design identifies dominant fixed and variable cost drivers.
- Cost estimates use expected traffic, storage, transfer, request, and operational labor assumptions.
- Scaling behavior does not create an unexpected cost cliff.
- Data transfer, replication, observability volume, idle capacity, and licensed services are included.
- Cost controls include budgets, attribution, anomaly detection, quotas, retention, and cleanup where relevant.
- Resource sizes and redundancy match business requirements rather than maximum theoretical demand.
- Autoscaling, batching, compression, caching, storage tiers, and lifecycle policies reduce waste when they preserve required behavior.
- The design avoids moving or retaining data without a user or business need.

## Migration and evolution

- The rollout is divided into independently verifiable, reversible stages.
- Old and new paths can coexist safely for the required transition period.
- Data backfill, dual writes, change capture, shadow reads, and reconciliation are used only with explicit correctness checks.
- Cutover criteria use observable evidence rather than elapsed time alone.
- Rollback covers application versions, interfaces, configuration, infrastructure, and data consequences.
- Irreversible steps are isolated, delayed, or protected by a tested recovery path.
- Consumers and operators receive the interfaces and signals they need before cutover.
- The design states which decisions are easy to change and which require stronger evidence now.
- Proposed decisions include conditions that trigger reconsideration.

## Final challenge

Before accepting the architecture, answer these questions:

1. Which requirement forces each distributed boundary, data store, queue, cache, replica, region, or custom platform component?
2. What is the first bottleneck at expected peak load, and what evidence supports that answer?
3. What happens to a critical user journey when each dependency is slow, unavailable, or returns corrupt data?
4. Can the system recover within its targets after data loss, a failed deployment, and operator error?
5. Where can duplicate, stale, missing, or out-of-order data appear, and how is correctness preserved?
6. Which trust boundary carries the highest risk, and which design control reduces it?
7. Can the team deploy, observe, debug, and restore the system with its current skills and staffing?
8. What is the largest cost driver at ten times expected demand?
9. Which assumption would invalidate the recommendation if it proves false, and how will it be tested early?
10. What can be removed while the architecture still meets the prioritized requirements?

Revise the design when an answer exposes an unmitigated high-impact risk or unjustified complexity.
