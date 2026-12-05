---
name: designing-system-architecture
description: Designs complex software systems and major architectural changes, including service boundaries, data flows, APIs, scaling, reliability, security, deployment, and migration. Use for greenfield platforms, distributed systems, major subsystem redesigns, cross-cutting architecture decisions, or requests for a system design or architecture document. Do not use for routine features or local code changes whose design fits within one module.
---

# Designing system architecture

Design the smallest architecture that satisfies the system's real requirements. Ground decisions in evidence, make trade-offs explicit, and obtain approval before implementation planning begins.

Read [references/architecture-review.md](references/architecture-review.md) before finalizing the design. Apply only the sections relevant to the system.

## Work with other skills

Use `brainstorming` first when product intent, users, outcomes, scope, or constraints remain unclear. Resume this workflow after the requirements are confirmed.

Apply `applying-technology-standards` when selecting or evaluating technologies. Use `using-the-browser` when investigation requires rendered pages, interactive systems, or browser-only evidence.

Keep architecture decisions at the level of system boundaries, ownership, communication, quality attributes, deployment, and migration. After architecture approval:

- use `designing-apis` for detailed new or materially changed external contracts
- use `designing-databases` for detailed new or materially changed persisted models and migrations
- use `designing-and-planning-code` after all required specialist designs are approved

When API and database decisions constrain each other, complete the prerequisite design first, then check the other design against it. Return to this workflow only when a specialist design requires a material architecture change.

## Confirm this skill is needed

Use this workflow when the work changes system boundaries, deployable units, ownership of data, communication patterns, infrastructure topology, or critical quality attributes.

For a routine feature, bug fix, or refactor contained within the existing architecture, use `designing-and-planning-code` instead.

If the work requires only an external contract or persisted-data design within established boundaries, use `designing-apis` or `designing-databases` directly.

## Track the design

For a substantial design, copy this checklist and update it while working:

```text
Architecture progress:
- [ ] Establish context and requirements
- [ ] Investigate the existing environment
- [ ] Quantify load and quality targets
- [ ] Model boundaries and data
- [ ] Compare viable options
- [ ] Design the recommended architecture
- [ ] Review risks and operability
- [ ] Present the design for approval
```

## Establish context and requirements

Identify the system's purpose, users, external actors, business-critical journeys, scope, and non-goals. Separate confirmed requirements from assumptions.

Find the architecturally significant requirements: the few functional and quality requirements that materially shape the design. Make vague goals measurable where the available evidence supports it. Relevant measures can include:

- traffic, concurrency, data volume, growth, and workload shape
- latency, throughput, availability, durability, recovery time, and recovery point targets
- consistency, ordering, freshness, retention, residency, and privacy needs
- release frequency, team ownership, operational maturity, delivery deadlines, and budget

Do not invent precise targets. Label estimates, show their basis, and ask the user only when an unresolved target changes the architecture materially.

## Investigate the environment

For an existing system:

1. Read all applicable project instructions.
2. Trace current entry points, modules, deployable units, data stores, interfaces, events, dependencies, infrastructure, and operational tooling.
3. Identify ownership boundaries, shared state, coupling, bottlenecks, failure history when available, and constraints that the new design must preserve.
4. Search for existing architecture decisions and conventions before proposing replacements.

For a greenfield system, establish the organizational environment, existing platforms, approved services, team skills, compliance constraints, and integration boundaries.

Read official documentation for every technology, service, protocol, or platform whose behavior, compatibility, limits, or cost affects the design.

## Model the problem before choosing technology

Define:

- the system boundary and external actors
- core domain capabilities and ownership boundaries
- authoritative sources of data
- primary commands, queries, events, and end-to-end flows
- trust boundaries and sensitive data paths
- synchronous and asynchronous interactions
- failure domains and deployment boundaries

Use domain boundaries rather than technical layers to divide responsibilities. Keep data ownership explicit. Avoid shared databases across independently deployed services unless the design explains why the coupling is acceptable.

Use only diagrams that improve understanding:

- a system context diagram for users and external systems
- a container diagram for major applications, services, workers, and data stores
- a dynamic or sequence diagram for a critical runtime flow
- a deployment diagram when topology, regions, networks, or failover matter

Prefer Mermaid unless the project already uses another diagram format. State each element's responsibility and label important protocols or data flows. Do not create component or code-level diagrams unless they resolve a real design question.

