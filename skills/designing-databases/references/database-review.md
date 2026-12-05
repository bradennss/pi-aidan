# Database design review

Use this checklist as a risk-based review, not as a requirement to add every listed mechanism. Read the whole file, then apply the sections relevant to the database and change.

## Contents

- Meaning and ownership
- Schema and integrity
- Access paths and performance
- Transactions and concurrency
- Migration and compatibility
- Security and privacy
- Lifecycle and recovery
- Operations and observability
- Final challenge

## Meaning and ownership

- The design identifies the authoritative source for every important fact.
- Entity, field, relationship, state, and event names use domain language with unambiguous meanings.
- Missing, unknown, not applicable, empty, false, and zero remain distinct where the business distinguishes them.
- Identities are stable, and the design states whether each identifier is internal, external, mutable, generated, or scoped.
- Relationship cardinality, ownership, optionality, and deletion behavior are explicit.
- Immutable facts, mutable state, derived values, snapshots, and audit history remain distinct.
- Every invariant has one named enforcement mechanism.
- Duplicate representations have an authoritative copy and a synchronization or reconciliation rule.
- The design avoids storing data without a user, legal, operational, or business need.

## Schema and integrity

- Data types preserve required precision, range, units, time-zone semantics, collation, and case sensitivity.
- Required fields use database-enforced non-null rules when the database can enforce them.
- Primary, candidate, and foreign keys reflect actual identity and relationship rules.
- Uniqueness has the correct tenant, status, time, and null scope.
- Check or equivalent constraints enforce local valid ranges, combinations, and states.
- Referential actions for update and deletion match lifecycle ownership and cannot cause surprising data loss.
- Cycles, polymorphic references, soft deletion, temporal validity, and hierarchical relationships have explicit integrity rules.
- Status fields have defined allowed values and transitions rather than acting as unrelated flags.
- Serialized or unstructured data has a stated validation, versioning, query, and migration strategy.
- Controlled denormalization names the read benefit, write cost, and correction path.
- Generated values, defaults, triggers, and computed fields do not hide conflicting sources of truth.
- Database and application rules cannot silently diverge.

## Access paths and performance

- Every critical query or traversal has a documented shape and expected result size.
- Indexes support named operations rather than hypothetical queries.
- Composite index order follows equality, range, sorting, and engine-specific behavior for the actual query.
- Unique constraints and indexes use the required treatment of nulls, partial populations, expressions, and case folding.
- Foreign-key checks and parent updates or deletes have suitable access paths.
- Similar, redundant, unused, and low-value indexes are avoided.
- Index write amplification, storage, cache pressure, and maintenance costs fit the workload.
- Pagination has deterministic ordering and avoids unbounded offset costs where they matter.
- Full scans, large joins, fan-out, aggregations, and batch jobs have bounded impact on interactive work.
- Query-plan estimates use representative statistics and data distributions.
- Performance-sensitive choices include a plan for actual execution-plan and load validation.
- Partitioning has a pruning-friendly key, bounded partition count, maintenance plan, and solution for global uniqueness where needed.
- Sharding avoids hot keys, supports routing and rebalancing, and defines cross-shard query and transaction behavior.
- Replicas, caches, search indexes, and materialized views define freshness, invalidation, failure, and reconciliation.
- Connection, memory, storage, transaction-log, replication, and service limits have sufficient headroom.

## Transactions and concurrency

- Each transaction protects a named invariant and contains only the work needed to protect it.
- Isolation level matches the anomalies the workflow must prevent.
- Check-then-write flows remain correct under concurrent execution.
- Duplicate requests cannot create duplicate effects beyond the intended semantics.
- Optimistic concurrency checks cannot be bypassed by alternate write paths.
- Locks use a consistent order and keep contention scope and duration bounded.
- Long reads, backfills, and maintenance jobs cannot retain harmful snapshots or locks unnoticed.
- Deadlocks, serialization failures, timeouts, and connection loss have bounded retry behavior.
- Retryable operations are idempotent or use stable idempotency records.
- Transactions do not contain network calls, user think time, or unbounded batch work.
- External side effects define commit ordering, outbox or equivalent delivery, duplicate handling, and reconciliation where needed.
- Eventual consistency has a maximum acceptable staleness and a repair path.

## Migration and compatibility

