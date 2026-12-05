# API review

Use this checklist as a risk-based review, not as a requirement to add every listed mechanism. Read the whole file, then apply the sections relevant to the API and chosen protocols.

## Contents

- Consumer fit and simplicity
- Contract clarity
- REST and HTTP
- WebSocket
- Server-Sent Events
- Security and privacy
- Reliability and resource control
- Compatibility and lifecycle
- Operations and verification
- Final challenge

## Consumer fit and simplicity

- The design names the intended consumers, their trust relationship, and their primary journeys.
- Each operation, message, field, and protocol exists because a consumer need requires it.
- The chosen protocol matches communication direction, frequency, latency, client support, and intermediary behavior.
- REST, WebSocket, and SSE are not combined when one protocol can meet the requirements clearly.
- The contract uses consumer domain language rather than provider implementation names.
- Internal storage, service, queue, and workflow details remain hidden unless consumers need them.
- Scope and non-goals prevent accidental exposure of administrative or low-level capabilities.
- Quality targets and capacity assumptions are measured, estimated with a stated basis, or marked unresolved.

## Contract clarity

- Resource identities are stable, opaque, and clearly scoped.
- Commands request changes, queries retrieve state, and events describe facts that already occurred.
- Every operation and message defines its direction, purpose, preconditions, side effects, and authorization.
- Required fields, optional fields, nullability, defaults, formats, units, ranges, and enum behavior are explicit.
- Omitted, null, empty, zero, and false have distinct meanings where the domain requires them.
- Timestamps identify their event, precision, and time-zone convention.
- Money, quantities, and measurements define currency, unit, scale, and rounding.
- Ordering, duplication, freshness, and consistency guarantees have a precise scope.
- Unknown fields, message types, event types, and enum values have defined behavior.
- Examples cover representative success and failure cases and conform to the canonical schemas.
- One canonical contract owns each schema; generated and handwritten definitions do not drift.

## REST and HTTP

- Methods follow HTTP safety, idempotency, cacheability, and conditional-request semantics.
- Paths identify resources consistently and avoid implementation verbs when normal resource operations fit.
- GET and HEAD do not depend on request-body semantics.
- Status codes describe the actual HTTP outcome; error bodies are not hidden behind success statuses.
- Creation defines the created resource identity and location.
- `202 Accepted` operations provide observable completion and failure behavior.
- Deletion defines repeated-delete behavior, asynchronous cleanup, and visibility after deletion.
- Partial updates define the patch format, omitted-field semantics, and validation behavior.
- Non-idempotent operations that need safe retries define idempotency-key scope, retention, matching, concurrency, and replay.
- Concurrent updates define validators or version preconditions and lost-update behavior.
- Collection operations paginate from the first release when result size can grow.
- Pagination uses stable ordering and an unambiguous end condition.
- Cursors are opaque, scoped to the original query, protected from tampering when needed, and have defined expiry behavior.
- Page-size defaults and caps protect the service without surprising clients.
- Filtering, sorting, and search syntax are consistent and bounded.
- Exact counts are omitted or labeled when their cost or consistency cannot be guaranteed.
- Cacheability, validators, freshness, and `Vary` behavior protect private and tenant-specific data.
- Redirect behavior preserves method and credentials safely where redirects are part of the contract.
- Errors use stable machine-readable types and do not require prose parsing.
- Validation errors identify input locations without exposing credentials or sensitive values.
- Rate-limit and temporary-unavailability responses tell clients whether and when to retry.
- The OpenAPI description includes all operations, security requirements, schemas, errors, headers, examples, and deprecations.

## WebSocket

- The HTTP handshake defines URL, origin policy, authentication, authorization, subprotocols, limits, and rejection responses.
- Durable credentials do not appear in URLs or logs.
- Connection authentication does not replace per-operation and per-resource authorization.
- Message direction and valid connection states are explicit.
- A shared envelope contains only fields needed for routing, correlation, deduplication, or evolution.
- Commands, results, events, acknowledgements, and errors have distinct meanings.
- Correlation IDs, timeouts, cancellation, and late responses have defined behavior.
- Subscription creation, replacement, removal, and server revocation are unambiguous.
- Ordering guarantees identify their scope, such as connection, subscription, resource, or aggregate.
- Delivery guarantees do not imply durability that WebSocket transport does not provide.
- Replay or resume defines sequence identity, retention, authorization, gaps, and unrecoverable positions.
- Duplicate messages can be detected or safely processed when retries or replay can produce them.
- Message size, frame size, message rate, in-flight work, subscriptions, and connections are bounded.
- Slow consumers and overloaded producers cannot create unbounded queues.
- The contract defines whether updates may be coalesced or dropped and which message types are lossless.
- Ping, pong, idle timeout, and dead-peer detection work through the deployed intermediaries.
- Reconnection uses bounded backoff and jitter and avoids synchronized reconnect storms.
- Deployments, shutdowns, credential expiry, overload, and authorization changes produce documented close behavior.
- Close codes and reasons distinguish normal completion, client errors, policy violations, retryable failures, and permanent failures.
- The machine-readable contract and normative lifecycle rules describe the same message set and semantics.

## Server-Sent Events