## Compare viable options

Develop two or three credible architecture options when a meaningful choice exists. Do not list cosmetic variations.

Evaluate each option against the prioritized requirements and constraints. Include:

- complexity and delivery risk
- consistency and failure behavior
- scalability and performance
- security and compliance
- operability and observability
- team ownership and cognitive load
- migration and reversibility
- expected cost and major cost drivers

Recommend one option. Explain why its benefits justify its costs and why the rejected options are weaker for this context.

Default to the simplest architecture that can meet measured needs. A modular monolith, one primary data store, synchronous calls, and managed services are preferred starting points when they satisfy the requirements. Introduce services, queues, caches, replicas, multiple data stores, multi-region operation, or custom infrastructure only when a stated requirement justifies their complexity.

## Design the recommended architecture

Specify enough detail for implementation planning without turning the architecture into file-by-file code instructions.

Cover the relevant areas:

- **Responsibilities and boundaries:** Major elements, their owners, and what each hides behind its interface.
- **Interfaces and flows:** API or event contracts, critical paths, timeouts, retries, idempotency, ordering, backpressure, and compatibility rules.
- **Data:** Ownership, schema boundaries, access patterns, consistency, transactions, indexing, lifecycle, retention, backup, restore, and deletion.
- **Capacity:** A simple demand model, expected bottlenecks, scaling units, headroom, quotas, and how load tests validate assumptions.
- **Reliability:** Dependencies, failure modes, degradation, redundancy, recovery, and measurable service-level objectives when warranted.
- **Security:** Trust boundaries, identity, authorization, secrets, encryption, data classification, abuse cases, auditability, and threat mitigations.
- **Operations:** Deployment, configuration, observability, alerting, runbooks, maintenance, safe changes, rollback, and incident response.
- **Migration:** Incremental rollout, coexistence, data movement, validation, cutover, rollback, and removal of the old path.
- **Cost and sustainability:** Dominant cost drivers, utilization, scaling behavior, and choices that avoid waste.

Keep technology choices in one decision table so related constraints, rationale, and consequences remain synchronized.

Record each consequential or hard-to-reverse choice as a proposed architecture decision with its context, decision, alternatives, consequences, confidence, and conditions that should trigger reconsideration. Do not create ADR files unless the user asks for them or the project already requires them as part of the requested design.

## Review and refine

Review the design against `references/architecture-review.md`.

For each important failure scenario, trace what happens from the user's perspective through dependencies, state changes, retries, recovery, and operator action. Revise the design when the review finds an unhandled high-impact risk.

Check that:

- every major element exists because a requirement needs it
- every critical quality target has a design mechanism and a verification method
- state ownership and consistency rules are unambiguous
- security controls address identified threats rather than generic concerns
- normal operation, degraded operation, deployment, and recovery are observable
- migration and rollback are realistic
- assumptions, open questions, and residual risks are visible

## Present the architecture

Present the design in this order:

1. **Executive summary:** The recommendation, scope, and reasons it fits.
2. **Requirements and assumptions:** Prioritized drivers, constraints, estimates, and non-goals.
3. **Architecture:** Diagrams, boundaries, responsibilities, data ownership, and critical flows.
4. **Key decisions:** The decision table and significant trade-offs.
5. **Quality attributes:** Capacity, reliability, security, performance, operations, cost, and other relevant review findings.
6. **Delivery:** Migration or rollout stages, validation, rollback, and operational readiness.
7. **Risks and open questions:** Likelihood, impact, mitigation, owner when known, and the decisions still required.

Match depth to the decision. Omit sections that do not affect the system. Distinguish facts, estimates, assumptions, and recommendations.

End with a short architecture acceptance summary:

- the chosen architecture and boundaries
- the requirements it satisfies
- the important trade-offs accepted
- the unresolved decisions that block implementation
- the evidence needed to validate risky assumptions

Ask the user to approve, revise, or reject the architecture.

<HARD-GATE>
Do not create an implementation plan or change executable project files until the user approves the presented architecture. Research, diagrams, calculations, prototypes that do not alter the project, and document drafting requested by the user are allowed before approval.

After approval, complete any required `designing-apis` or `designing-databases` workflow before using `designing-and-planning-code`. If a specialist design or implementation plan exposes a material architecture change, return to this workflow and obtain approval for the revised architecture. </HARD-GATE>
