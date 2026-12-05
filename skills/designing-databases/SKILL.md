---
name: designing-databases
description: Designs new databases and changes to existing database schemas, including data models, tables or collections, keys, relationships, constraints, indexes, transactions, concurrency, partitioning, retention, and safe migrations. Use when creating or materially changing persisted data structures, access patterns, integrity rules, or database lifecycle behavior. Do not use for a query-only optimization, routine migration implementation after the design is approved, or broad system architecture whose main decision is service or data-store boundaries.
---

# Designing databases

Design the smallest database model that preserves the required meaning of the data and supports the real workload. Make invariants explicit, ground physical design in access patterns, and plan changes so data remains correct throughout deployment and recovery.

Read [references/database-review.md](references/database-review.md) before finalizing the design. Apply only the sections that affect the database.

## Work with other skills

Use `brainstorming` first when product behavior, users, source of truth, data meaning, or success criteria remain unclear. Resume this workflow after the requirements are confirmed.

Use `designing-system-architecture` first when the work changes service boundaries, ownership of data between independently deployed systems, cross-store consistency, replication topology, regional placement, or another major architectural boundary. Resume this workflow after the architecture is approved.

Use `designing-apis` when the data change supports a new or materially changed external contract. Complete whichever design owns a prerequisite decision first, keep the storage model separate from the consumer contract, and recheck the affected design when one changes constraints on the other.

Apply `applying-technology-standards` when selecting a database, migration tool, database library, or operational tooling. Use `using-the-browser` when investigation or verification requires a browser-based database service or application flow.

After all required architecture, API, and database designs are approved, use `designing-and-planning-code` before changing schemas, migrations, application code, infrastructure, or tests.

## Confirm this skill is needed

Use this workflow for a new database or a material change to persisted data structures, integrity rules, access patterns, transactions, lifecycle behavior, or migration safety.

For a narrow query-performance problem with no intended schema or integrity change, inspect the query and its actual execution plan within `designing-and-planning-code` instead. Do not select a new data store merely because it fits one query better than the established database.

## Track substantial designs

For a substantial database or migration design, copy this checklist and update it while working:

```text
Database design progress:
- [ ] Establish data meaning and requirements
- [ ] Investigate the existing database and consumers
- [ ] Model entities, relationships, and invariants
- [ ] Model access patterns and workload
- [ ] Design the logical and physical schema
- [ ] Design transactions and concurrent behavior
- [ ] Design migration, validation, and rollback
- [ ] Review security, lifecycle, and operations
- [ ] Present the design for approval
```

## Establish requirements

Identify the database's purpose, authoritative data, consumers, critical reads and writes, and business rules. Separate confirmed requirements from assumptions.

Capture the requirements that can change the design:

- data volume, growth, row or document size, write rate, read rate, burst behavior, and concurrency
- latency and throughput targets for critical operations
- consistency, isolation, ordering, uniqueness, and idempotency needs
- retention, archival, deletion, legal hold, residency, and audit requirements
- tenant isolation, authorization boundaries, and sensitive-data classification
- availability, durability, recovery time, and recovery point targets
- deployment constraints, mixed-version windows, maintenance windows, and acceptable downtime

Do not invent precise numbers. Label estimates and explain their basis. Ask the user only when an unresolved requirement materially changes correctness, technology, or migration safety.

## Investigate the existing database

For an existing system:

1. Read all applicable project instructions.
2. Identify the database engine and version, extensions, schema or migration tools, deployment process, and environments.
3. Read schema definitions, migrations, ORM models, generated database code, seed data, and database configuration that affect the change.
4. Trace every application, job, report, event consumer, integration, and operational tool that reads or writes the affected data.
5. Inspect relevant queries, transaction boundaries, constraints, indexes, table sizes, growth, and execution plans when available.
6. Find data-quality exceptions, duplicate representations, nullable legacy fields, manual repair paths, and known migration or performance incidents.
7. Identify compatibility requirements across old and new application versions.

Treat production data as potentially different from declared models. When access is available, design validation queries that measure nulls, duplicates, invalid references, value distributions, cardinality, and rows that would violate the proposed rules. Do not mutate production data during design.

Read official documentation for the exact database and tooling versions whenever behavior depends on data types, constraints, indexes, locking, isolation, partitioning, online schema changes, replication, backups, or service limits.

For a new database, inspect the surrounding domain model, interfaces, expected workload, infrastructure standards, compliance constraints, and team operating capabilities.

## Model meaning before storage

Define the concepts and rules independently of tables, collections, or ORM classes:

