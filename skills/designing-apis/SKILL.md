---
name: designing-apis
description: Designs new and materially changed external REST, WebSocket, and Server-Sent Events APIs, including contracts, resources, messages, errors, pagination, authentication, authorization, rate limits, retries, streaming behavior, compatibility, and versioning. Use when defining or reviewing a public or partner-facing API before implementation. Do not use for routine endpoint implementation, internal module interfaces, or broad system architecture whose main decision is service boundaries.
---

# Designing APIs

Design the smallest external API that is clear to consumers, faithful to protocol semantics, safe to operate, and able to evolve without surprising existing clients.

Read [references/api-review.md](references/api-review.md) before finalizing the design. Apply only the sections relevant to the API and chosen protocols.

## Work with other skills

Use `brainstorming` first when consumers, use cases, business behavior, scope, or success criteria remain unclear. Resume this workflow after the requirements are confirmed.

Use `designing-system-architecture` first when the work changes service boundaries, data ownership, communication topology, deployment units, or major reliability and scaling decisions. Resume this workflow after the architecture is approved.

Use `designing-databases` when the API requires new or materially changed persisted data, invariants, access patterns, or migrations. Complete whichever design owns a prerequisite decision first, keep the consumer contract separate from the storage schema, and recheck the affected design when one changes constraints on the other.

Apply `applying-technology-standards` when selecting API frameworks, contract formats, generators, authentication components, gateways, or other tooling. Use `using-the-browser` when investigation or verification requires browser behavior.

After all required architecture, API, and database designs are approved, use `designing-and-planning-code` before changing specifications, generated code, handlers, clients, schemas, infrastructure, or tests.

## Confirm this skill is needed

Use this workflow for a new external API or a contract change that affects consumers, including new resources, operations, message types, stream behavior, errors, authorization rules, limits, or compatibility guarantees.

For a routine implementation that follows an approved contract, use `designing-and-planning-code` instead. For an internal function, class, or module interface, design it within the code-planning workflow.

## Track substantial designs

For a substantial API, copy this checklist and update it while working:

```text
API design progress:
- [ ] Establish consumers, use cases, and constraints
- [ ] Investigate the existing system and API surface
- [ ] Choose the interaction protocol
- [ ] Model resources, operations, and messages
- [ ] Define security and abuse controls
- [ ] Define failures, retries, limits, and recovery
- [ ] Define compatibility and lifecycle rules
- [ ] Produce contract artifacts and examples
- [ ] Review the complete consumer experience
- [ ] Present the design for approval
```

## Establish requirements

Identify the API provider, intended consumers, trust relationship, and business capabilities exposed. Separate confirmed requirements from assumptions.

Capture the requirements that can change the contract:

- consumer platforms, languages, network environments, and operational maturity
- primary journeys and the minimum operations each journey needs
- data ownership, freshness, consistency, ordering, and concurrency expectations
- request rate, connection count, event rate, payload size, bursts, and growth
- latency, availability, replay, and recovery expectations
- authentication, authorization, tenancy, privacy, audit, and compliance constraints
- client retry behavior, offline periods, reconnect patterns, and expected timeouts
- compatibility window, release cadence, deprecation policy, and supported client versions

Do not invent precise targets. Label estimates and ask the user only when an unresolved requirement materially changes protocol choice, correctness, security, or compatibility.

Define non-goals. Do not expose internal workflows, database structure, or administrative capabilities merely because they already exist.

## Investigate the existing environment

For an existing system:

1. Read all applicable project instructions and API standards.
2. Find the current specifications, routes, handlers, schemas, generated clients, middleware, gateways, authentication, authorization, limits, and tests.
3. Trace consumers and integrations, including undocumented behavior they may rely on.
4. Identify naming, envelope, pagination, error, versioning, and deprecation conventions already in use.
5. Check deployment topology, proxy and load-balancer behavior, connection limits, timeouts, buffering, and observability that affect streaming protocols.
6. Identify mixed-version operation and rollout constraints.

Read official documentation for the protocol, specification version, framework, gateway, proxy, identity provider, and code generator whose behavior affects the design. Verify browser and intermediary restrictions rather than assuming all clients behave alike.

For a greenfield API, inspect the surrounding domain, organization-wide standards, identity platform, infrastructure constraints, and the capabilities of likely consumers.