- The design identifies every reader, writer, job, report, integration, and supported application version affected by the change.
- Real data is checked for values that violate new types, constraints, relationships, or uniqueness rules.
- Engine-specific locking, rewrite, transaction, and replication behavior is verified from official documentation.
- Each stage remains compatible with the application versions that can run during that stage.
- Additive changes precede application dependence on the new structure.
- Backfills are bounded, throttleable, observable, restartable, and safe under concurrent writes.
- Dual-write periods identify the source of truth, ordering, partial failure, retry, and reconciliation rules.
- Validation uses explicit counts, invariants, checksums, samples, query results, or shadow comparisons.
- Cutover criteria depend on observed correctness and health rather than elapsed time alone.
- Rollback states what happens to writes accepted after cutover.
- Roll-forward is defined when rollback cannot preserve data.
- Destructive operations occur only after old consumers and recovery paths no longer depend on the data.
- Irreversible or lossy transformations preserve recovery data for an appropriate period.
- Failed and partially applied stages have documented cleanup and resume behavior.
- Migration load leaves headroom for normal traffic, replication, backup, and incident response.

## Security and privacy

- Application, migration, reporting, administrative, and human identities have separate least-privilege access.
- Authorization and tenant isolation remain enforced across direct lookups, joins, indexes, caches, exports, jobs, and maintenance tools.
- Tenant-controlled identifiers cannot expose another tenant's data through enumeration or key collision.
- Sensitive data is classified and minimized.
- Encryption in transit and at rest meets the actual threat and compliance requirements.
- Highly sensitive field encryption defines keys, rotation, search limitations, and recovery.
- Logs, errors, traces, query history, replicas, exports, test fixtures, and backups avoid unnecessary sensitive data.
- Audit records cover required actions, identify the actor, and resist unauthorized changes.
- Deletion propagates to derived copies and exports according to the stated policy.
- Production data use in development and testing has an approved sanitization or synthetic-data path.

## Lifecycle and recovery

- Retention, archival, deletion, and legal-hold rules apply to primary and derived data.
- Soft deletion has a clear purpose, visibility rule, uniqueness effect, retention limit, and purge process.
- Temporal or historical data defines valid time, system time, correction, and query semantics where relevant.
- Large-scale expiry and deletion avoid unbounded transactions and operational spikes.
- Backup frequency and retention meet the recovery point target.
- Restore procedures meet the recovery time target and include application-level verification.
- Point-in-time recovery, replicas, snapshots, and backups do not share an unrecognized failure domain.
- Restore and disaster-recovery exercises occur at a frequency justified by risk.
- Corruption, accidental deletion, and operator error have detection and recovery paths.
- Schema definitions, migrations, extensions, roles, and required configuration are recoverable with the data.

## Operations and observability

- Ownership is clear for schema, migrations, data quality, performance, backups, restores, security, and incidents.
- Metrics expose demand, latency, errors, saturation, connection use, storage growth, cache behavior, locks, deadlocks, long transactions, replication lag, and backup health as relevant.
- Alerts identify user impact or exhausted safety margins and have an owner and response.
- Slow-query and execution-plan capture protects sensitive values while retaining diagnostic value.
- Data-quality checks detect broken invariants that cannot be enforced synchronously.
- Routine maintenance, statistics, compaction, vacuuming, reindexing, partition creation, and expiry are automated where the engine requires them.
- Capacity forecasts cover data, indexes, transaction logs, temporary space, replicas, backups, and migration headroom.
- Service quotas and engine limits have monitored margins.
- Operators can pause or stop migrations and maintenance work without corrupting progress.
- Runbooks explain validation and recovery for common database failures.
- The design remains understandable and operable by the team responsible for it.

## Final challenge

Before accepting the design, answer these questions:

1. Which stored facts are authoritative, and where could conflicting copies appear?
2. Which invariant would cause the most damage if concurrent writes violated it, and what enforces it?
3. Which critical query first becomes too slow as data grows, and what evidence supports the expected access path?
4. Which write creates the most contention or write amplification at peak load?
5. What real production data could make the migration fail?
6. What happens when the migration stops halfway and restarts while normal writes continue?
7. Can old and new application versions operate safely at every rollout stage?
8. What accepted write cannot survive rollback after cutover, and is roll-forward ready?
9. Can the team restore the database and prove application-level correctness within the recovery target?
10. Where could a tenant or unauthorized actor cross an access boundary?
11. What happens when data volume, write rate, or retention reaches ten times the estimate?
12. What schema element, index, duplicated field, or migration stage can be removed while still meeting the requirements?

Revise the design when an answer exposes an unprotected invariant, unsafe transition, unsupported performance assumption, privacy gap, or untested recovery path.