- SSE is used for server-to-client streaming; client commands use ordinary HTTP when needed.
- The connection request defines authentication, authorization, CORS, filters, and connection limits.
- Browser authentication works within native `EventSource` restrictions without durable URL secrets.
- Successful responses use `text/event-stream` and are flushed incrementally.
- Each event name has one canonical data schema and documented meaning.
- Event IDs are stable and scoped appropriately for reconnect and deduplication.
- `Last-Event-ID` behavior, replay retention, authorization, and expired positions are defined.
- Delivery guarantees acknowledge possible duplicates and disconnect gaps.
- Heartbeats keep required intermediaries alive without creating application events.
- Retry guidance and client backoff avoid reconnect storms.
- Proxy buffering, compression, idle timeouts, and maximum response durations are configured and tested.
- Event size, event rate, connection count, and per-connection memory are bounded.
- Deployments, shutdowns, overload, permission changes, and subscription deletion have defined stream behavior.
- Temporary disconnect, permanent completion, and `204 No Content` termination are not confused.
- OpenAPI links consumers to the normative event catalog, replay rules, and termination semantics.

## Security and privacy

- Authentication establishes the correct user, service, application, or device identity.
- Credential transport, scope, expiry, refresh, revocation, and rotation fit every supported client.
- Authorization is deny-by-default and checked for every operation, object, field, subscription, and replay request.
- Tenant identity comes from trusted authorization context rather than an unchecked client field.
- Object identifiers cannot bypass object-level authorization.
- Input and output field selection cannot bypass property-level authorization.
- Administrative and sensitive business operations require explicit function-level authorization.
- Sensitive workflows address automation, enumeration, scraping, fraud, and excessive use.
- Requests, messages, filters, sort expressions, URLs, and outbound destinations are validated and bounded.
- Server-side requests prevent access to internal networks, metadata services, and unauthorized destinations.
- Errors, logs, traces, metrics, URLs, close reasons, and examples exclude secrets and unnecessary personal data.
- Cross-origin policy is explicit for REST, WebSocket, and SSE browser consumers.
- Downstream API data is validated and handled as untrusted input.
- Supported hosts, environments, versions, operations, and consumers have an accurate inventory.
- Security-relevant actions and policy decisions produce appropriate audit records.

## Reliability and resource control

- Every retryable operation is idempotent or has an explicit deduplication contract.
- Clients can distinguish permanent, conflict, throttling, overload, and transient dependency failures.
- Retry guidance uses bounded attempts, backoff, jitter, and deadlines.
- Timeouts cover request handling, upstream dependencies, idle streams, acknowledgements, and asynchronous operations as relevant.
- Rate limits and quotas name their unit, scope, window or algorithm, client-visible behavior, and retry semantics.
- Payload, batch, query complexity, result size, subscription, connection, and in-flight limits protect bounded resources.
- Overload behavior preserves critical operations and does not turn every connection into queued work.
- Cancellation and disconnect behavior define whether provider work stops, continues, or becomes observable elsewhere.
- Partial failure defines which work committed, whether compensation occurs, and how consumers recover.
- Replay stores, idempotency records, and operation status resources have defined retention and capacity.
- Consumer-visible correlation identifiers remain safe to expose and useful for support.

## Compatibility and lifecycle

- Compatibility is evaluated from deployed consumer behavior, not only schema syntax.
- Adding a field, enum value, event type, or error is allowed only when existing consumers are required and able to handle it.
- Field meanings, units, defaults, ordering, nullability, and validation do not change silently.
- Limits and delivery guarantees do not become stricter without compatibility analysis.
- Removed or renamed behavior has a migration path and evidence that supported consumers no longer use it.
- Breaking changes have a clear version boundary and client selection mechanism.
- Provider and consumer versions can coexist for the required rollout window.
- Deprecation includes announcement, detection of remaining use, migration guidance, support dates, and removal criteria.
- Unsupported and insecure versions have an enforceable end-of-support policy.
- Rollback does not emit messages, fields, or states that the restored implementation cannot understand.
- Contract tests protect both current behavior and promised compatibility.

## Operations and verification

- Specifications validate and examples conform to their schemas.
- Generated clients and server interfaces compile against the canonical contract.
- Consumer-driven or integration tests exercise real authentication, authorization, errors, and edge cases.
- Tests cover duplicate requests, retries, stale preconditions, pagination boundaries, and mixed-version behavior.
- Streaming tests cover slow consumers, disconnects, reconnects, replay, gaps, expiry, shutdown, and overload.
- Browser tests cover CORS, WebSocket origin checks, native EventSource authentication, and intermediary behavior.
- Load tests use realistic payloads, connection duration, event rates, fan-out, bursts, and reconnect storms.
- Observability identifies demand, success, errors, latency, saturation, active connections, queue depth, slow consumers, retries, replay, and deprecated use.
- Alerts correspond to consumer impact or exhausted safety margins and have an owner.
- Rollout can compare behavior, pause, and roll back before all consumers are exposed.
- Support and incident responders can map a consumer-visible identifier to safe diagnostic information.

## Final challenge

Before accepting the API design, answer these questions:

1. Can each primary consumer complete its journey using only the contract and examples?
2. Which field, operation, or protocol can be removed while still meeting the requirements?
3. What happens when a client retries every operation after losing the response?
4. What happens when two clients change the same resource concurrently?
5. What happens when a consumer is slow, offline longer than the replay window, or reconnects repeatedly?
6. Where can duplicate, missing, stale, or out-of-order data appear, and can the consumer recover?
7. Can an authenticated consumer access another object, tenant, field, function, or subscription by changing an identifier?
8. What resource can one consumer exhaust first, and which limit contains it?
9. Which apparently additive change could break a strict or older consumer?
10. Can the provider deploy and roll back while supported consumers remain connected or active?
11. Does every promise in prose appear in the machine-readable contract or one clearly linked normative source?
12. Which unresolved assumption would invalidate the protocol or contract, and how will it be tested before implementation?

Revise the design when an answer exposes ambiguity, unauthorized access, unsafe retries, unbounded resource use, unrecoverable data loss, or an unsupported compatibility assumption.