## Choose the interaction protocol

Choose from the interaction shape, not from fashion:

- Use REST over HTTP for resource-oriented request and response operations, cacheable reads, broad tooling compatibility, and independent calls.
- Use SSE when the server sends an ordered stream to clients over HTTP and clients can send commands through ordinary HTTP requests.
- Use WebSocket when one connection genuinely needs frequent, low-latency messages in both directions.
- Combine protocols only when each has a clear responsibility. Keep shared identity, authorization, schemas, and lifecycle concepts consistent.

Do not choose WebSocket merely because updates are described as real time. Do not emulate bidirectional messaging over SSE when ordinary HTTP requests meet the client-to-server need.

State why the chosen protocol fits connection direction, frequency, latency, browser support, intermediaries, scaling, failure recovery, and operational cost.

## Model the consumer contract

Model the domain in consumer language before choosing paths or message fields. Define:

- stable resource identities and relationships
- commands that request a state change
- queries that retrieve state without changing it
- events that state facts that already happened
- authoritative fields, derived fields, timestamps, units, and nullability
- invariants and state transitions visible to consumers
- consistency, ordering, duplication, and freshness guarantees

Keep external representations independent from tables, internal class names, queue payloads, and implementation-specific states. Expose only data consumers need and are authorized to receive.

Use one canonical schema for every request, response, and message shape. Define required fields, formats, ranges, enums, defaults, unknown-field behavior, and representative examples. Distinguish omitted, null, empty, zero, and false when they have different meanings.

Use stable, opaque external identifiers. Do not encode mutable business meaning or sensitive data in identifiers.

## Design REST APIs

Use HTTP semantics as defined by the current standards:

- Choose methods by their semantics, including safety, idempotency, cacheability, and conditional behavior.
- Use nouns for resources and subresources. Represent actions as state transitions or subordinate operation resources when ordinary resource methods are insufficient.
- Avoid request bodies on GET and HEAD because their semantics and intermediary support are not dependable.
- Return status codes that describe the HTTP result precisely. Do not return a success status with an error hidden in the body.
- Use headers for protocol metadata and representations for domain data.

Define each operation's path, method, purpose, authentication, authorization, parameters, request body, successful responses, errors, side effects, idempotency, and consistency behavior.

For creation and long-running work, define identity and timing explicitly. Use `201 Created` with a resource location when creation completes. Use `202 Accepted` only when work continues asynchronously, and provide a way to observe completion, failure, and cancellation when supported.

Make retries safe. Use naturally idempotent methods where their semantics fit. For non-idempotent operations that clients need to retry, define an idempotency-key contract with scope, retention, request matching, concurrent duplicate behavior, and response replay.

Prevent lost updates where concurrent edits matter. Define entity validators and conditional requests, such as ETag with `If-Match`, or another explicit version precondition. State the response when the precondition is absent or fails.

For collections:

- add pagination from the first release when the collection can grow
- prefer opaque cursor pagination for changing or large datasets
- define a stable order with a unique tie-breaker
- treat requested page size as a maximum and document defaults and caps
- keep filters and ordering consistent across pages
- define how clients detect the final page and whether cursors expire
- specify filtering, sorting, search, and field-selection syntax only when consumers need them
- do not promise exact total counts when producing them is expensive or inconsistent

Define caching deliberately. State cacheability, validators, freshness, invalidation behavior, and whether responses vary by identity, authorization, locale, or encoding. Prevent shared caches from storing private representations incorrectly.

Use Problem Details for HTTP APIs for machine-readable errors unless an established project contract takes precedence. Define stable problem types, HTTP status, a human-readable summary, instance context when safe, and typed extension fields. Do not make clients parse prose. Keep validation errors tied to precise input locations without echoing secrets.

Maintain an OpenAPI document as the source of truth for the HTTP contract. Include operation identifiers, security requirements, schemas, errors, examples, deprecations, and relevant headers. Change the specification before implementation and generate server or client contracts when suitable tooling supports the project.

## Design WebSocket APIs

Treat the HTTP opening handshake, the connection lifecycle, and the application message protocol as separate contract layers.

Define the handshake:

- URL, query parameters, headers, subprotocol negotiation, and supported origins
- authentication timing and credential transport
- authorization at connection time and again for each protected operation or subscription
- rejection responses, connection limits, and session expiry behavior

