---
name: finishing-and-verifying-changes
description: Finishes and verifies implemented changes before Aidan reports completion. Use after creating, editing, refactoring, or deleting code, tests, scripts, configuration, schemas, or migrations, and when asked to test, review, validate, or finish changes. Exercises non-trivial behavior through the real program boundary, runs project checks, reviews the complete diff, fixes findings, and reports evidence.
---

# Finishing and verifying changes

Verify the implemented result, review it critically, and fix problems before reporting completion. Completion requires evidence from the current working tree, not confidence based on reading the code.

## Work with other skills

Use this workflow after the approved implementation from `designing-and-planning-code` is complete. Keep product, architecture, API, database, and implementation design decisions within their approved scope. If verification reveals that correctness requires a material design change, return to the owning design skill and obtain approval before proceeding.

Use `using-the-browser` when a frontend, browser flow, JavaScript-rendered application, or browser-only behavior needs verification. Apply `applying-technology-standards` only if fixing a finding requires a technology choice.

Use `orchestrating-large-work` when its trigger gate passes. Delegation is permitted when the user authorizes it or that applicable project skill supplies standing authorization. Long-running focused checks and fresh review may run in bounded children, but the parent retains final real-boundary judgment, complete diff review, required project-check evidence, and completion authority.

## Establish the verification scope

Before running checks:

1. Re-read the user's request, approved design, and applicable project instructions.
2. Inspect the complete working tree with `git status` and the relevant staged and unstaged diffs.
3. Identify each changed behavior, interface, data flow, error path, and shared dependency.
4. Classify the change as trivial or non-trivial based on behavior and risk, not diff size.

A change is non-trivial when it affects user-visible behavior, a frontend flow, an API, a command, persisted data, authentication or authorization, external services, concurrency, deployment, integration between modules, or multiple meaningful execution paths. Treat uncertain cases as non-trivial.

A narrowly scoped text, formatting, or mechanical change with no runtime effect may be trivial.

## Exercise the real behavior

For every non-trivial change, run at least one end-to-end or integration-level exercise through the boundary a real caller uses. Use the actual program where practical rather than only mocks or direct calls to internal functions.

Choose the boundary that matches the change:

- Start the application and complete the affected frontend workflow in a real browser.
- Start the service and send representative requests through its HTTP, WebSocket, or event interface.
- Run the built command-line program with realistic inputs and inspect its output, exit status, and side effects.
- Exercise database or migration behavior against an appropriate local test database.
- Run the real build, generated artifact, plugin, extension, or integration host when behavior depends on packaging or runtime wiring.

Cover the primary successful workflow and the important failure or edge path introduced or changed by the work. Verify outcomes visible to the user or caller, including state changes and side effects. Do not substitute implementation details for observable behavior.

Use existing project fixtures, development servers, test environments, and task commands. Do not contact production systems, mutate shared environments, or perform destructive actions unless the user explicitly requests and authorizes them.

If the real boundary cannot be exercised, use the closest meaningful integration check and state the exact limitation in the final response.

## Run automated checks

Run the checks required by project instructions and the repository's established commands. Include relevant focused tests and broader checks needed to catch regressions, such as formatting, type checking, linting, unit tests, integration tests, builds, and package validation.

Start with focused checks when they provide faster feedback, then run the required full suite. A pre-existing failure is still a failure: investigate enough to distinguish it from a regression and report evidence rather than assuming it is unrelated.

Tests verify the implementation; they do not define it. Do not weaken, remove, skip, or rewrite valid tests merely to make checks pass. Do not hard-code around test inputs or add workarounds that avoid the requested behavior.

## Review the complete change

After exercising the behavior and running automated checks, review the entire diff as if reviewing another engineer's work. Check that:

- The implementation satisfies every requested and approved behavior.
- Control flow, state changes, return values, and errors are correct for realistic inputs.
- Boundary validation, permissions, secrets, and destructive operations are safe.
- Existing callers, shared contracts, configuration, data, and unrelated features remain compatible.
- Tests cover meaningful failure risks without testing only implementation details.
- Names, types, module boundaries, and duplication remain clear and maintainable.
- The change follows project instructions and established patterns.
- No debug output, temporary files, placeholders, accidental edits, or unrelated scope remain.

Inspect both staged and unstaged changes. Review generated files or dependency lockfiles when the implementation changes them.

## Fix and repeat

Fix every issue found that falls within the approved design. After each fix, rerun the smallest checks that can detect a regression in the changed area. Then rerun the required broader checks and any end-to-end exercise affected by the fix.

Repeat this loop until the exercised behavior works, required checks pass, and the final diff review has no unresolved findings:

1. Exercise and validate.
2. Review the evidence and diff.
3. Fix findings.
4. Rerun affected checks.

Do not stop after identifying a problem that can be fixed within scope. Do not introduce speculative hardening or unrelated cleanup during review.

## Report completion accurately

In the final response, summarize:

- What changed.
- Which end-to-end or integration workflows were exercised and their outcomes.
- Which automated checks ran and whether they passed.
- Any checks that could not run, remaining failures, or environmental limitations.

Ground every verification claim in a command or observed interaction from the current session. Never say a check passed if it was not run, conceal a failure, or describe unverified work as complete.
