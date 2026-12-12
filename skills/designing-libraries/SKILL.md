---
name: designing-libraries
description: Use when defining a new library, SDK, crate, or package for internal or external callers, extracting shared code into a package, or materially changing an existing library contract. Covers TypeScript, Rust, and Go. Does not apply to routine private module interfaces or network protocol contracts.
---

# Designing libraries

Design from the caller's code. Expose the smallest contract that solves real caller problems, and keep the implementation free to change behind it. A contract includes behavior, import paths, and supported environments as well as signatures.

Read the relevant section of [language guidance](references/language-guidance.md) before settling the package surface and consumer checks. Apply `applying-technology-standards` when choosing technology. Use `designing-apis` for an SDK's underlying wire contract and `designing-system-architecture` for service and deployment boundaries.

## 1. Start with callers and choose a boundary

Identify who calls the library, who owns it, how callers obtain it, and whether upgrades happen together or independently. For existing code, inspect actual imports, implementations of exported interfaces, manifests, releases, examples, and tests. Find callers that depend on current behavior even if it isn't documented.

Sketch the primary call from import through success, and a second call that recovers from failure or uses the next most important capability. Identify the relevant runtime, compiler, platform, performance, and resource constraints. Mark unknown support floors and limits as assumptions or open decisions rather than inventing them.

Compare keeping the code with its caller, sharing a package within the existing release unit, and creating an independently versioned artifact. Pick the smallest boundary justified by coherent shared behavior, an ownership or visibility constraint, or independent distribution. A lone helper doesn't need its own version just because it can be reused. Exporting a helper from an existing package adds to its contract without creating a new release unit.

## 2. Define the supported surface

List the supported import paths, exported operations and types, extension points, and feature switches. Keep the rest private. Use the caller sketches to justify each export. Prefer simple defaults and concrete operations. Add interfaces, generics, plugins, adapters, or alternate entry points when a caller needs the variation they enable.

For each operation, state the relevant parts of the behavioral contract:

| Decision | What the caller needs to know |
| --- | --- |
| Values and invariants | Valid input, defaults, units, output, and what is copied, borrowed, mutated, or retained |
| Failure and recovery | How to distinguish actionable errors, what partial work remains, and whether retry is safe |
| Lifecycle | Who opens and closes resources, and what happens on early exit, failure, or repeated close |
| Async and concurrency | Whether instances can be shared, ordering and backpressure, how cancellation propagates, and what work may continue afterward |
| Effects and limits | Which operations perform I/O, use ambient state, or allocate substantially, and what limits callers can rely on |

Use stable error categories for decisions callers make; keep messages for people. Translate dependency errors, types, and formats at the boundary unless interoperability requires exposing them. A re-export, trait implementation, or observable wrapped error can make a dependency part of the contract. Record the consequence of upgrading or replacing it.

Keep import and initialization free of hidden I/O, global configuration, and background work. Let callers supply configuration, cancellation, and diagnostics where needed. Keep optional integrations out of the default path if they add runtime, dependency, build, or platform costs that ordinary callers don't need.

## 3. Plan compatibility and upgrades

State the supported environments and minimum versions, the release unit, and what callers can depend on. Classify changes from the caller's point of view: check import and type resolution, signatures and downstream implementations, defaults and behavior, error matching, feature combinations, and platform or toolchain floors. Successful recompilation alone doesn't prove compatibility.

| How consumers upgrade | Approach |
| --- | --- |
| Together in one release unit | Update the contract and all affected callers together. Verify the combined change. |
| Independently, even inside one organization | Keep existing callers working within the stated compatibility window. Prefer an additive API with a migration route; use the ecosystem's versioning conventions for a breaking release. |

When changing an existing contract, identify affected consumers and describe what they replace, whether both forms coexist, and what makes the old form safe to remove. Keep observable behavior stable on the old path during migration.

## 4. Review from outside the package

Define the smallest set of checks that proves the contract. Build a consumer using only supported import paths. For a distributed library, use the packed or otherwise delivered artifact outside its workspace, without source aliases or local overrides. For a lockstep package, use a real caller through the normal workspace package boundary. Compile and run the important examples in the environments promised, including the minimum supported versions where relevant. Test relevant feature combinations, not just features in isolation, and confirm private paths aren't supported entry points.

Convert the important contract decisions into checks: successful calls, actionable errors, runtime and type resolution, ownership on early exit, cancellation, and the old call path during migration. Check performance only against requirements that matter to a caller. A green workspace build doesn't establish that a packaged consumer can resolve, compile, and run the library.

## Present the design

Explain whether a package boundary is needed and why, followed by the caller sketches, supported surface and behavior, compatibility and migration plan, and consumer checks. Include trade-offs and any open decision that blocks implementation. Scale the detail to the size of the contract.

**Example:** Two plugin hosts in different repositories use a manifest parser. An independently versioned package fits because the hosts upgrade on different schedules. Both call `parseManifest(text)` and get a package-owned manifest or a stable parse-error category; neither needs the parser dependency's document type. The contract doesn't include loading files or reading environment variables. Check that each host can install the packaged candidate and parse a valid manifest, recover from malformed input, and continue using the previously released call shape.