Do not place durable credentials in URLs. For browser clients, validate the `Origin` header where origin is part of the trust model. Do not assume an authenticated connection authorizes every resource named in later messages.

Define a small message envelope when multiple message kinds share a connection. Include only fields required to route and correlate messages, such as message type, message ID, correlation ID, and payload. Specify which side sends each message, valid connection states, request and response relationships, and whether unknown message types or fields are ignored or rejected.

Define application semantics explicitly:

- commands, results, events, acknowledgements, and errors
- per-message authentication or authorization context when needed
- ordering scope and whether messages can be duplicated, skipped, or delivered after reconnect
- correlation, timeouts, cancellation, and late-response behavior
- subscription creation, replacement, removal, and server revocation
- message and frame size limits, rate limits, and maximum in-flight work

WebSocket transport does not provide durable delivery or application replay. Add acknowledgements, sequence numbers, deduplication, replay, or resume tokens only when requirements need them. State the replay window and what happens when recovery is no longer possible.

Design backpressure rather than allowing unbounded queues. Define how each side reacts to slow consumers, queue saturation, excessive publishers, and overload. Prefer bounded buffers, flow control, coalescing, dropping of explicitly lossy updates, or connection closure with a documented reason.

Define liveness and closure:

- ping and pong ownership, cadence, and timeout when intermediaries or failure detection require it
- idle timeout and maximum connection lifetime
- reconnect policy with bounded exponential backoff and jitter
- normal and error close codes and reasons
- behavior during deployment, shutdown, credential expiry, and server overload

Use an AsyncAPI document as the source of truth for the WebSocket message contract when its model and maintained project tooling fit. Otherwise use a versioned machine-readable contract with JSON Schema or an equivalent schema language. Include the handshake, channels, direction, messages, examples, security, and lifecycle rules that the chosen format can express, and keep unsupported semantics in one adjacent normative contract rather than scattered prose.

## Design SSE APIs

Treat SSE as a long-lived HTTP response with browser-defined reconnection behavior.

Define the connection request, authentication, authorization, CORS behavior, filters, and connection limits. Native browser `EventSource` supports a URL and credential mode but not arbitrary request headers, so choose an authentication design that works for the actual consumer without exposing durable secrets in URLs.

Define the response and stream:

- successful status and `text/event-stream` content type
- event names and JSON data schemas
- event ID meaning and scope
- server-suggested retry interval when needed
- ordering, duplication, and delivery guarantees
- heartbeat comments and idle behavior
- maximum event size, event rate, and connection lifetime
- behavior during deployment, shutdown, authorization changes, and overload

Use event IDs when clients need resumable delivery. Define how `Last-Event-ID` is interpreted, the replay retention window, authorization of replayed events, and the signal sent when the requested position is expired or unavailable. Do not imply exactly-once delivery; make consumer deduplication possible when duplicates can occur.

Account for proxies and runtimes that buffer or time out streaming responses. Define required buffering settings, compression behavior, keepalives, and flushing. Include connection count and per-connection memory in capacity estimates.

Use a terminal HTTP response such as `204 No Content` only when the client should stop reconnecting. Distinguish a temporary disconnect from a permanent end of subscription.

Describe the SSE HTTP operation in OpenAPI. Keep event payload schemas canonical and document stream event names, IDs, retry, replay, and termination semantics in one normative contract that consumers can find from the operation.

## Design security and abuse controls

Apply security at both the transport boundary and the object or operation boundary:

- define authentication mechanisms, credential scopes, expiry, refresh, revocation, and transport
- define authorization for every operation, resource, field, subscription, and tenant boundary
- prevent object-level and property-level authorization failures
- validate all paths, parameters, headers, payloads, message types, and outbound destinations
- minimize exposed sensitive data and prohibit secrets in logs, errors, URLs, and telemetry
- define rate limits, quotas, connection caps, payload limits, timeouts, and expensive-operation controls
- protect sensitive business flows from automation and abuse, not only from high request volume
- maintain an inventory of supported versions, hosts, operations, and consumers
- treat data returned by downstream APIs as untrusted

State the unit and scope of each limit, such as credential, user, tenant, IP address, connection, operation, or resource. Define the client-visible response, retry guidance, and whether limits are hard, dynamic, or shared.

## Design failures and operability