- entities or aggregates and their stable identities
- attributes, units, optionality, and valid states
- relationships, cardinality, ownership, and lifecycle dependencies
- authoritative and derived data
- immutable facts, mutable state, history, and audit records
- invariants that must hold across every write path
- boundaries where eventual consistency is acceptable

Use domain terms rather than UI labels or incidental API shapes. Distinguish missing, unknown, not applicable, empty, and zero when the business treats them differently.

Choose identifiers deliberately. State whether each identifier is internal or externally meaningful, how it is generated, whether it can change, and where uniqueness applies. Avoid encoding mutable business meaning into primary keys.

## Design the logical schema

For relational databases:

- Start with a normalized model that stores each fact in one authoritative place.
- Denormalize only for a measured access need, and define how duplicate data stays correct.
- Use foreign keys for relationships that the database can enforce.
- Express required values, uniqueness, valid ranges, and valid combinations with database constraints when the rule is local to the stored data.
- Choose data types that preserve meaning and precision. Define time zone, currency, unit, collation, and case-sensitivity semantics explicitly.
- Model many-to-many relationships with an association table when the relationship has identity, attributes, ordering, or lifecycle.
- Avoid generic entity-attribute-value structures, polymorphic foreign keys, serialized blobs, and overloaded status fields unless a requirement justifies their integrity and query costs.

For document, key-value, wide-column, graph, or time-series databases:

- Design around required atomic operations and dominant access patterns.
- Define aggregate or document boundaries, keys, duplication, ordering, size limits, and update frequency.
- State how references, uniqueness, and cross-record invariants are enforced when the database cannot enforce them directly.
- Bound unbounded arrays, adjacency lists, partitions, and hot keys.

Keep canonical schema rules in one source of truth. Do not define synchronized enums, status transitions, retention values, or tenant rules independently in several layers without an explicit generation or validation mechanism.

## Design access paths and physical storage

List the critical operations before proposing indexes. For each operation, record:

- filters, joins or traversals, sort order, projection, expected result size, and pagination method
- frequency, latency target, consistency need, and whether it runs interactively or in batch
- expected cardinality and value distribution of relevant fields
- write amplification and maintenance cost introduced by its access path

Design the minimum indexes that support the critical workload. Specify column or field order, uniqueness, included data, predicates, expression use, and index type where relevant. Explain which operation each non-constraint index supports. Account for foreign-key lookups and parent deletion or update behavior.

Do not add indexes speculatively. Similar indexes, low-selectivity indexes, and indexes on frequently updated values require evidence that their read benefit exceeds storage and write cost.

Use partitioning, sharding, replicas, materialized views, caches, or specialized stores only when quantified scale, lifecycle, isolation, or availability requirements justify them. Define partition keys, pruning behavior, hot-partition risk, rebalancing, uniqueness limits, retention operations, and failure behavior.

Use actual execution plans and representative data to validate performance-sensitive decisions. Estimates alone do not prove an index or partitioning strategy.

## Design transactions and concurrency

For every multi-step write or read-modify-write flow, define:

- the invariant protected by the transaction
- the transaction boundary and isolation level
- rows, documents, keys, or ranges that may contend
- behavior for concurrent creation, update, deletion, and retries
- how deadlocks, serialization failures, timeouts, and partial external side effects are handled
- whether optimistic version checks, locks, uniqueness constraints, idempotency keys, or append-only records enforce correctness

Prefer database-enforced invariants over check-then-write application logic. Do not assume that a pre-write read prevents concurrent conflicts.

Keep transactions short and exclude network calls or slow user interaction. When one atomic transaction cannot span all affected systems, state the source of truth, intermediate states, retry rules, reconciliation process, and user-visible consistency.

## Design lifecycle, security, and recovery

Define ownership and access at the smallest practical scope. Separate application, migration, reporting, administrative, and human access. Apply least privilege and preserve tenant boundaries in every key access path and maintenance operation.

Identify sensitive fields and specify minimization, encryption, masking, logging restrictions, audit needs, deletion, and backup implications. Do not duplicate sensitive data without a requirement and lifecycle plan.

Define retention and deletion for primary data, derived data, indexes, replicas, exports, audit records, and backups. State how legal holds or immutable records override normal deletion when relevant.

Match backup, replication, point-in-time recovery, and restore testing to the recovery targets. A backup design is incomplete without a restore and verification procedure.

## Design changes to existing databases

Classify each proposed change by risk:

- metadata-only or otherwise fast and compatible
- additive but requiring backfill or index construction
- validating existing data against a new constraint
- destructive, rewriting, blocking, or incompatible with an old application version
- data transformation with ambiguous or lossy mapping

Verify the engine-specific lock, rewrite, transaction, replication, and failure behavior from official documentation. Migration frameworks do not make unsafe database operations safe automatically.

When availability or rolling deployment matters, prefer an expand–migrate–contract sequence:

1. **Expand:** Add backward-compatible structures. Keep old readers and writers working.
2. **Migrate:** Backfill in bounded, restartable batches. Control load, preserve concurrent writes, and record progress.
3. **Validate:** Compare counts, checksums, constraints, samples, and application behavior. Define explicit acceptance thresholds.
4. **Cut over:** Switch reads and writes in observable, reversible stages.
5. **Contract:** Remove old paths and structures only after no supported application version or recovery path depends on them.

Design dual writes only when necessary. Define ordering, failure handling, retries, idempotency, reconciliation, and the authoritative copy. Do not call a migration reversible when rollback would discard writes accepted by the new model.

For each migration stage, specify:

- prerequisites and compatibility with deployed application versions
- expected duration, lock exposure, resource load, and replication impact
- batching, throttling, checkpoints, and restart behavior
- validation before and after the stage
- pause, abort, rollback, and roll-forward procedures
- observability and the person or system responsible for the decision to continue

Delay destructive steps. Isolate irreversible transformations and preserve recovery data for a period justified by the risk and retention rules.

## Compare meaningful options

Develop alternatives only when a consequential choice exists, such as normalization versus controlled duplication, surrogate versus natural identity, synchronous constraints versus asynchronous reconciliation, or one-table versus partitioned storage.

Evaluate options against correctness, query and write behavior, migration safety, operability, security, cost, and reversibility. Recommend the simplest option that meets the requirements. Do not present cosmetic schema variations as separate options.

## Review the design

Read and apply [references/database-review.md](references/database-review.md).

Test the design mentally against:

- duplicate and concurrent requests
- missing, malformed, stale, and out-of-order data
- partial deployment and mixed application versions
- backfill interruption and retry
- lock contention, deadlock, overload, and replication lag
- accidental deletion, corrupt data, failed restore, and operator error
- tenant-boundary and authorization mistakes
- ten times the expected data volume or request rate

Revise the design when the review exposes an unprotected invariant, unsupported access path, unsafe migration stage, or untested recovery assumption.

## Present the database design

Present the design in this order, omitting sections that do not affect the decision:

1. **Summary:** Purpose, scope, recommendation, and why it fits.
2. **Requirements and assumptions:** Data meaning, workload, consistency, lifecycle, recovery, and unresolved inputs.
3. **Current state:** Existing schema, consumers, data quality, workload, and constraints when applicable.
4. **Model:** Entities or aggregates, relationships, ownership, identities, and invariants.
5. **Schema:** Tables or collections, important fields and types, keys, constraints, and controlled duplication. Use concise DDL, schema notation, or a Mermaid ER diagram when it improves precision.
6. **Access and concurrency:** Critical operations, indexes or access paths, transaction boundaries, isolation, contention, and conflict handling.
7. **Lifecycle and operations:** Security, tenancy, retention, deletion, backup, restore, monitoring, and capacity considerations.
8. **Migration:** Ordered stages, compatibility, backfill, validation, cutover, rollback or roll-forward, and destructive cleanup.
9. **Alternatives and trade-offs:** Only consequential options.
10. **Risks and open questions:** Likelihood, impact, mitigation, and decisions that block implementation.
11. **Verification:** Data-quality checks, migration tests, query-plan evidence, load or concurrency tests, and restore validation.

Distinguish facts, estimates, assumptions, and recommendations. Include enough schema detail to make integrity and migration decisions reviewable, but do not turn the design into file-by-file implementation instructions.

End with a short acceptance summary covering the chosen model, protected invariants, critical access paths, migration strategy, accepted trade-offs, and unresolved blockers. Ask the user to approve, revise, or reject the database design.

<HARD-GATE>
Do not create an implementation plan or change schemas, migrations, application code, infrastructure, or production data until the user approves the presented database design. Research, read-only inspection, validation-query design, diagrams, and requested database design documents are allowed before approval.

After approval, ensure every other required specialist design is approved before using `designing-and-planning-code`. If API design or implementation planning reveals a material change to the data model, invariants, migration safety, transaction behavior, or operational design, return to this workflow and obtain approval for the revised database design. </HARD-GATE>