Create a failure model from the consumer's perspective. Cover malformed input, authentication failure, authorization failure, missing resources, conflicts, stale versions, rate limits, overload, dependency failure, timeout, partial work, and unavailable replay.

Define retryability explicitly. Give clients enough information to distinguish permanent failures from transient ones. Use `Retry-After` when an HTTP client can retry after a known delay. Require bounded retries, backoff, jitter, and end-to-end deadlines where retries are appropriate.

Define observability without exposing sensitive data. Include stable operation or message names, request or correlation identifiers, outcome categories, latency, payload-size bands, connection state, retry and replay outcomes, rate-limit decisions, and consumer-visible errors.

Specify service and consumer metrics that reveal adoption, incompatibility, abuse, saturation, slow consumers, reconnect storms, and deprecated-version use.

## Design compatibility and lifecycle

Prefer compatible evolution over version proliferation. Classify each change from the consumer's perspective rather than by source-code compatibility.

Generally compatible changes include adding optional response fields, new operations, new event types that consumers are required to ignore safely, or new enum values only when the contract already defines open-enum behavior. Removing or renaming fields, changing meaning or type, tightening accepted input, changing defaults, reordering where order matters, reducing limits, or changing delivery guarantees can be breaking.

Define:

- unknown field, unknown event, and unknown enum behavior
- versioning boundary and how clients select it when breaking change is unavoidable
- support and security-fix policy for old versions
- deprecation announcement, telemetry, migration guidance, and end-of-support criteria
- coexistence behavior during provider and consumer rollout
- rollback behavior when a new contract or implementation fails

Do not reuse an existing field, event type, status, or close code with a different meaning. Delay removal until supported consumers no longer depend on it.

## Produce and review the design

Create enough contract detail that a consumer can implement correctly without reading provider code. Include representative success, validation, authorization, concurrency, rate-limit, retry, reconnect, replay, and terminal examples where relevant.

Use one source of truth for schemas and generated types. Avoid synchronized handwritten definitions in specifications, server code, clients, tests, and documentation.

Read and apply [references/api-review.md](references/api-review.md). Walk through each primary journey from the consumer's first request or connection through success, failure, retry, reconnect, and migration. Revise the design when the review finds ambiguity, unsafe retries, an authorization gap, unbounded resource use, or a breaking evolution path.

## Present the API design

Present the design in this order, omitting sections that do not affect the API:

1. **Summary:** Consumers, capabilities, chosen protocols, and why they fit.
2. **Requirements and assumptions:** Journeys, scale, latency, security, compatibility, and unresolved inputs.
3. **Contract model:** Resources, operations, commands, events, identities, state transitions, and guarantees.
4. **REST contract:** Operations, schemas, status codes, errors, pagination, caching, idempotency, and concurrency.
5. **WebSocket contract:** Handshake, lifecycle, message catalog, correlation, delivery, backpressure, liveness, and closure.
6. **SSE contract:** Connection, event catalog, IDs, replay, retry, heartbeats, buffering, and termination.
7. **Security and limits:** Authentication, authorization, tenancy, sensitive data, abuse controls, quotas, and rate limits.
8. **Compatibility and lifecycle:** Versioning, additive changes, deprecation, migration, rollout, and rollback.
9. **Operations and verification:** Observability, contract validation, integration tests, load tests, failure tests, and compatibility tests.
10. **Risks and open questions:** Likelihood, impact, mitigation, and decisions that block implementation.

Provide concise OpenAPI, AsyncAPI, schema, HTTP, or message examples when they remove ambiguity. Do not turn the design into handler code or a file-by-file implementation plan.

End with an acceptance summary covering the chosen protocols, contract boundaries, delivery and consistency guarantees, security model, compatibility policy, accepted trade-offs, and unresolved blockers. Ask the user to approve, revise, or reject the API design.

<HARD-GATE>
Do not create an implementation plan or change specifications, generated code, application code, schemas, infrastructure, or tests until the user approves the presented API design. Research, read-only inspection, diagrams, example contracts, and API-design documents requested by the user are allowed before approval.

After approval, ensure every other required specialist design is approved before using `designing-and-planning-code`. If database design or implementation planning reveals a material change to protocol choice, consumer-visible behavior, security, delivery guarantees, limits, or compatibility, return to this workflow and obtain approval for the revised API design. </HARD-GATE>
